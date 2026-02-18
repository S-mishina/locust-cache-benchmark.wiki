# Redis Cluster

Load testing guide for a Redis Cluster configuration.

This is intended for production-like environments where
Redis runs in cluster mode with automatic key sharding
across multiple nodes. The connection method differs from
standalone since the client must handle cluster topology
and slot redirection. For single-instance setups, see
\[[Redis Standalone]\].

## Prerequisites

- Docker / Docker Compose
- locust-cache-benchmark (`pip install locust-cache-benchmark`)

## 1. Start

Launch a Redis Cluster using Docker Compose.

```sh
docker compose -f docker-compose-redis.yml up -d
sleep 60
```

- Image: `grokzen/redis-cluster:6.2.14`
- Ports: `7100-7105` (6 nodes: 3 masters + 3 replicas)

Cluster initialization requires time for the handshake
and slot assignment to complete. Wait **approximately
60 seconds** after startup before attempting to connect.

## 2. Init

Populate the cache with test keys. By default, 1000 keys
are created and distributed across nodes based on their
hash slots.

```sh
locust_cache_benchmark init redis \
  -f 127.0.0.1 -p 7100 --ssl false
```

You can specify any node's port (7100-7105).
The cluster client automatically discovers all nodes
in the cluster.

Example output:

```text
INFO:root:Creating Redis connection with pool size: 10
INFO:root:Connecting to Redis cluster at 127.0.0.1:7100 SSL=false
INFO:root:Redis connection established successfully
INFO:root:Redis client initialized successfully.
INFO:root:Populating cache with 1000 keys...
INFO:root:Success
INFO:cache_benchmark.main:Redis connection closed after init.
```

When you see `Populating cache with 1000 keys... Success`,
the initialization is complete.

## 3. Load Test (local)

Run a load test in a single process.

```sh
locust_cache_benchmark loadtest local redis \
  -f 127.0.0.1 -p 7100 \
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
Redis    get_value_default             20     0(0.00%) |      1       0       3      1 |    0.70        0.00
Redis    get_value_dummy               10     0(0.00%) |      1       1       1      1 |    0.30        0.00
Redis    set_value_dummy               10     0(0.00%) |      1       0       2      1 |    0.30        0.00
---------|------------------------|-------|-------------|-------|-------|-------|-------|--------|-----------
         Aggregated                    40     0(0.00%) |      1       0       3      1 |    1.30        0.00

Total Requests: 31
Cache Hits: 20
Cache Hit Rate: 64.52%
```

In cluster mode, MOVED/ASK redirections between nodes
may cause slightly higher latency compared to standalone.
Notice that the **Max** latency (3ms) is higher than
typical standalone results (1-2ms) due to
these redirections.

### Reading the Results

- **get_value_default**: GET for init keys (cache hits)
- **get_value_dummy**: GET for non-existent keys (misses)
- **set_value_dummy**: SET for non-existent keys
- **Avg / Med**: Latency in ms. Cluster shows 1-3ms locally
- **Cache Hit Rate**: `get_value_default / Total Requests`

## 4. Load Test (distributed)

For distributed load testing across multiple machines
or processes, use the Master-Worker configuration.
This is suitable for high-load scenarios.

### Master

```sh
locust_cache_benchmark loadtest cluster redis \
  -f 127.0.0.1 -p 7100 \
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
locust_cache_benchmark loadtest cluster redis \
  -f 127.0.0.1 -p 7100 --ssl false \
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
Redis    get_value_default             28     0(0.00%) |      2       0      18      1 |    0.80        0.00
Redis    get_value_dummy               31     0(0.00%) |      3       0      51      1 |    1.20        0.00
Redis    set_value_dummy               31     0(0.00%) |      3       0      61      1 |    1.20        0.00
---------|------------------------|-------|-------------|-------|-------|-------|-------|--------|-----------
         Aggregated                    90     0(0.00%) |      2       0      61      1 |    3.20        0.00

Total Requests: 63
Cache Hits: 29
Cache Hit Rate: 46.03%
```

With 2 concurrent users generating load from a single
Worker, the total request count increases compared to
the local test. Note the higher **Max** latency
(up to 61ms) which can occur during initial cluster
topology discovery or slot migrations under
concurrent load.

## 5. Stop

After testing, stop and remove the containers.

```sh
docker compose -f docker-compose-redis.yml down
```
