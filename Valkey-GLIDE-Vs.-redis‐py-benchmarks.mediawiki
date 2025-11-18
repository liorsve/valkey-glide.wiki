</details> <details> <summary>Benchmark 1 - Stress Test</summary>

```python 
import functools
from threading import Thread
import time
from datetime import datetime, timezone
from pathlib import Path
from typing import List

import redis as redispy  # type: ignore
from redis.cluster import RedisCluster
from glide_sync import (
    GlideClient,
    GlideClientConfiguration,
    GlideClusterClient,
    GlideClusterClientConfiguration,
    Logger,
    LogLevel,
    NodeAddress,
)
from utils import (
    ChosenAction,
    choose_action,
    create_argument_parser,
    generate_value,
    generate_key_set,
    generate_key_get,
    latency_results,
    number_of_iterations,
    process_results,
    truncate_decimal,
)

arguments_parser = create_argument_parser()
args = arguments_parser.parse_args()

started_tasks_counter = 0
bench_json_results: List[str] = []


def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        tic = time.perf_counter()
        func(*args, **kwargs)
        toc = time.perf_counter()
        return toc - tic

    return wrapper


def execute_commands(clients, total_commands, data_size, action_latencies):
    global started_tasks_counter
    while started_tasks_counter < total_commands:
        started_tasks_counter += 1
        chosen_action = choose_action()
        client = clients[started_tasks_counter % len(clients)]
        tic = time.perf_counter()
        if chosen_action == ChosenAction.GET_EXISTING:
            client.get(generate_key_set())
        elif chosen_action == ChosenAction.GET_NON_EXISTING:
            client.get(generate_key_get())
        elif chosen_action == ChosenAction.SET:
            client.set(generate_key_set(), generate_value(data_size))
        toc = time.perf_counter()
        execution_time_milli = (toc - tic) * 1000
        action_latencies[chosen_action].append(truncate_decimal(execution_time_milli))
    return True


@timer
def create_and_run_concurrent_threads(
    clients, total_commands, num_of_concurrent_threads, data_size, action_latencies
):
    threads = []
    global started_tasks_counter
    started_tasks_counter = 0

    for i in range(num_of_concurrent_threads):
        thread = Thread(
            target=execute_commands,
            args=(clients, total_commands, data_size, action_latencies),
            name=f"Worker-{i}",
        )
        threads.append(thread)
        thread.start()

    for thread in threads:
        thread.join()


def warmup_connections_with_threads(clients, num_of_concurrent_threads, is_cluster):
    """
    Pre-warm all connections to eliminate lazy creation overhead during benchmarking.
    Creates one thread per desired connection, each executing a blocking WAIT command
    targeting all cluster primaries simultaneously. Since WAIT blocks each connection,
    the connection pool is forced to create new connections rather than reuse existing ones.
    This ensures every benchmark thread has a dedicated, pre-established connection to
    each cluster node, eliminating connection setup latency from timing measurements.
    """
    print(f"Starting redis-py warm-up with {num_of_concurrent_threads} threads...")

    def open_connection_to_all_nodes_and_block_it(client):
        if is_cluster:
            client.wait(
                num_replicas=999, timeout=60000, target_nodes=RedisCluster.PRIMARIES
            )
        else:
            client.wait(num_replicas=999, timeout=60000)

    threads = []
    for client in clients:
        for i in range(num_of_concurrent_threads):
            thread = Thread(
                target=open_connection_to_all_nodes_and_block_it,
                args=(client,),
                name=f"Warmup-{i}",
            )
            threads.append(thread)
            thread.start()

        for thread in threads:
            thread.join()

    print("Warm-up completed. All connections established.")
    
    # Verify each primary now has num_of_concurrent_threads open connections ready for the benchmark
    for client in clients:
        if is_cluster:
            primaries = client.get_primaries()
            for primary_node in primaries:
                num_of_available_conns = len(client.get_redis_connection(primary_node).connection_pool._available_connections)
                assert (
                    num_of_available_conns == num_of_concurrent_threads
                ), f"Expected {num_of_concurrent_threads} connections, got {num_of_available_conns}"
        else: 
            num_of_available_conns = len(client.connection_pool._available_connections)
            assert (
                num_of_available_conns == num_of_concurrent_threads
            ), f"Expected {num_of_concurrent_threads} connections, got {num_of_available_conns}"


def create_clients(client_count, action):
    return [action() for _ in range(client_count)]


def run_clients(
    clients,
    client_name,
    total_commands,
    num_of_concurrent_threads,
    data_size,
    is_cluster,
):
    now = datetime.now(timezone.utc).strftime("%H:%M:%S")
    print(
        f"Starting {client_name} data size: {data_size} concurrency:"
        f"{num_of_concurrent_threads} client count: {len(clients)} {now}"
    )
    action_latencies = {
        ChosenAction.GET_NON_EXISTING: list(),
        ChosenAction.GET_EXISTING: list(),
        ChosenAction.SET: list(),
    }
    time = create_and_run_concurrent_threads(
        clients, total_commands, num_of_concurrent_threads, data_size, action_latencies
    )
    tps = int(started_tasks_counter / time)
    get_non_existing_latencies = action_latencies[ChosenAction.GET_NON_EXISTING]
    get_non_existing_latency_results = latency_results(
        "get_non_existing", get_non_existing_latencies
    )

    get_existing_latencies = action_latencies[ChosenAction.GET_EXISTING]
    get_existing_latency_results = latency_results(
        "get_existing", get_existing_latencies
    )

    set_latencies = action_latencies[ChosenAction.SET]
    set_results = latency_results("set", set_latencies)

    json_res = {
        **{
            "client": client_name,
            "num_of_tasks": num_of_concurrent_threads,
            "data_size": data_size,
            "tps": tps,
            "client_count": len(clients),
            "is_cluster": is_cluster,
        },
        **get_existing_latency_results,
        **get_non_existing_latency_results,
        **set_results,
    }

    bench_json_results.append(json_res)


def main(
    total_commands,
    num_of_concurrent_threads,
    data_size,
    clients_to_run,
    host,
    client_count,
    use_tls,
    is_cluster,
):
    if clients_to_run == "all":
        client_class = redispy.RedisCluster if is_cluster else redispy.Redis
        clients = create_clients(
            client_count,
            lambda: client_class(
                host=host,
                port=port,
                ssl=use_tls,
                max_connections=num_of_concurrent_threads,
            ),
        )

        warmup_connections_with_threads(clients, num_of_concurrent_threads, is_cluster)

        run_clients(
            clients,
            "redispy",
            total_commands,
            num_of_concurrent_threads,
            data_size,
            is_cluster,
        )

        for client in clients:
            client.close()

    if clients_to_run == "all" or clients_to_run == "glide":
        client_class = GlideClusterClient if is_cluster else GlideClient
        config = (
            GlideClusterClientConfiguration(
                [NodeAddress(host=host, port=port)],
                use_tls=use_tls,
                request_timeout=1000,
            )
            if is_cluster
            else GlideClientConfiguration(
                [NodeAddress(host=host, port=port)],
                use_tls=use_tls,
                request_timeout=1000,
            )
        )
        clients = create_clients(
            client_count,
            lambda: client_class.create(config),
        )
        run_clients(
            clients,
            "glide",
            total_commands,
            num_of_concurrent_threads,
            data_size,
            is_cluster,
        )


if __name__ == "__main__":
    concurrent_threads = args.concurrentTasks
    data_size = int(args.dataSize)
    clients_to_run = args.clients
    client_count = args.clientCount
    host = args.host
    use_tls = args.tls
    port = args.port
    is_cluster = args.clusterModeEnabled

    # Setting the internal logger to log every log that has a level of info and above,
    # and save the logs to a file with the name of the results file.
    Logger.set_logger_config(LogLevel.INFO, Path(args.resultsFile).stem)

    product_of_arguments = [
        (data_size, int(num_of_concurrent_threads), int(number_of_clients))
        for num_of_concurrent_threads in concurrent_threads
        for number_of_clients in client_count
        if int(number_of_clients) <= int(num_of_concurrent_threads)
    ]

    for data_size, num_of_concurrent_threads, number_of_clients in product_of_arguments:
        iterations = (
            1000 if args.minimal else number_of_iterations(num_of_concurrent_threads)
        )
        main(
            iterations,
            num_of_concurrent_threads,
            data_size,
            clients_to_run,
            host,
            number_of_clients,
            use_tls,
            is_cluster,
        )

    process_results(bench_json_results, args.resultsFile)
```

