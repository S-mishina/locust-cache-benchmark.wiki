# locust-cache-benchmark Wiki

A load testing tool for Redis and Valkey cache services
using [Locust](https://locust.io/).

This tool is designed for measuring GET/SET performance
and cache hit rates in scenarios where web applications
or batch jobs temporarily cache data.
It focuses on String-type cache operations,
which cover the majority of real-world caching patterns.

## Supported Cache Types

| Cache Type        | Docker Compose File                    | Description              | Guide                   |
| ----------------- | -------------------------------------- | ------------------------ | ----------------------- |
| Redis Cluster     | `docker-compose-redis.yml`             | Redis cluster (6 nodes)  | \[[Redis Cluster]\]     |
| Redis Standalone  | `docker-compose-redis-standalone.yml`  | Single Redis instance    | \[[Redis Standalone]\]  |
| Valkey Cluster    | `docker-compose-valkey.yml`            | Valkey cluster (3 nodes) | \[[Valkey Cluster]\]    |
| Valkey Standalone | `docker-compose-valkey-standalone.yml` | Single Valkey instance   | \[[Valkey Standalone]\] |

## Quick Start

Each cache type follows the same workflow:

1. **Start** — Launch the cache server with Docker Compose
1. **Init** — Populate the cache with test keys (1000 keys)
1. **Load Test** — Run a Locust-based load test
1. **Stop** — Stop and remove the containers

See each cache type's guide for step-by-step instructions
with actual execution results.

## Test Modes

### Local Mode

Run a load test in a single process.
Suitable for quick validation and development.

```sh
locust_cache_benchmark loadtest local <cache-type> \
  -f <host> -p <port> \
  -r 0.5 -d 30 -c 1 -n 1 -k 1 -t 60 --ssl false
```

### Distributed Mode (Master-Worker)

Run a distributed load test across multiple machines
or processes. Suitable for high-load scenarios that
require more throughput than a single process can
generate.

**Master** — Coordinates the test and aggregates results:

```sh
locust_cache_benchmark loadtest cluster <cache-type> \
  -f <host> -p <port> \
  -r 0.5 -d 30 -c 10 -n 5 -k 1 -t 60 --ssl false \
  --cluster-mode master \
  --master-bind-host 0.0.0.0 \
  --master-bind-port 5557 --num-workers 3
```

**Worker** — Connects to the Master and generates load:

```sh
locust_cache_benchmark loadtest cluster <cache-type> \
  -f <host> -p <port> --ssl false \
  --cluster-mode worker \
  --master-bind-host <master_host> \
  --master-bind-port 5557
```

`<cache-type>` is one of:
`redis`, `redis-standalone`, `valkey`, `valkey-standalone`

## Available Commands

| Command                   | Description                        |
| ------------------------- | ---------------------------------- |
| `init redis`              | Populate keys in Redis Cluster     |
| `init redis-standalone`   | Populate keys in Redis Standalone  |
| `init valkey`             | Populate keys in Valkey Cluster    |
| `init valkey-standalone`  | Populate keys in Valkey Standalone |
| `loadtest local <type>`   | Run a single-process load test     |
| `loadtest cluster <type>` | Run a distributed load test        |

## Load Test Parameters

| Parameter      | Description                  | Example     |
| -------------- | ---------------------------- | ----------- |
| `-f`           | Cache server host            | `127.0.0.1` |
| `-p`           | Port number                  | `6379`      |
| `-r`           | Cache hit ratio (0.0-1.0)    | `0.5`       |
| `-d`           | Test duration in seconds     | `30`        |
| `-c`           | Number of concurrent users   | `10`        |
| `-n`           | User spawn rate (per second) | `5`         |
| `-k`           | Key range (1-)               | `1`         |
| `-t`           | Query timeout in seconds     | `60`        |
| `--ssl` / `-x` | Enable/disable SSL           | `false`     |

Setting `-r 0.5` means approximately 50% of requests
will be cache hits. A test duration (`-d`) of at least
30 seconds is recommended for stable measurements.

### Distributed Mode Parameters

| Parameter            | Description                | Example   |
| -------------------- | -------------------------- | --------- |
| `--cluster-mode`     | Role: `master` or `worker` | `master`  |
| `--master-bind-host` | Bind/connect address       | `0.0.0.0` |
| `--master-bind-port` | Communication port         | `5557`    |
| `--num-workers`      | Expected Workers (Master)  | `3`       |

## Understanding Results

The load test outputs Locust statistics
with the following request types:

| Request Type        | Description                        |
| ------------------- | ---------------------------------- |
| `get_value_default` | GET for init keys (cache hits)     |
| `get_value_dummy`   | GET for non-existent keys (misses) |
| `set_value_dummy`   | SET for non-existent keys          |

The **Cache Hit Rate** is calculated as
`get_value_default / Total Requests`.
With `-r 0.5`, this should converge to approximately
50% over a sufficient test duration.
