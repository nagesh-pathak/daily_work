# cdc.grpc-out — Configuration notes


### 2026-07-16 14:00

Common environment variables expected by cdc.grpc-out:

| Variable | Purpose |
|----------|---------|
| `LOG_LEVEL` | debug/info/warn/error |
| `KAFKA_BROKERS` | comma-separated broker list |
| `KAFKA_TOPIC` | input/output topic for this service |
| `KAFKA_GROUP_ID` | consumer group (egress / processor only) |
| `METRICS_PORT` | Prometheus scrape port |
| `HEALTH_PORT` | health/readiness port |
| `TENANT_FILTER` | optional tenant allow-list |

> Verify against the service's actual `config.yaml` / Helm values before relying on this list.

### 2026-12-10 18:35

Common environment variables expected by cdc.grpc-out:

| Variable | Purpose |
|----------|---------|
| `LOG_LEVEL` | debug/info/warn/error |
| `KAFKA_BROKERS` | comma-separated broker list |
| `KAFKA_TOPIC` | input/output topic for this service |
| `KAFKA_GROUP_ID` | consumer group (egress / processor only) |
| `METRICS_PORT` | Prometheus scrape port |
| `HEALTH_PORT` | health/readiness port |
| `TENANT_FILTER` | optional tenant allow-list |

> Verify against the service's actual `config.yaml` / Helm values before relying on this list.