</details> <details> <summary>Benchmark 2 - Fixed TPS</summary>


```python
import time
from datetime import datetime, timezone
from pathlib import Path
from threading import Thread
from queue import Queue, Empty
from typing import List

import redis as redispy  # type: ignore
from redis.cluster import RedisCluster
from glide_sync import (
    GlideClient,
    GlideClientConfiguration,
    GlideClusterClient,
    GlideClusterClientConfiguration,
    Logger,
    LogLevel,
    NodeAddress,
)
from utils import (
    ChosenAction,
    generate_key_set,
    latency_results,
    truncate_decimal,
    create_argument_parser,
    process_results,
)

arguments_parser = create_argument_parser()
args = arguments_parser.parse_args()

bench_json_results: List[str] = []


def warmup_connections_with_threads(clients, num_of_concurrent_threads, is_cluster):
    """Pre-warm all connections to eliminate lazy creation overhead."""
    print(f"Starting redis-py warm-up with {num_of_concurrent_threads} threads...")

    def open_connection_to_all_nodes_and_block_it(client):
        if is_cluster:
            client.wait(
                num_replicas=999, timeout=60000, target_nodes=RedisCluster.PRIMARIES
            )
        else:
            client.wait(num_replicas=999, timeout=60000)

    threads = []
    for client in clients:
        for i in range(num_of_concurrent_threads):
            thread = Thread(
                target=open_connection_to_all_nodes_and_block_it,
                args=(client,),
                name=f"Warmup-{i}",
            )
            threads.append(thread)
            thread.start()

    for thread in threads:
        thread.join()

    print("Warm-up completed. All connections established.")
    
    # Verify each primary now has num_of_concurrent_threads open connections ready for the benchmark
    for client in clients:
        if is_cluster:
            primaries = client.get_primaries()
            for primary_node in primaries:
                num_of_available_conns = len(client.get_redis_connection(primary_node).connection_pool._available_connections)
                assert (
                    num_of_available_conns == num_of_concurrent_threads
                ), f"Expected {num_of_concurrent_threads} connections, got {num_of_available_conns}"
        else: 
            num_of_available_conns = len(client.connection_pool._available_connections)
            assert (
                num_of_available_conns == num_of_concurrent_threads
            ), f"Expected {num_of_concurrent_threads} connections, got {num_of_available_conns}"


def producer_thread(request_queue, tps, duration_seconds, stop_flag):
    """Generates requests at target TPS rate."""
    interval = 1.0 / tps
    start_time = time.perf_counter()
    end_time = start_time + duration_seconds
    request_id = 0
    next_request_time = start_time
    
    while next_request_time < end_time:
        now = time.perf_counter()
        
        if now >= next_request_time:
            request_queue.put(request_id)
            request_id += 1
            next_request_time += interval
        else:
            time.sleep(min(next_request_time - now, 0.001))
    
    stop_flag[0] = True


def consumer_thread(clients, request_queue, stop_flag, action_latencies):
    """Processes requests from queue."""
    while not stop_flag[0] or not request_queue.empty(): # stops only when stop flag is raised and all requests have been processed
        try:
            request_id = request_queue.get(timeout=0.1)
            client = clients[request_id % len(clients)]
            
            tic = time.perf_counter()
            client.get(generate_key_set())
            toc = time.perf_counter()
            
            action_latencies[ChosenAction.GET_EXISTING].append(
                truncate_decimal((toc - tic) * 1000)
            )
            request_queue.task_done()
        except Empty:
            continue


def run_benchmark(clients, tps, duration_seconds, num_threads):
    """Run producer-consumer benchmark."""
    request_queue = Queue()
    stop_flag = [False]
    action_latencies = {ChosenAction.GET_EXISTING: []}
    
    # Start producer
    producer = Thread(
        target=producer_thread,
        args=(request_queue, tps, duration_seconds, stop_flag),
        name="Producer"
    )
    producer.start()
    
    # Start consumers
    consumers = []
    for i in range(num_threads):
        consumer = Thread(
            target=consumer_thread,
            args=(clients, request_queue, stop_flag, action_latencies),
            name=f"Consumer-{i}"
        )
        consumers.append(consumer)
        consumer.start()
    
    producer.join()
    for consumer in consumers:
        consumer.join()
    
    return action_latencies


def run_clients_fixed_tps(clients, client_name, tps, duration_seconds, num_threads, is_cluster):
    now = datetime.now(timezone.utc).strftime("%H:%M:%S")
    print(f"Starting {client_name} benchmark: {tps} TPS, {duration_seconds}s, "
          f"{num_threads} threads, {len(clients)} clients at {now}")

    action_latencies = run_benchmark(clients, tps, duration_seconds, num_threads)
    
    total_requests = len(action_latencies[ChosenAction.GET_EXISTING])
    achieved_tps = int(total_requests / duration_seconds)
    
    get_existing_latency_results = latency_results(
        "get_existing", action_latencies[ChosenAction.GET_EXISTING]
    )

    json_res = {
        "language": "python",
        "client": client_name,
        "num_of_tasks": num_threads,
        "data_size": 0,
        "tps": achieved_tps,
        "client_count": len(clients),
        "is_cluster": is_cluster,
        **get_existing_latency_results,
        "get_non_existing_p50_latency": 0,
        "get_non_existing_p90_latency": 0,
        "get_non_existing_p99_latency": 0,
        "get_non_existing_average_latency": 0,
        "get_non_existing_std_dev": 0,
        "set_p50_latency": 0,
        "set_p90_latency": 0,
        "set_p99_latency": 0,
        "set_average_latency": 0,
        "set_std_dev": 0,
    }

    bench_json_results.append(json_res)
    print(f"Completed {client_name} benchmark: {achieved_tps} TPS ({total_requests} requests)")


def create_clients(client_count, action):
    return [action() for _ in range(client_count)]


def main(host, port, use_tls, client_count, num_threads, tps, duration_seconds, is_cluster):
    # redis-py
    clients = create_clients(
        client_count,
        lambda: redispy.RedisCluster(host=host, port=port, ssl=use_tls, max_connections=num_threads)
        if is_cluster
        else redispy.Redis(host=host, port=port, ssl=use_tls, max_connections=num_threads),
    )
    warmup_connections_with_threads(clients, num_threads, is_cluster)
    run_clients_fixed_tps(clients, "redispy", tps, duration_seconds, num_threads, is_cluster)
    for c in clients:
        c.close()

    # glide
    config = (
        GlideClusterClientConfiguration([NodeAddress(host=host, port=port)], use_tls=use_tls, request_timeout=1000)
        if is_cluster
        else GlideClientConfiguration([NodeAddress(host=host, port=port)], use_tls=use_tls, request_timeout=1000)
    )
    clients = create_clients(client_count, lambda: GlideClusterClient.create(config) if is_cluster else GlideClient.create(config))
    run_clients_fixed_tps(clients, "glide", tps, duration_seconds, num_threads, is_cluster)
    for c in clients:
        c.close()


if __name__ == "__main__":
    host = args.host
    port = args.port
    use_tls = args.tls
    client_count_list = args.clientCount
    num_threads_list = args.concurrentTasks
    tps = int(args.targetTps) if args.targetTps else 7000
    duration_seconds = 180
    is_cluster = args.clusterModeEnabled

    Logger.set_logger_config(LogLevel.INFO, Path(args.resultsFile).stem)

    product_of_arguments = [
        (int(num_threads), int(client_count))
        for num_threads in num_threads_list
        for client_count in client_count_list
    ]

    for num_threads, client_count in product_of_arguments:
        main(host, port, use_tls, client_count, num_threads, tps, duration_seconds, is_cluster)

    process_results(bench_json_results, args.resultsFile)
```

