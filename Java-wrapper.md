## Java Wrapper Examples

Please refer to the [README](https://github.com/valkey-io/valkey-glide/blob/main/examples/java/README.md#README) of the Java examples for the instructions on how to run [StandaloneExample](https://github.com/valkey-io/valkey-glide/blob/main/examples/java/src/main/java/glide/examples/StandaloneExample.java#StandaloneExample) and [ClusterExample](https://github.com/valkey-io/valkey-glide/blob/main/examples/java/src/main/java/glide/examples/ClusterExample.java#ClusterExample).

## Client Initialization

Valkey GLIDE provides support for both [Cluster](https://github.com/valkey-io/valkey-glide/wiki/Java-wrapper#cluster) and [Standalone](https://github.com/valkey-io/valkey-glide/wiki/Java-wrapper#standalone) and configurations. Please refer to the relevant section based on your specific setup.

### Cluster

Valkey GLIDE supports [Cluster](https://valkey.io/topics/cluster-spec) deployments, where the database is partitioned across multiple primary shards, with each shard being represented by a primary node and zero or more replica nodes.

To initialize a [`GlideClusterClient`](https://github.com/valkey-io/valkey-glide/blob/main/java/client/src/main/java/glide/api/GlideClusterClient.java), you need to provide a [`GlideClusterClientConfiguration`](https://github.com/valkey-io/valkey-glide/blob/main/java/client/src/main/java/glide/api/models/configuration/GlideClusterClientConfiguration.java) that includes the addresses of initial seed nodes. Valkey GLIDE automatically discovers the entire cluster topology, eliminating the necessity of explicitly listing all cluster nodes.

#### **Connecting to a Cluster**

The `NodeAddress` class represents the host and port of a cluster node. The host can be either an IP address, a hostname, or a fully qualified domain name (FQDN).

#### Example - Connecting to a cluster

```java
import glide.api.GlideClusterClient;
import glide.api.models.configuration.GlideClusterClientConfiguration;
import glide.api.models.configuration.NodeAddress;

NodeAddress address = NodeAddress.builder()
    .host("address.example.com")
    .port(6379)
    .build();

GlideClusterClientConfiguration config = GlideClusterClientConfiguration.builder()
    .address(address)
    .build();

GlideClusterClient clusterClient = GlideClusterClient.createClient(config).get();
```

#### Request Routing

In the cluster, data is divided into slots, and each primary node within the cluster is responsible for specific slots. Valkey GLIDE adheres to [Valkey OSS guidelines](https://valkey.io/topics/command-tips/#request-policy) when determining the node(s) to which a command should be sent in clustering mode. 

For more details on the routing of specific commands, please refer to [the documentation within the code](https://github.com/valkey-io/valkey-glide/blob/main/java/client/src/main/java/glide/api/models/configuration/RequestRoutingConfiguration.java) for routing configuration.

#### Response Aggregation

When requests are dispatched to multiple shards in a cluster (as discussed in the Request routing section), the client needs to aggregate the responses for a given command. Valkey GLIDE follows [Valkey OSS guidelines](https://valkey.io/topics/command-tips/#response-policy) for determining how to aggregate the responses from multiple shards within a cluster. 

To learn more about response aggregation for specific commands, please refer to [the documentation within the code](https://github.com/valkey-io/valkey-glide/blob/main/java/client/src/main/java/glide/api/models/ClusterValue.java).

#### Topology Updates

The cluster's topology can change over time. New nodes can be added or removed, and the primary node owning a specific slot may change. Valkey GLIDE is designed to automatically rediscover the topology whenever the server indicates a change in slot ownership. This ensures that the Valkey GLIDE client stays in sync with the cluster's topology.

### Standalone 

Valkey GLIDE also supports Standalone deployments, where the database is hosted on a single primary node, optionally with replica nodes. To initialize a `GlideClient` for a standalone setup, you should create a `GlideClientConfiguration` that includes the addresses of primary and all replica nodes.

#### **Example - Connecting to a standalone** 

```java
import glide.api.GlideClient;
import glide.api.models.configuration.GlideClientConfiguration;
import glide.api.models.configuration.NodeAddress;

GlideClientConfiguration config = GlideClientConfiguration.builder()
    .address(NodeAddress.builder()
        .host("primary.example.com")
        .port(6379)
        .build())
    .address(NodeAddress.builder()
        .host("replica1.example.com")
        .port(6379)
        .build())
    .address(NodeAddress.builder()
        .host("replica2.example.com")
        .port(6379)
        .build())
    .build();

GlideClient standaloneClient = GlideClient.createClient(config).get();
```

## Valkey Commands

For information on the supported commands and their corresponding parameters, we recommend referring to [the documentation in the code](https://github.com/valkey-io/valkey-glide/tree/main/java/client/src/main/java/glide/api/commands). This documentation provides in-depth insights into the usage and options available for each command.

### Async Command API

Valkey-Glide provides an async command API.  All single commands (including MULTI/EXEC, and EVAL) return a asynchronous promise to complete the command wrapped by a `CompletableFuture`.  The `CompletableFuture` object will return a result when the action is completed, or will throw an `Exception` if the action times out, is cancelled, or is interrupted.  If the command is otherwise unsuccessful, the result will contain an error result and message.  

Asynchronous APIs lend themselves well to concurrent calls.  See the [BenchmarkingApp](https://github.com/valkey-io/valkey-glide/blob/main/java/benchmarks/src/main/java/glide/benchmarks/utils/Benchmarking.java#L116) for an example on how to execute and handle results using an `ExecutorService`.  

```java
ExecutorService executor =
    new ThreadPoolExecutor(
        0,
        Integer.MAX_VALUE,
        60L,
        TimeUnit.SECONDS,
        new SynchronousQueue<Runnable>(),
        // include a RejectedExecutionHandler, as some threads may be interrupted
        (r, poolExecutor) -> {
            if (!poolExecutor.isShutdown()) {
                try {
                    poolExecutor.getQueue().put(r);
                } catch (InterruptedException e) {
                    throw new RuntimeException("interrupted");
                }
            }
        });
```

The action can be executed in a separate thread by the `Executor`, for example:

```java
List<CompletableFuture<String>> getCommandTasks = new ArrayList<>();
getCommandTasks.add(CompletableFuture.supplyAsync(
    () -> {
        try {
            return client.get("myKey").get();
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    },
    executor
));

CompletableFuture<String>[] completableAsyncTaskArray =
    getCommandTasks.toArray(new CompletableFuture[getCommandTasks.size()]);

try {
    // wait for all futures to complete
    CompletableFuture.allOf(completableAsyncTaskArray).get();
} catch (InterruptedException | ExecutionException e) {
    e.printStackTrace();
    throw new RuntimeException(e);
}
```

### Command String Arguments
Valkey strings store sequences of bytes, that may include text, serialized objects, or binary arrays. As such, to pass Valkey strings as arguments to commands, or receive Valkey strings in responses, Glide offers two APIs:
1. `String`:  for common case `UTF-8` converted strings keys and `String` objects can be passed and receives as a Java `String`.
2. `GlideString`:  to pass `byte[]` data, a `GlideString` container object can be passed as an argument to a command or received as a response from a command.

A rule about the API:
* Command signatures either take and return `String`'s or `GlideString`'s, but not both.
* `String`'s are returned if the commands are passed in `String`'s. e.g `CompletableFuture<String[]> mget(String[] keys)`
* `GlideStrings`'s are returned if the commands are passed in `GlideStrings`'s. e.g `CompletableFuture<GlideString[]> mget(GlideString[] keys)`

Arguments for commands that require a `String` can also be substituted with `GlideString` in order to pass in or return a binary value.
* `gs()` is a static constructor that can be called with a `byte[]` or `String` argument to convert to `GlideString`. For example,
```java
byte[] byteKey = Base64.getDecoder().decode("byteKey");
client.set(gs(byteKey), gs("GlideString value")).get();
```
* A `GlideString byte[]` object can be converted to `UTF-8 String` by calling `.getString()` on the `GlideString` object. For example,
```java
client.get(gs(byteKey)).get();              // "GlideString value" as a GlideString
client.get(gs(byteKey)).get().getString();  // "GlideString value" as a String
```

### Batch and Pipelining (Glide 2.0)

In Valkey Glide 2.0, the concept of Batch and ClusterBatch replaces the previous Transaction and ClusterTransaction APIs. 
This change provides greater flexibility by supporting both atomic batches (Transactions) and non-atomic batches (Pipelining), while ensuring easy configuration and clear, detailed examples for each scenario.

#### Overview
Glide 2.0 introduces a robust Batch API with two primary modes:

* Atomic Batch: Guarantees that all commands in a batch execute as a single, atomic unit. No other commands can interleave (similar to [MULTI](https://valkey.io/commands/multi/)/[EXEC](https://valkey.io/commands/exec/)).
* Non-Atomic Batch (Pipeline): Sends multiple commands in one request without atomic guarantees. Commands can span multiple slots/nodes in a cluster and do not block other operations from being processed between them.

Both modes leverage the same classes—Batch for standalone mode and ClusterBatch for cluster mode—distinguished by an isAtomic flag. Extra configuration is provided via BatchOptions or ClusterBatchOptions, allowing control over timeouts, routings, and retry strategies.

#### Key Concepts

##### Atomic Batch (Transaction)

* Definition: A set of commands executed together as a single, indivisible operation.
* Guarantees: Sequential execution without interruption. Other clients cannot interleave commands between the batched operations.
* Slot Constraint (Cluster Mode): When running against a cluster, all keys in an atomic batch must map to the same hash slot. Mixing keys from different slots will cause the transaction to fail.
* Underlying Valkey: Equivalent to [MULTI](https://valkey.io/commands/multi/)/[EXEC](https://valkey.io/commands/exec/) Valkey commands.
* Use Case: When you need consistency and isolation.
* See: [Valkey Transactions](https://valkey.io/topics/transactions/).

##### Non-Atomic Batch (Pipeline)

* Definition: A group of commands sent in a single request, but executed without atomicity or isolation.
* Behavior: Commands may be processed on different slots/nodes (in cluster mode), and other operations from different clients may interleave during execution.
* Underlying Valkey: Similar to pipelining, minimizing round-trip latencies by sending all commands at once.
* Use Case: Bulk reads or writes where each command is independent.
* See: [Valkey Pipelines](https://valkey.io/topics/pipelining/).

#### Classes and API
##### `Batch`
For **standalone** (non-cluster, cluster mode disabled) clients.
```java
import glide.api.models.Batch;

// Create an atomic batch (transaction)
Batch batch = new Batch(true);
// Create a non-atomic batch (pipeline)
Batch pipeline = new Batch(false);
```
> Note: Standalone Batches are executed on primary node.

##### `ClusterBatch`
For **cluster** (cluster mode enabled) clients (Mirrors Batch but routes commands based on slot ownership, splitting into sub-pipelines if needed, [Read more in Multi-Node support]()). 
```java
import glide.api.models.ClusterBatch;

// Create an atomic cluster batch (must use keys mapping to same slot)
ClusterBatch atomicCluster = new ClusterBatch(true);
// Create a non-atomic cluster batch (pipeline may span multiple slots)
ClusterBatch pipelineCluster = new ClusterBatch(false);
```
> **Note:** When `isAtomic = true`, all keys in the `ClusterBatch` must map to the same slot. Attempting to include keys from different slots will result in an exception. Read more in [Multi-Node support]().
> If the client is configured to read from replicas (ReplicaPrefered, AZ_AFFINITY,  AZ_AFFINITY_REPLICAS_AND_PRIMARY) read commands may be routed to the replicas, in a round robin manner, if this behavior impacts your application, consider creating a dedicated client, with the desired ReadFrom configuration.

##### Error handling - `Raise on Error`
Determines how errors are surfaced when calling `exec(...)`. It is passed directly:
```java
// Standalone Mode
CompletableFuture<Object[]> exec(Batch batch, boolean raiseOnError);
CompletableFuture<Object[]> exec(Batch batch, boolean raiseOnError, BatchOptions options);
// Cluster Mode
CompletableFuture<Object[]> exec(ClusterBatch batch, boolean raiseOnError);
CompletableFuture<Object[]> exec(ClusterBatch batch, boolean raiseOnError, ClusterBatchOptions options);
```
** Behavior: ** 
* `raiseOnError = true`:

When set to true, the first encountered error within the batch (after all configured retries and redirections have been executed) is raised as a RequestException.

* `raiseOnError = false`:
    * When set to false, errors are returned as part of the response array rather than thrown.
    * Each failed command’s error details appear as a RequestException instance in the corresponding position of the returned Object[].
    * Allows processing of both successful and failed commands together.

**Example: **
```java
// Cluster pipeline with raiseOnError = false
ClusterBatch batch = new ClusterBatch(false);
batch.set("key", "value")          // OK
      .lpop("key")                 // WRONGTYPE error (not a list)
      .rename("non-existing-key", "{non-existing-key}:1"); // NO SUCH KEY error
var res = glideClusterClient.exec(batch, false).get();
System.out.println("Result is: " + Arrays.toString(res));
// Output: Result is: [OK, glide.api.models.exceptions.RequestException: WRONGTYPE: Operation against a key holding the wrong kind of value, glide.api.models.exceptions.RequestException: An error was signalled by the server: - ResponseError: no such key]
```
```java
// Transaction with raiseOnError = true
Batch batch = new Batch(true)
    .set("keyA", "valueA")        // OK
    .lpop("keyA")                 // WRONGTYPE error (not a list)
    .get("keyB");                 // Would be queued but not executed if error occurs first

try {
    Object[] results = glideClient.exec(batch, true).get();
} catch (RequestException e) {
    System.err.println("Batch execution aborted: " + e.getMessage());
    // Example output: Batch execution aborted: WRONGTYPE: Operation against a key holding the wrong kind of value
}
```

###### `BatchOptions`
Configuration for **standalone** batches.

| Option    | Type      | Default                                       | Description                                                                                                          |
|-----------|-----------|-----------------------------------------------|---------------------------------------------------|
| `timeout` | `Integer` | Client-level request  timeout (e.g., 5000 ms) | Maximum time in milliseconds to wait for the batch response. If exceeded, a timeout error is returned for the batch. |

##### `ClusterBatchOptions`
`Configuration for cluster batches.`

|      Option     |             Type            |            Default            |                                                                            Description                                                                            |
|:---------------:|:---------------------------:|:-----------------------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|    `timeout`    |          `Integer`          |    Client’s requestTimeout    |                                              Maximum time in milliseconds to wait for entire cluster batch response.                                              |
| `retryStrategy` | `ClusterBatchRetryStrategy` | null (defaults to no retries) | Configures retry settings for server and connection errors. Not supported if<br>`isAtomic = true` — retry strategies only apply to non-atomic (pipeline) batches. |
|     `route`     |      `SingleNodeRoute`      |              null             |                                                       Configures single-node routing for the batch request.                                                       |

##### `ClusterBatchRetryStrategy`
Defines retry behavior (only for **non-atomic** cluster batches). 
|         Option         |    Type   | Default |                                                               Description                                                               |
|:----------------------:|:---------:|:-------:|:---------------------------------------------------------------------------------------------------------------------------------------:|
|   `retryServerError`   | `boolean` | `false` |                 Retry commands that fail with retriable server errors (e.g.`TRYAGAIN`). May cause out-of-order results.                 |
| `retryConnectionError` | `boolean` | `false` | Retry entire batch on connection failures. May cause duplicate executions since server might have processed the request before failure. |

```java
import glide.api.models.BatchRetryStrategy;

ClusterBatchRetryStrategy retryStrategy = ClusterBatchRetryStrategy.builder()
    .retryServerError(true)
    .retryConnectionError(true)
    .build();
```
> **Note:** The ClusterBatchRetryStrategy configuration is only for non-atomic cluster batches, If provided for an atomic cluster batch (a cluster transaction), an error will be thrown.

##### Full usage:
```java
import glide.api.models.ClusterBatchOptions;
import glide.api.models.commands.batch.ClusterBatchRetryStrategy;
import static glide.api.models.configuration.RequestRoutingConfiguration.SimpleSingleNodeRoute.RANDOM;

ClusterBatchOptions options = ClusterBatchOptions.builder()
    .timeout(1000)                    // 1-second timeout
    .retryStrategy(
        ClusterBatchRetryStrategy.builder()
            .retryServerError(true)     // Retry on server errors
            .retryConnectionError(false)// Do not retry on connection errors
            .build()
    )
    .route(RANDOM) // Route the batch to a random node
    .build();
```

#### Configuration Details
##### Timeout
* Specifies the maximum time (in milliseconds) to wait for the batch (atomic or non-atomic) request to complete.
* If the timeout is reached before receiving all responses, the batch fails with a timeout error.
* Defaults to the client’s `requestTimeout` if not explicitly set.

##### Retry Strategies (Cluster Only, Non-Atomic Batches) 
**Retry on Server Errors**
* Applies when a command fails with a retriable server error (e.g., `TRYAGAIN`).
* Glide will automatically retry the failed command on the same node or the new master, depending on the topology update.
* ⚠️ **Caveat**: Retried commands may arrive later than subsequent commands, leading to out-of-order execution if commands target the same slot.

**Retry on Connection Errors**
* If a connection error occurs, the entire batch (or sub-pipeline, [Read more in Multi-Node support]())  is retried from the start.
* ⚠️ **Caveat**: If the server received and processed some or all commands before the connection failure, retrying the batch may lead to duplicate executions.

##### Route (Cluster Only)

Configures single-node routing for the batch request. The client will send the batch to the specified node defined by `route`.
If a redirection error occurs:

* **For Atomic Batches (Transactions):** The entire transaction will be redirected.
* **For Non-Atomic Batches (Pipelines):** only the commands that encountered redirection errors will be redirected.

#### Usage Examples
##### Standalone (Atomic Batch)
```java
import glide.api.GlideClient;
import glide.api.models.configuration.GlideClientConfiguration;
import glide.api.models.Batch;
import glide.api.models.BatchOptions;
import glide.api.models.exceptions.RequestException;

// Create client configuration
GlideClientConfiguration config = GlideClientConfiguration.builder()
    .address(NodeAddress.builder().host("localhost").port(6379).build())
    .build();

// Initialize client
GlideClient client = GlideClient.createClient(config).get();

// Configure batch options
BatchOptions options = BatchOptions.builder()
    .timeout(2000)   // 2-second timeout
    .build();

// Create atomic batch
Batch atomicBatch = new Batch(true)
    .set("account:source", "100")
    .set("account:dest", "0")
    .incrBy("account:dest", 50)
    .decrBy("account:source", 50)
    .get("account:source");

// Execute with raiseOnError = true
try {
    Object[] results = client.exec(atomicBatch, true, options).get();
    System.out.println("Atomic Batch Results: " + Arrays.toString(results));
    // Atomic Batch Results: ["OK", "OK", 50, 50, "50"]
} catch (RequestException e) {
    System.err.println("Batch failed: " + e.getMessage());
}
```
##### Standalone (Non-Atomic Batch)
```java
import glide.api.GlideClient;
import glide.api.models.Batch;
import glide.api.models.BatchOptions;

// Create client configuration
GlideClientConfiguration config = GlideClientConfiguration.builder()
    .address(NodeAddress.builder().host("localhost").port(6379).build())
    .build();

// Initialize client
GlideClient client = GlideClient.createClient(config).get();

// Configure batch options
BatchOptions options = BatchOptions.builder()
    .timeout(2000)   // 2-second timeout
    .build();

Batch pipeline = new Batch(false)
    .set("temp:key1", "value1")
    .set("temp:key2", "value2")
    .get("temp:key1")
    .get("temp:key2");

Object[] results = client.exec(pipeline, false, options).get();
System.out.println("Pipeline Results: " + Arrays.toString(results));
// Pipeline Results: ["OK", "OK", "value1", "value2"]
```

##### Cluster (Atomic Batch)
```java
import glide.api.models.ClusterBatch;
import glide.api.models.ClusterBatchOptions;
import glide.api.models.exceptions.RequestException;
import glide.api.models.configuration.GlideClusterClientConfiguration;
import glide.api.models.NodeAddress;
import glide.api.GlideClusterClient;

// Initialize cluster client
GlideClusterClientConfiguration config = GlideClusterClientConfiguration.builder()
    .address(
        NodeAddress.builder()
            .host("127.0.0.1")
            .port(6379)
            .build()
    )
    .build();

// Initialize client
GlideClusterClient glideClusterClient = GlideClusterClient.createClient(config).get();

// Configure atomic batch options
ClusterBatchOptions options = ClusterBatchOptions.builder()
    .timeout(3000)   // 3-second timeout
    .build();

// Create atomic cluster batch (all keys map to same slot)
ClusterBatch atomicClusterBatch = new ClusterBatch(true)
    .set("user:100:visits", "1")    
    .incrBy("user:100:visits", 5)    
    .get("user:100:visits");        

// Execute with raiseOnError = true
try {
    Object[] clusterResults = glideClusterClient.exec(atomicClusterBatch, true, options).get();
    System.out.println("Atomic Cluster Batch: " + Arrays.toString(clusterResults));
    // Expected- Atomic Cluster Batch: ["OK", 6, "6"]
} catch (RequestException e) {
    System.err.println("Atomic cluster batch failed: " + e.getMessage());
}
```
> **Important:** If you attempt to include keys from different slots, the batch creation will throw an exception informing you that keys must map to the same slot when `isAtomic = true`.

##### Cluster (Non-Atomic Batch / Pipeline)
```java
import glide.api.models.ClusterBatch;
import glide.api.models.ClusterBatchOptions;
import glide.api.models.commands.batch.ClusterBatchRetryStrategy;
import glide.api.models.configuration.GlideClusterClientConfiguration;
import glide.api.models.NodeAddress;
import glide.api.GlideClusterClient;

// Initialize cluster client
GlideClusterClientConfiguration config = GlideClusterClientConfiguration.builder()
    .address(
        NodeAddress.builder()
            .host("localhost")
            .port(6379)
            .build()
    )
    .build();

GlideClusterClient glideClusterClient = GlideClusterClient.createClient(config).get();

// Configure retry strategy and pipeline options
ClusterBatchRetryStrategy retryStrategy = ClusterBatchRetryStrategy.builder()
    .retryServerError(false)
    .retryConnectionError(true)
    .build();

ClusterBatchOptions pipelineOptions = ClusterBatchOptions.builder()
    .timeout(5000)                          // 5-second timeout
    .retryStrategy(retryStrategy)
    .build();

// Create pipeline spanning multiple slots
ClusterBatch pipelineCluster = new ClusterBatch(false)
    .set("page:home:views", "100")     
    .incrBy("page:home:views", 25)       
    .get("page:home:views")              
    .lpush("recent:logins", "user1")   
    .lpush("recent:logins", "user2")   
    .lrange("recent:logins", 0, 1);      

// Execute with raiseOnError = false
Object[] pipelineResults = glideClusterClient.exec(pipelineCluster, false, pipelineOptions).get();
System.out.println("Pipeline Cluster Results: " + Arrays.toString(pipelineResults));
// Pipeline Cluster Results: ["OK", 125, "125", 1, 2, ["user2", "user1"]]
```

### Multi-Node Support

While atomic batches (transactions) are restricted to a single Valkey node— all commands must map to the same hash slot in cluster mode—non-atomic batches (pipelines) can span multiple nodes. This enables operations that involve keys located in different slots or even multi-node commands.

When Glide processes a pipeline:

1. **Slot Calculation and Routing:** For each key-based command (e.g., `GET`, `SET`), Glide computes the hash slot and determines which node owns that slot. If a command does not reference a key (e.g., `INFO`), it follows the command’s default request policy.
2. **Grouping into Sub-Pipelines:** Commands targeting the same node are grouped together into a sub-pipeline. Each sub-pipeline contains all commands destined for a specific node.
3. **Dispatching Sub-Pipelines:** Glide sends each sub-pipeline independently to its target node as a pipelined request.
4. **Aggregating Responses:** Once all sub-pipelines return their results, Glide reassembles the responses into a single array, preserving the original command order. Multi-node commands are automatically split and dispatched appropriately.

**Retry Strategy in Pipelines**

When errors occur during pipeline execution, Glide handles them efficiently and granularly — each command in the pipeline receives its own response, whether successful or not. This means pipeline execution is not all-or-nothing: some commands may succeed while others may return errors (See [ClusterBatchRetryStrategy configuration]() and [Error handling]() for how to handle these errors programmatically).

Glide distinguishes between different types of errors and handles them as follows:

* **Redirection Errors (e.g., `MOVED` or `ASK`):**
    These are always handled automatically. Glide will update the topology map if needed and redirect the command to the appropriate node, regardless of the retry configuration.
* **Retriable Server Errors (e.g., `TRYAGAIN`):**
    If the `retryServerError` option is enabled in the batch's retry strategy, Glide will retry commands that fail with retriable server errors. 
    ⚠️ Retrying may cause out-of-order execution for commands targeting the same slot.
* **Connection Errors:**
    If the `retryConnectionError` option is enabled, Glide will retry the batch if a connection failure occurs. 
    ⚠️ Retrying after a connection error may result in duplicate executions, since the server might have already received and processed the request before the error occurred.

Retry strategies are currently supported only for **non-atomic (pipeline) cluster batches.** You can configure these using the `ClusterBatchRetryStrategy` options:

* `retryServerError:` Retry on server errors.
* `retryConnectionError:` Retry on connection failures.

**Example Scenario:**

Suppose you issue the following commands:

```
MGET key {key}:1
SET key "value"
```
When keys are empty, the result is expected to be:
```
[null, null]
OK
```

However, suppose the slot of `key` is migrating. In this case, both commands will return an `ASK` error and be redirected. 
Upon `ASK` redirection, a multi-key command (like `MGET`) may return a `TRYAGAIN` error (triggering a retry), while the `SET` command succeeds immediately. 
This can result in an unintended reordering of commands if the first command is retried after the slot stabilizes:
```
["value", null]
OK
```

### Deprecation Notice

* **Deprecated Classes:** `Transaction` and `ClusterTransaction` are deprecated in Glide 2.0.
* **Replacement:** Use `Batch` or `ClusterBatch` with `isAtomic = true` to achieve transaction-like (atomic) behavior.
* **Migration Tips**:

    1. Replace calls to `new Transaction()` with `new Batch(true)`.
    2. Replace calls to `new ClusterTransaction()` with `new ClusterBatch(true)`.
    3. Replace `client.exec(transaction)` with `client.exec(batch, raiseOnError)` or `client.exec(batch, raiseOnError, options)`.

## Client Usage

### Command Concurrency

All GLIDE commands make asynchronous calls using CompletableFuture responses.  

### Tracking resources

GLIDE 1.2 introduces a new NONE Valkey API: `getStatistics` which returns a `HashMap` with (currently) 2 properties (available for both `GlideClient` & `GlideClusterClient`):

- `total_connections` contains the number of active connections across **all** clients
- `total_clients` contains the number of active clients (regardless of its type)

```java
import glide.api.GlideClusterClient;
import glide.api.models.configuration.GlideClusterClientConfiguration;
import glide.api.models.configuration.NodeAddress;

GlideClusterClient config = GlideClusterClientConfiguration.builder()
    .address(NodeAddress.builder()
        .host("address.example.com")
        .port(6379).build())
    .requestTimeout(500)
    .build();

GlideClusterClient client = GlideClusterClient.createClient(config).get();
HashMap<String, String> stats = client.getStatistics();
// do something with the `stats`
```

## Advanced Configuration Settings

### Authentication

By default, when connecting to Valkey, Valkey GLIDEs operates in an unauthenticated mode.

Valkey GLIDE also offers support for an authenticated connection mode. 

In authenticated mode, you have the following options:

* Use both a username and password, which is recommended and configured through [ACLs](https://valkey.io/docs/topics/acl/) on the server.
* Use a password only, which is applicable if the server is configured with the [requirepass](https://valkey.io/topics/security/#authentication) setting.

To provide the necessary authentication credentials to the client, you can use the `ServerCredentials` class.

#### Example - Connecting with Username and Password to a Cluster

```java
import glide.api.GlideClusterClient;
import glide.api.models.configuration.GlideClusterClientConfiguration;
import glide.api.models.configuration.NodeAddress;
import glide.api.models.configuration.ServerCredentials;

GlideClusterClientConfiguration config = GlideClusterClientConfiguration.builder() 
    .address(NodeAddress.builder()
        .host("address.example.com")
        .port(6379)
        .build())
    .credentials(ServerCredentials.builder()
        .username("user1")
        .password("passwordA")
        .build())
    .build();

GlideClusterClient client = GlideClusterClient.createClient(config).get();
```


#### Example - Connecting with Username and Password to a Standalone

```java
import glide.api.GlideClient;
import glide.api.models.configuration.GlideClientConfiguration;
import glide.api.models.configuration.NodeAddress;
import glide.api.models.configuration.ServerCredentials;

GlideClientConfiguration config = GlideClientConfiguration.builder()
    .address(NodeAddress.builder()
        .host("primary.example.com")
        .port(6379)
        .build())
    .credentials(ServerCredentials.builder()
        .username("user1")
        .password("passwordA")
        .build())
    .build();

GlideClient client = GlideClient.createClient(config).get();
```

#### Example - Using IAM Authentication with GLIDE for ElastiCache and MemoryDB
See the [General Concepts](https://github.com/valkey-io/valkey-glide/wiki/General-Concepts#using-iam-authentication-with-glide-for-elasticache-and-memorydb) section for a detailed explanation about using IAM authentication with GLIDE.

The example below utilizes the AWS SDK for the IAM token generation. Please refer to the [AWS SDK docs](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/auth-iam.html) for a detailed explanation regarding generating the IAM token.

**Token generation -**

This token generation example uses AWS SDK for Java v2. For token generation using AWS SDK for Java v1, see example below.

```java
import java.net.URI;
import java.time.Duration;
import software.amazon.awssdk.auth.credentials.AwsCredentialsProvider;
import software.amazon.awssdk.auth.credentials.DefaultCredentialsProvider;
import software.amazon.awssdk.http.SdkHttpMethod;
import software.amazon.awssdk.http.SdkHttpRequest;
import software.amazon.awssdk.http.auth.aws.signer.AwsV4FamilyHttpSigner.AuthLocation;
import software.amazon.awssdk.http.auth.aws.signer.AwsV4HttpSigner;
import software.amazon.awssdk.utils.StringUtils;

class ElasticachePasswordGenerator {
    private final AwsV4HttpSigner awsV4HttpSigner;
    private final AwsCredentialsProvider credentialsProvider;

    private final String cacheName;
    private final String cacheRegion;
    private final String userId;
    private final boolean isServerless;

    private static final String FAKE_SCHEME = "https://";

    ElasticachePasswordGenerator(
            final String cacheName,
            final String cacheRegion,
            final String userId,
            final AwsV4HttpSigner awsV4HttpSigner,
            final AwsCredentialsProvider credentialsProvider,
            final boolean isServerless) {
        this.cacheName = cacheName;
        this.cacheRegion = cacheRegion;
        this.userId = userId;
        this.awsV4HttpSigner = awsV4HttpSigner;
        this.credentialsProvider = credentialsProvider;
        this.isServerless = isServerless;
    }

    public static ElasticachePasswordGenerator create(
            final String cacheName, final String cacheRegion, final String userId, final boolean isServerless) {
        if (StringUtils.isEmpty(cacheName)) {
            throw new IllegalArgumentException("cacheName must be provided");
        }

        if (StringUtils.isEmpty(cacheRegion)) {
            throw new IllegalArgumentException("cacheRegion must be provided");
        }

        if (StringUtils.isEmpty(userId)) {
            throw new IllegalArgumentException("userId must be provided");
        }

        return new ElasticachePasswordGenerator(
                cacheName, cacheRegion, userId, AwsV4HttpSigner.create(), DefaultCredentialsProvider.create(), isServerless);
    }

    public String generatePassword() {
        final var requestUri = URI.create(String.format("%s%s/", FAKE_SCHEME, cacheName));
        final var requestBuilder = SdkHttpRequest.builder()
                .method(SdkHttpMethod.GET)
                .uri(requestUri)
                .appendRawQueryParameter("Action", "connect")
                .appendRawQueryParameter("User", userId);
        if (this.isServerless) {
            requestBuilder.appendRawQueryParameter("ResourceType", "ServerlessCache");
        }

        final var cacheRequest = requestBuilder.build();


        final var signedRequest = awsV4HttpSigner.sign(signRequest -> signRequest
                .request(cacheRequest)
                .identity(credentialsProvider.resolveCredentials())
                .putProperty(AwsV4HttpSigner.EXPIRATION_DURATION, Duration.ofMinutes(15))
                .putProperty(AwsV4HttpSigner.SERVICE_SIGNING_NAME, "elasticache")
                .putProperty(AwsV4HttpSigner.REGION_NAME, cacheRegion)
                .putProperty(AwsV4HttpSigner.AUTH_LOCATION, AuthLocation.QUERY_STRING));

        return signedRequest.request().getUri().toString().replace(FAKE_SCHEME, "");
    }
}
```

**Usage example -**
```java
import glide.api.GlideClusterClient;
import glide.api.models.configuration.NodeAddress;
import glide.api.models.configuration.GlideClusterClientConfiguration;
import glide.api.models.configuration.ServerCredentials;
import static glide.api.models.GlideString.gs;
import java.util.concurrent.ExecutionException;

public class Main {
    public static void main(String[] args) {
        runGlideExamples();
    }
    private static void runGlideExamples() {
        try {
            String host = "your-hostname";
            String cacheName = "your-cluster-name";
            String username = "your-username";
            String region = "us-east-1";
            Integer port = 6379;
            boolean useSsl = true;
            boolean isServerless = true;
    
            ElasticachePasswordGenerator PassordGenerator = ElasticachePasswordGenerator.create(cacheName, region, username, isServerless);
            String iamAuthToken = PassordGenerator.generatePassword();
            System.out.println(iamAuthToken);
    
            ServerCredentials my_credentials = ServerCredentials.builder()
                .username(username)
                .password(iamAuthToken)
                .build();

            
            GlideClusterClientConfiguration config =
                    GlideClusterClientConfiguration.builder()
                            .address(NodeAddress.builder()
                                    .host(host)
                                    .port(port)
                                    .build())
                            .useTLS(useSsl)
                            .credentials(my_credentials)
                            .build();
            try {
                GlideClusterClient client = GlideClusterClient.createClient(config).get();
                System.out.println("PING: " + client.ping(gs("PING")).get());

                // Update password dynamically
                String newIAMAuthToken = PassordGenerator.generatePassword();
                client.updateConnectionPassword(newIAMAuthToken, false);
                
                System.out.println("PING: " + client.ping(gs("PING")).get());

                // To perform immediate re-authentication, set the second parameter to true
                client.updateConnectionPassword(newIAMAuthToken, true);

                System.out.println("PING: " + client.ping(gs("PING")).get());

                }  catch (ExecutionException | InterruptedException e) {
                System.out.println("Glide example failed with an exception: ");
                e.printStackTrace();
                }
            } catch (Exception e) {
                System.out.println("Received error: " + e.getMessage());
                e.printStackTrace();
            }
        }
    }
```

**Token generation using AWS Java SDK v1**

NOTE: Java SDK v1 is going to be [EOS effective December 31, 2025](https://aws.amazon.com/blogs/developer/announcing-end-of-support-for-aws-sdk-for-java-v1-x-on-december-31-2025/). 

**Token generation (Java SDK v1)** - 
```java
import com.amazonaws.auth.AWSCredentials;
import com.amazonaws.auth.AWSCredentialsProvider;
import com.amazonaws.auth.DefaultAWSCredentialsProviderChain;
import com.amazonaws.http.HttpMethodName;
import com.amazonaws.Request;
import com.amazonaws.DefaultRequest;
import com.amazonaws.auth.AWS4Signer;
import org.apache.http.NameValuePair;
import org.apache.http.message.BasicNameValuePair;
import org.apache.http.client.utils.URIBuilder;
import org.joda.time.DateTime;
import org.joda.time.Duration;
import java.net.URI;
import java.net.URISyntaxException;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

public class ElastiCacheIAMProvider {
    private static final HttpMethodName REQUEST_METHOD = HttpMethodName.GET;
    private static final String REQUEST_PROTOCOL = "http://";
    private static final String PARAM_ACTION = "Action";
    private static final String PARAM_USER = "User";
    private static final String PARAM_RESOURCE_TYPE = "ResourceType";
    private static final String RESOURCE_TYPE_SERVERLESS_CACHE = "ServerlessCache";
    private static final String ACTION_NAME = "connect";
    private static final String SERVICE_NAME = "elasticache";
    private static final long TOKEN_EXPIRY_SECONDS = 900;

    private final String userId;
    private final String cacheName;
    private final String region;
    private final boolean isServerless;

    public ElastiCacheIAMProvider(String userId, String cacheName, String region, boolean isServerless) {
        this.userId = userId;
        this.cacheName = cacheName;
        this.region = region;
        this.isServerless = isServerless;
    }

    public String toSignedRequestUri() throws URISyntaxException {
        AWSCredentialsProvider credentialsProvider = new DefaultAWSCredentialsProviderChain();
        AWSCredentials credentials = credentialsProvider.getCredentials();
        Request<Void> request = getSignableRequest();
        sign(request, credentials);
        return new URIBuilder(request.getEndpoint())
            .addParameters(toNamedValuePair(request.getParameters()))
            .build()
            .toString()
            .replace(REQUEST_PROTOCOL, "");
    }

    private <T> Request<T> getSignableRequest() {
        Request<T> request  = new DefaultRequest<>(SERVICE_NAME);
        request.setHttpMethod(REQUEST_METHOD);
        request.setEndpoint(getRequestUri());
        request.addParameter(PARAM_ACTION, ACTION_NAME);
        request.addParameter(PARAM_USER, userId);
        if (isServerless) {
            request.addParameter(PARAM_RESOURCE_TYPE, RESOURCE_TYPE_SERVERLESS_CACHE);
        }
        return request;
    }

    private URI getRequestUri() {
        return URI.create(String.format("%s%s/", REQUEST_PROTOCOL, cacheName));
    }

    private <T> void sign(Request<T> request, AWSCredentials credentials) {
        AWS4Signer signer = new AWS4Signer();
        signer.setRegionName(region);
        signer.setServiceName(SERVICE_NAME);

        DateTime dateTime = DateTime.now();
        dateTime = dateTime.plus(Duration.standardSeconds(TOKEN_EXPIRY_SECONDS));

        signer.presignRequest(request, credentials, dateTime.toDate());
    }

    private static List<NameValuePair> toNamedValuePair(Map<String, List<String>> in) {
        return in.entrySet().stream()
            .map(e -> new BasicNameValuePair(e.getKey(), e.getValue().get(0)))
            .collect(Collectors.toList());
    }
}
```

**Usage example** - 
```java
import glide.api.GlideClusterClient;
import glide.api.models.configuration.NodeAddress;
import glide.api.models.configuration.GlideClusterClientConfiguration;
import glide.api.models.configuration.ServerCredentials;
import static glide.api.models.GlideString.gs;
import java.util.concurrent.ExecutionException;


public class Main {
    public static void main(String[] args) {
        runGlideExamples();
    }
    private static void runGlideExamples() {
        try {
            String host = "example-cluster-endpoint.use1.cache.amazonaws.com";
            String cacheName = "your-cluster-name";
            String username = "your-username";
            String region = "us-east-1";
            Integer port1 = 6379;
            boolean useSsl = true;
            boolean isServerless = true;
    
            ElastiCacheIAMProvider iamAuthTokenProvider = new ElastiCacheIAMProvider(username, cacheName, region, isServerless);
            String iamAuthToken = iamAuthTokenProvider.toSignedRequestUri();
            System.out.println(iamAuthToken);
    
            ServerCredentials my_credentials = ServerCredentials.builder()
                .username(username)
                .password(iamAuthToken)
                .build();
            
            GlideClusterClientConfiguration config =
                    GlideClusterClientConfiguration.builder()
                            .address(NodeAddress.builder()
                                    .host(host)
                                    .port(port1)
                                    .build())
                            .useTLS(useSsl)
                            .credentials(my_credentials)
                            .build();
            try {
                GlideClusterClient client = GlideClusterClient.createClient(config).get();
                System.out.println("PING: " + client.ping(gs("PING")).get());

                // Update password dynamically
                String newIAMAuthToken = iamAuthTokenProvider.toSignedRequestUri();
                client.updateConnectionPassword(newIAMAuthToken, false);
                
                System.out.println("PING: " + client.ping(gs("PING")).get());

                // To perform immediate re-authentication, set the second parameter to true
                client.updateConnectionPassword(newIAMAuthToken, true);

                System.out.println("PING: " + client.ping(gs("PING")).get());

                }  catch (ExecutionException | InterruptedException e) {
                System.out.println("Glide example failed with an exception: ");
                e.printStackTrace();
                }
            } catch (java.net.URISyntaxException e) {
                System.out.println("URI Syntax error: " + e.getMessage());
                e.printStackTrace();
            }
        }
    }
```

### TLS

Valkey GLIDE supports secure TLS connections to a data store.

It's important to note that TLS support in Valkey GLIDE relies on [rusttls](https://github.com/rustls/rustls). Currently, Valkey GLIDE employs the default rustls settings with no option for customization.

#### Example - Connecting with TLS Mode Enabled to a Cluster

```java
import glide.api.GlideClusterClient;
import glide.api.models.configuration.GlideClusterClientConfiguration;
import glide.api.models.configuration.NodeAddress;

GlideClusterClientConfiguration config = GlideClusterClientConfiguration.builder()
    .address(NodeAddress.builder()
        .host("adress.example.com")
        .port(6379)
        .build())
    .useTLS(true)
    .build();

GlideClusterClient client = GlideClusterClient.createClient(config).get();
```

#### Example - Connecting with TLS Mode Enabled to a Standalone server

```java
import glide.api.GlideClient;
import glide.api.models.configuration.GlideClientConfiguration;
import glide.api.models.configuration.NodeAddress;

GlideClientConfiguration config = GlideClientConfiguration.builder()
    .address(NodeAddress.builder()
        .host("primary.example.com")
        .port(6379)
        .build())
    .useTLS(true)
    .build();

GlideClient client = GlideClient.createClient(config).get();
```

### Read Strategy

By default, Valkey GLIDE directs read commands to the primary node that owns a specific slot. For applications that prioritize read throughput and can tolerate possibly stale data, Valkey GLIDE provides the flexibility to route reads to replica nodes.

Valkey GLIDE provides support for next read strategies, allowing you to choose the one that best fits your specific use case.

|Strategy	|Description	|
|---	|---	|
|`PRIMARY`	|Always read from primary, in order to get the freshest data.	|
|`PREFER_REPLICA`	|Spread requests between all replicas in a round robin manner. If no replica is available, route the requests to the primary.	|
|`AZ_AFFINITY`	|Spread the read requests between replicas in the same client's availability zone in a round robin manner, falling back to other replicas or the primary if needed.	|
|`AZ_AFFINITY_REPLICAS_AND_PRIMARY`	|Spread the read requests among nodes within the client's availability zone in a round robin manner, prioritizing local replicas, then the local primary, and falling back to other replicas or the primary if needed.	|

#### Example - Use PREFER_REPLICA Read Strategy

```java
import glide.api.GlideClusterClient;
import glide.api.models.configuration.GlideClusterClientConfiguration;
import glide.api.models.configuration.NodeAddress;

GlideClusterClientConfiguration config = GlideClusterClientConfiguration.builder()
    .address(NodeAddress.builder()
        .host("address.example.com")
        .port(6379)
        .build())
    .readFrom(ReadFrom.PREFER_REPLICA)
    .build()
GlideClusterClient client = GlidesClusterClient.createClient(config).get();

client.set("key1", "val1").get();

/// get will read from one of the replicas
client.get("key1").get();
```

#### Example - Use AZ_AFFINITY Read Strategy
If ReadFrom strategy is AZAffinity, 'clientAZ' setting is required to ensures that readonly commands are directed to replicas within the specified AZ if exits.

```java
import glide.api.GlideClusterClient;
import glide.api.models.configuration.GlideClusterClientConfiguration;
import glide.api.models.configuration.NodeAddress;

GlideClusterClientConfiguration config = GlideClusterClientConfiguration.builder()
    .address(NodeAddress.builder()
        .host("address.example.com")
        .port(6379)
        .build())
    .readFrom(ReadFrom.AZ_AFFINITY)
    .clientAZ("us-east-1a")
    .build()
GlideClusterClient client = GlidesClusterClient.createClient(config).get();

client.set("key1", "val1").get();

/// get will read from one of the replicas in the same client's availability zone if exits.
client.get("key1").get();
```

#### Example - Use AZ_AFFINITY_REPLICAS_AND_PRIMARY Read Strategy
If ReadFrom strategy is AZAffinityReplicasAndPrimary, 'clientAZ' setting is required to ensures that readonly commands are directed to replicas or primary within the specified AZ if exits.

```java
import glide.api.GlideClusterClient;
import glide.api.models.configuration.GlideClusterClientConfiguration;
import glide.api.models.configuration.NodeAddress;

GlideClusterClientConfiguration config = GlideClusterClientConfiguration.builder()
    .address(NodeAddress.builder()
        .host("address.example.com")
        .port(6379)
        .build())
    .readFrom(ReadFrom.AZ_AFFINITY_REPLICAS_AND_PRIMARY)
    .clientAZ("us-east-1a")
    .build()
GlideClusterClient client = GlidesClusterClient.createClient(config).get();

client.set("key1", "val1").get();

/// get will read from one of the replicas or the primary in the same client's availability zone if exits.
client.get("key1").get();
```


### Timeouts and Reconnect Strategy

Valkey GLIDE allows you to configure timeout settings and reconnect strategies. These configurations can be applied through the [`GlideClusterClientConfiguration`](https://github.com/valkey-io/valkey-glide/blob/main/java/client/src/main/java/glide/api/models/configuration/GlideClusterClientConfiguration.java) and [`GlideClientConfiguration`](https://github.com/valkey-io/valkey-glide/blob/main/java/client/src/main/java/glide/api/models/configuration/GlideClientConfiguration.java) parameters.


|Configuration setting	|Description	|**Default value**	|
|---	|---	|---	|
|requestTimeout	|This specified time duration, measured in milliseconds, represents the period during which the client will await the completion of a request. This time frame includes the process of sending the request, waiting for a response from the node(s), and any necessary reconnection or retry attempts. If a pending request exceeds the specified timeout, it will trigger a timeout error. If no timeout value is explicitly set, a default value will be employed.	|250 milliseconds	|
|reconnectStrategy	|The reconnection strategy defines how and when reconnection attempts are made in the event of connection failures.	|Exponential backoff	|


#### Example - Setting Increased Request Timeout for Long-Running Commands

```java
import glide.api.GlideClusterClient;
import glide.api.models.configuration.GlideClusterClientConfiguration;
import glide.api.models.configuration.NodeAddress;

GlideClusterClient config = GlideClusterClientConfiguration.builder()
    .address(NodeAddress.builder()
        .host("address.example.com")
        .port(6379).build())
    .requestTimeout(500)
    .build();

GlideClusterClient client = GlideClusterClient.createClient(config).get();
```