# Redis Standalone

Load testing guide for a single-instance (non-cluster)
Redis setup.

This is intended for development environments or
small-scale caching use cases where Redis runs as a
single node. For cluster configurations, see
\[[Redis Cluster]\].

## Prerequisites

- Docker / Docker Compose
- locust-cache-benchmark (`pip install locust-cache-benchmark`)

## 1. Start

Launch a standalone Redis instance using Docker Compose.

```sh
docker compose -f docker-compose-redis-standalone.yml up -d
sleep 5
```

- Image: `redis:6`
- Port: `6379`

The server becomes available within a few seconds
after startup.

## 2. Init

Populate the cache with test keys.
By default, 1000 keys are created.

```sh
locust_cache_benchmark init redis-standalone \
  -f 127.0.0.1 -p 6379 --ssl false
```

Example output:

```text
INFO:root:Creating Redis standalone connection with pool size: 10
INFO:root:Connecting to Redis standalone at 127.0.0.1:6379 SSL=false
INFO:root:Redis standalone connection established successfully
INFO:root:Redis client initialized successfully.
INFO:root:Populating cache with 1000 keys...
INFO:root:Success
INFO:cache_benchmark.main:Redis standalone connection closed after init.
```

When you see `Populating cache with 1000 keys... Success`,
the initialization is complete.

## 3. Load Test (local)

Run a load test in a single process.
This is useful for quick validation.

```sh
locust_cache_benchmark loadtest local redis-standalone \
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
Redis    get_value_default             15     0(0.00%) |      1       0       2      1 |    0.50        0.00
Redis    get_value_dummy               15     0(0.00%) |      1       0       1      1 |    0.50        0.00
Redis    set_value_dummy               15     0(0.00%) |      0       0       1      1 |    0.50        0.00
---------|------------------------|-------|-------------|-------|-------|-------|-------|--------|-----------
         Aggregated                    45     0(0.00%) |      1       0       2      1 |    1.50        0.00

Total Requests: 31
Cache Hits: 15
Cache Hit Rate: 48.39%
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
- **Avg / Med**: Latency in ms. Expect 0-2ms locally
- **Cache Hit Rate**: `get_value_default / Total Requests`

## 4. Load Test (distributed)

For distributed load testing across multiple machines
or processes, use the Master-Worker configuration.

### Master

```sh
locust_cache_benchmark loadtest cluster redis-standalone \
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
locust_cache_benchmark loadtest cluster redis-standalone \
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
Redis    get_value_default             35     0(0.00%) |      1       0       4      1 |    1.20        0.00
Redis    get_value_dummy               24     0(0.00%) |      1       0       2      1 |    0.80        0.00
Redis    set_value_dummy               24     0(0.00%) |      0       0       2      1 |    0.80        0.00
---------|------------------------|-------|-------------|-------|-------|-------|-------|--------|-----------
         Aggregated                    83     0(0.00%) |      1       0       4      1 |    2.80        0.00

Total Requests: 63
Cache Hits: 37
Cache Hit Rate: 58.73%
```

With 2 concurrent users generating load from a single
Worker, the total request count increases compared to
the local test. The `req/s` reflects the combined
throughput across all users.

## 5. Stop

After testing, stop and remove the containers.

```sh
docker compose -f docker-compose-redis-standalone.yml down
```