</details> <details> <summary>Utils</summary>
Start-up script - `run_benchmarks.sh`

```bash
#!/bin/bash

set -e

if command -v python3; then
    pythonCommand=python3
elif command -v python; then
    pythonCommand=python
else
    echo "python / python3 could not be found"
    exit 1
fi

# Default values
resultFiles=
runBenchmark1=0
runBenchmark2=0
concurrentTasks="1 10 100 1000"
dataSize="100"
clientCount="1"
chosenClients="all"
host="localhost"
port=6379
tlsFlag="--tls"
clusterFlag=""
portFlag=""
minimalFlag=""
targetTps=""
namePrefix=""

# Work from current directory
BENCH_FOLDER=$(pwd)
RESULTS_FOLDER="${BENCH_FOLDER}/results"
identifier=$(date +"%F")-$(date +"%H")-$(date +"%M")-$(date +"%S")

# Create results folder
mkdir -p $RESULTS_FOLDER

function runStandardBenchmark(){
    echo "Running standard Python sync benchmark (Benchmark 1)"
    $pythonCommand throughput_stress_benchmark.py \
        --resultsFile=$1 \
        --dataSize $2 \
        --concurrentTasks $concurrentTasks \
        --clients $chosenClients \
        --host $host \
        --clientCount $clientCount \
        $tlsFlag $clusterFlag $portFlag $minimalFlag
    echo "Done standard Python sync benchmark"
}

function runFixedTPSBenchmark(){
    echo "Running TPS-focused Python benchmark (Benchmark 2) with targetTps=$targetTps"
    $pythonCommand fixed_tps_latency_benchmark.py \
        --resultsFile=$1 \
        --dataSize $2 \
        --concurrentTasks $concurrentTasks \
        --clients $chosenClients \
        --host $host \
        --clientCount $clientCount \
        --targetTps $targetTps \
        $tlsFlag $clusterFlag $portFlag $minimalFlag
    echo "Done TPS-focused Python sync benchmark"
}

function resultFileName() {
    echo results/$namePrefix$1-$2-$identifier.json
}

function Help() {
    echo "Usage: $0 [OPTIONS]"
    echo ""
    echo "Benchmark Selection:"
    echo "  -stress-test-benchmark.  Run standard throughput benchmark"
    echo "  -fixed-tps-benchmark     Run fixed TPS benchmark"
    echo "  (default: runs both if neither is specified)"
    echo ""
    echo "Configuration Options:"
    echo "  -h                    Show this help message"
    echo "  -data SIZE [SIZE...]  Space-delimited list of data sizes (default: 100)"
    echo "  -tasks N [N...]       Space-delimited list of concurrent tasks (default: 1 10 100 1000)"
    echo "  -clients N [N...]     Space-delimited list of client counts (default: 1)"
    echo "  -prefix NAME          Prefix for result files"
    echo "  -host HOST            Redis host (default: localhost)"
    echo "  -port PORT            Redis port (default: 6379)"
    echo "  --target-tps TPS      Target TPS for benchmark 2 (default: 7000)"
    echo ""
    echo "Server Options:"
    echo "  -no-tls               Disable TLS (TLS is enabled by default)"
    echo "  -is-cluster           Target is a Redis cluster"
    echo ""
    echo "Client Options:"
    echo "  -only-glide           Only run GLIDE clients (skip redis-py)"
    echo ""
    echo "Other Options:"
    echo "  -minimal              Skip database prefilling"
}

function prepareDatabase(){
    echo "Preparing database for benchmarks..."
    if [ -n "$minimalFlag" ]; then
        echo "Minimal mode: flushing database only"
        $pythonCommand db_utilities.py flush --host $host $portFlag $tlsFlag $clusterFlag
    else
        echo "Full mode: flushing and prefilling database"
        $pythonCommand db_utilities.py fill --host $host --dataSize $1 $portFlag $tlsFlag $clusterFlag
    fi
}

function cleanupDatabase(){
    echo "Cleaning up database after benchmarks..."
    $pythonCommand db_utilities.py flush --host $host $portFlag $tlsFlag $clusterFlag
}

# Parse arguments
while test $# -gt 0; do
    case "$1" in
        -h)
            Help
            exit 0
            ;;
        -stress-test-benchmark)
            runBenchmark1=1
            ;;
        -fixed-tps-benchmark)
            runBenchmark2=1
            ;;
        -data)
            dataSize=$2" "
            shift
            until [[ $2 =~ ^- ]] || [ -z $2 ]; do
                dataSize+=$2" "
                shift
            done
            ;;
        -prefix)
            namePrefix=$2-
            shift
            ;;
        -host)
            host=$2
            shift
            ;;
        -tasks)
            concurrentTasks=$2" "
            shift
            until [[ $2 =~ ^- ]] || [ -z $2 ]; do
                concurrentTasks+=$2" "
                shift
            done
            ;;
        -clients)
            clientCount=$2" "
            shift
            until [[ $2 =~ ^- ]] || [ -z $2 ]; do
                clientCount+=$2" "
                shift
            done
            ;;
        -only-glide)
            chosenClients="glide"
            ;;
        -no-tls)
            tlsFlag=""
            ;;
        -is-cluster)
            clusterFlag="--clusterModeEnabled"
            ;;
        -port)
            port=$2
            portFlag="--port $2"
            shift
            ;;
        -minimal)
            minimalFlag="--minimal"
            ;;
        --target-tps)
            targetTps=$2
            shift
            ;;
        *)
            echo "Unknown option: $1"
            Help
            exit 1
            ;;
    esac
    shift
done

# If neither benchmark is specified, run both
if [ $runBenchmark1 -eq 0 ] && [ $runBenchmark2 -eq 0 ]; then
    runBenchmark1=1
    runBenchmark2=1
    echo "No specific benchmark selected, running both benchmarks"
fi

# Set default TPS if running benchmark 2 and no TPS specified
if [ $runBenchmark2 -eq 1 ] && [ -z "$targetTps" ]; then
    targetTps=7000
    echo "No target TPS specified for benchmark 2, using default: $targetTps"
fi

# Main execution
for currentDataSize in $dataSize; do
    if [ $runBenchmark1 -eq 1 ]; then
        echo ""
        echo "=== Benchmark 1: Standard Throughput ==="
        prepareDatabase $currentDataSize
        pythonResults=$(resultFileName python-sync-standard $currentDataSize)
        resultFiles+=$pythonResults" "
        runStandardBenchmark $pythonResults $currentDataSize
        echo ""
    fi

    if [ $runBenchmark2 -eq 1 ]; then
        echo ""
        echo "=== Benchmark 2: Fixed TPS ==="
        prepareDatabase $currentDataSize
        pythonResults=$(resultFileName python-sync-tps $currentDataSize)
        resultFiles+=$pythonResults" "
        runFixedTPSBenchmark $pythonResults $currentDataSize
        echo ""
    fi
done

# Cleanup database ONCE after all benchmarks
cleanupDatabase

# Print results summary
echo ""
echo "================================"
echo "Benchmark completed successfully!"
echo "================================"
echo "Result files:"
for file in $resultFiles; do
    if [ -f "$file" ]; then
        echo "  - $file"
    fi
done
echo ""
```


