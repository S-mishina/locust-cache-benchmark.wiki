# Valkey Cluster

Load testing guide for a Valkey Cluster configuration.

[Valkey](https://valkey.io/) is an open-source in-memory
data store forked from Redis. In cluster mode, keys are
automatically sharded across multiple nodes.
For single-instance setups, see \[[Valkey Standalone]\].

## Prerequisites

- Docker / Docker Compose
- locust-cache-benchmark (`pip install locust-cache-benchmark`)

## 1. Start

Launch a Valkey Cluster using Docker Compose.

```sh
docker compose -f docker-compose-valkey.yml up -d
sleep 180
```

- Image: `valkey/valkey:latest`
- Ports: `7200-7202` (3 nodes, no replicas)

Cluster initialization takes time for the handshake
and slot assignment to complete. Wait **approximately
3 minutes** after startup. The Valkey cluster may take
longer to initialize than Redis Cluster, so `sleep 180`
ensures sufficient wait time.

## 2. Init

Populate the cache with test keys. By default, 1000 keys
are created and distributed across nodes based on their
hash slots.

```sh
locust_cache_benchmark init valkey \
  -f 127.0.0.1 -p 7200 --ssl false
```

You can specify any node's port (7200-7202).
The cluster client automatically discovers all nodes
in the cluster.

Example output:

```text
INFO:root:Creating Valkey connection with pool size: 10
INFO:root:Connecting to Valkey cluster at 127.0.0.1:7200 SSL=false
INFO:root:Valkey connection established successfully
INFO:root:Redis client initialized successfully.
INFO:root:Populating cache with 1000 keys...
INFO:root:Success
INFO:cache_benchmark.main:Valkey connection closed after init.
```

When you see `Populating cache with 1000 keys... Success`,
the initialization is complete.

## 3. Load Test (local)

Run a load test in a single process.

```sh
locust_cache_benchmark loadtest local valkey \
  -f 127.0.0.1 -p 7200 \
  -r 0.5 -d 30 -c 1 -n 1 -k 1 -t 60 --ssl false
```

### Parameter Explanation

| Parameter | Value | Meaning                     |
| --------- | ----- | --------------------------- |
| `-r 0.5`  | 0.5   | Target 50% cache hit ratio  |
| `-d 30`   | 30    | Run for 30 seconds          |
| `-c 1`    | 1     | 1 concurrent user           |
| `-n 1`    | 1     | Spawn 1 user per second     |
| `-k 1`    | 1     | Key range of 1              |
| `-t 60`   | 60    | Query timeout of 60 seconds |

### Result

```text
Type     Name                    # reqs      # fails |    Avg     Min     Max    Med |   req/s  failures/s
---------|------------------------|-------|-------------|-------|-------|-------|-------|--------|-----------
Valkey   get_value_default             15     0(0.00%) |      1       0       7      1 |    0.50        0.00
Valkey   get_value_dummy               15     0(0.00%) |      1       0       1      1 |    0.50        0.00
Valkey   set_value_dummy               15     0(0.00%) |      1       0       1      1 |    0.50        0.00
---------|------------------------|-------|-------------|-------|-------|-------|-------|--------|-----------
         Aggregated                    45     0(0.00%) |      1       0       7      1 |    1.50        0.00

Total Requests: 31
Cache Hits: 15
Cache Hit Rate: 48.39%
```

In cluster mode, MOVED/ASK redirections between nodes
may cause slightly higher latency compared to standalone.
Notice that the **Max** latency (7ms) is higher than
typical standalone results (1-2ms) due to
these redirections.

### Reading the Results

- **get_value_default**: GET for init keys (cache hits)
- **get_value_dummy**: GET for non-existent keys (misses)
- **set_value_dummy**: SET for non-existent keys
- **Type** column shows `Valkey`, confirming Valkey
  client library is used instead of Redis client
- **Avg / Med**: Latency in ms. Cluster shows 1-7ms locally
- **Cache Hit Rate**: `get_value_default / Total Requests`

## 4. Load Test (distributed)

For distributed load testing across multiple machines
or processes, use the Master-Worker configuration.
This is suitable for high-load scenarios.

### Master

```sh
locust_cache_benchmark loadtest cluster valkey \
  -f 127.0.0.1 -p 7200 \
  -r 0.5 -d 60 -c 10 -n 5 -k 1 -t 60 --ssl false \
  --cluster-mode master \
  --master-bind-host 0.0.0.0 \
  --master-bind-port 5557 --num-workers 3
```

The Master coordinates the test and waits for Worker
connections. `--num-workers 3` specifies that 3 Workers
are expected before the test begins.

### Worker

```sh
locust_cache_benchmark loadtest cluster valkey \
  -f 127.0.0.1 -p 7200 --ssl false \
  --cluster-mode worker \
  --master-bind-host <master_host> \
  --master-bind-port 5557
```

Replace `<master_host>` with the Master's IP address.
Each Worker connects to the Master and generates
the actual load.

### Result (1 Master + 1 Worker, 2 users)

```text
Type     Name                    # reqs      # fails |    Avg     Min     Max    Med |   req/s  failures/s
---------|------------------------|-------|-------------|-------|-------|-------|-------|--------|-----------
Valkey   get_value_default             35     0(0.00%) |      1       0       6      1 |    1.00        0.00
Valkey   get_value_dummy               24     0(0.00%) |      1       0       6      1 |    1.00        0.00
Valkey   set_value_default             35     0(0.00%) |      0       0       2      1 |    1.00        0.00
Valkey   set_value_dummy               24     0(0.00%) |      0       0       2      1 |    1.00        0.00
---------|------------------------|-------|-------------|-------|-------|-------|-------|--------|-----------
         Aggregated                   118     0(0.00%) |      1       0       6      1 |    4.00        0.00

Total Requests: 63
Cache Hits: 0
Cache Hit Rate: 0.00%
```

With 2 concurrent users generating load from a single
Worker, the total request count increases compared to
the local test. The `req/s` reflects the combined
throughput across all users.

> **Note**: The cache hit rate reported by each Worker
> may show 0% in distributed mode because hit tracking
> is local to each Worker process. The actual hit/miss
> behavior is reflected in the `get_value_default`
> (hits) vs `get_value_dummy` (misses) request counts
> shown in the Locust statistics.

## 5. Stop

After testing, stop and remove the containers.

```sh
docker compose -f docker-compose-valkey.yml down
```
