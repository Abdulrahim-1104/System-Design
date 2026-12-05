## Monitoring

Monitoring means continously collecting the information about the system to check and solve the problem statement.

Examples:

```
Client complained about the order placement is taking more than 10 second instead of 1 second

So we have questions:
- Which service is taking more time?
- What is the root cause?
- How to fix it?
- is Postgres taking long time
- is our business logic taking long time
```

- Using monitoring we have the ability to answer these questions.
- We can monitor things like metrics, logs, traces

## Observability

Observability means ability to understand the things with the help of monitoring things

## Metrics

Metrics means numerical measurements that collected for understandings

Examples:

```text
- CPU usage 10 %
- Memory usage 512 MB
- Request count 1000
- Error count 10
- Response time 100 ms
```

## Logs

Logs are records of events that happened in the system.

Examples:

```text
- User logged in
- User logged out
- User created
- User updated
- User deleted
```

## Traces

Traces are records of requests that travel through multiple services.

Examples:

```text
- User services called payment service
- Payment service called fraud detection service
- Fraud detection service called database
```

## Structured Logging

- Structured logging means logging in a structured format like JSON.
- Instead of loggin in a text format that is ok for human understanable but we need a strucuted log to easily trace the texts and understand the things with the help of JSON format.

```json
{
  "timestamp": "2025-10-15T12:00:00Z",
  "level": "INFO",
  "message": "User logged in",
  "user_id": "123",
  "ip": "192.168.1.1"
}
```

## Counters

Counters is a metric that used to track the things how much time happened usually a request.

Examples:

```text
- Request count 1000
- Error count 10
- User created 100
- User updated 50
- User deleted 25
```

## Gauges

Gauges is a metric that used to track changes with the help of increasing and decreasing unlike the counters.

Examples:

```text
10:00 → 100 pending orders
10:01 → 120 pending orders
10:02 → 80 pending orders
10:03 → 150 pending orders
```

## Histograms

Histograms are used to track the distribution of values over time.

Examples:

```text
- For over 100s of the requests took more than 100ms just grouping things. metric is only show the single value not the distribution
```

## Percentiles

Percentiles mean positioning a group of values from smallest to largest.

Examples:

```text
- 50th percentile means 50% of the values are below this value
- 90th percentile means 90% of the values are below this value
- 95th percentile means 95% of the values are below this value
- 99th percentile means 99% of the values are below this value
```

## Distributed Tracing

Distributed tracing means tracking a request from the multiples of systems

Examples:

```text
- User services called payment service
- Payment service called fraud detection service
- Fraud detection service called database
```

## OpenTelemetry

- OpenTelemetry is a library of collection of tools that used to see the observability of the system like metrics, logs, and traces.
- Its used to collect the information about the system likes metrics,traces and logs
- Using that collection of information we can perform analysis and monitoring using the tools like Prometheus, Grafana, Jaeger, loki etc.These are also called storage tools.
  - **Prometheus** is used to collect metrics
  - **Grafana** is used to visualize metrics
  - **Jaeger** is used to collect traces
  - **Loki** is used to collect logs

## OpenTelemetry Collector

The OpenTelemetry collector is a component that collects data from various sources and sends it to various destinations.

- Opentelemetry is used to collect the data
- OpenTelemetry collector is used to send the data to various destinations because we have multiple services that act as single system to manage things we need a collector to get all the data from many services to organize it.

## Root Cause Analysis (RCA)

The RCA is used to find the main culprit of the problem. Once we find the culprit we can take action to fix the problem.

## Post Mortem

Post mortem is a process of analyzing the problem after the system got failure and get back to normal.
