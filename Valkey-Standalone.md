# Valkey Standalone

Load testing guide for a single-instance (non-cluster)
Valkey setup.

[Valkey](https://valkey.io/) is an open-source in-memory
data store forked from Redis. While it is wire-compatible
with Redis, this tool uses the dedicated Valkey client
library (`valkey-py`) for connections. For cluster
configurations, see \[[Valkey Cluster]\].

## Prerequisites

- Docker / Docker Compose
- locust-cache-benchmark (`pip install locust-cache-benchmark`)

## 1. Start

Launch a standalone Valkey instance using Docker Compose.

```sh
docker compose -f docker-compose-valkey-standalone.yml up -d
sleep 5
```

- Image: `valkey/valkey:latest`
- Port: `6379`

The server becomes available within a few seconds
after startup.

## 2. Init

Populate the cache with test keys.
By default, 1000 keys are created.

```sh
locust_cache_benchmark init valkey-standalone \
  -f 127.0.0.1 -p 6379 --ssl false
```

Example output:

```text
INFO:root:Creating Valkey standalone connection with pool size: 10
INFO:root:Connecting to Valkey standalone at 127.0.0.1:6379 SSL=false
INFO:root:Valkey standalone connection established successfully
INFO:root:Redis client initialized successfully.
INFO:root:Populating cache with 1000 keys...
INFO:root:Success
INFO:cache_benchmark.main:Valkey standalone connection closed after init.
```

When you see `Populating cache with 1000 keys... Success`,
the initialization is complete.

## 3. Load Test (local)

Run a load test in a single process.
This is useful for quick validation.

```sh
locust_cache_benchmark loadtest local valkey-standalone \
  -f 127.0.0.1 -p 6379 \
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
Valkey   get_value_default             16     0(0.00%) |      1       0       2      1 |    0.50        0.00
Valkey   get_value_dummy               14     0(0.00%) |      1       0       1      1 |    0.50        0.00
Valkey   set_value_dummy               14     0(0.00%) |      0       0       1      1 |    0.50        0.00
---------|------------------------|-------|-------------|-------|-------|-------|-------|--------|-----------
         Aggregated                    44     0(0.00%) |      1       0       2      1 |    1.50        0.00

Total Requests: 31
Cache Hits: 16
Cache Hit Rate: 51.61%
```

With `-r 0.5`, the cache hit rate converges to
approximately 50%. If the test duration is too short
(e.g., 10 seconds), the small sample size may cause
the observed rate to deviate significantly from the
target. A duration of at least 30 seconds is recommended.

### Reading the Results

- **get_value_default**: GET for init keys (cache hits)
- **get_value_dummy**: GET for non-existent keys (misses)
- **set_value_dummy**: SET for non-existent keys
- **Type** column shows `Valkey`, confirming Valkey
  client library is used instead of Redis client
- **Avg / Med**: Latency in ms. Expect 0-2ms locally
- **Cache Hit Rate**: `get_value_default / Total Requests`

## 4. Load Test (distributed)

For distributed load testing across multiple machines
or processes, use the Master-Worker configuration.

### Master

```sh
locust_cache_benchmark loadtest cluster valkey-standalone \
  -f 127.0.0.1 -p 6379 \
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
locust_cache_benchmark loadtest cluster valkey-standalone \
  -f 127.0.0.1 -p 6379 --ssl false \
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
Valkey   get_value_default             30     0(0.00%) |      1       0       5      1 |    0.90        0.00
Valkey   get_value_dummy               29     0(0.00%) |      1       0       3      1 |    1.10        0.00
Valkey   set_value_dummy               29     0(0.00%) |      0       0       2      1 |    1.10        0.00
---------|------------------------|-------|-------------|-------|-------|-------|-------|--------|-----------
         Aggregated                    88     0(0.00%) |      1       0       5      1 |    3.10        0.00

Total Requests: 63
Cache Hits: 32
Cache Hit Rate: 50.79%
```

With 2 concurrent users generating load from a single
Worker, the total request count increases compared to
the local test. The `req/s` reflects the combined
throughput across all users.

## 5. Stop

After testing, stop and remove the containers.

```sh
docker compose -f docker-compose-valkey-standalone.yml down
```
