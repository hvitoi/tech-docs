# LoqQL

- <https://grafana.com/docs/loki/latest/query/query_examples/>

```conf
< Indexed Labels filtering > | < Structured metadata filtering > | < Log operations/filtering/aggregations >
```

`Index Labels` and `Structured metadata` are not part of the log itself (the json string)

## Indexed labels

- Every log is labelled, a `key="value"`
- The logs backend (e.g., Loki) use these labels to partition the logs
- Each series of blocks sharing the same labelset creates a `log stream`
- Label sets are identified by `{ ... }`, anything happening in between braces is label-related

```conf
{service_name="italy-payments"}
```

## Structured metadata

- The available structured metadata is defined at ingestion time in the `Grafana Alloy pipeline`, extracted from the log message itself or part of Kubernetes metadata.

```conf
{service_name="api"} | pod="api-7777ffcbc7-4fx7h"
{service_name="italy-payments"} | detected_level!="info" # 4XX and 5XX errors
{service_name="italy-payments"} | status=~"[45][0-9][0-9]" # 4XX and 5XX errors
{service_name=~"api|card-auth"}
```

## Log operations

```conf
{service_name="italy-payments"}
  |= "HTTP request processed" # filter this substring in any part of the Log (treats the log as a json string)
  |= "/v1/get_invoices/" # another substring filterting
  | json # json function: convert the log json string in a structured map
  | http_response_status_code >= 400 # comes from the .http.response.status_code field (get 4XX and 5XX errors)
  | url_path = "/v1/my/endpoint" # .url.path
  | line_format "{{.http_response_status_code}} {{.url_path}} trace={{.trace_id}} {{.error_message}}"
```
