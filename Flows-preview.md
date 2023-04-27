## API Endpoints

- `/healthz`
- `/debug/pprof`
- `/`

## Healthz endpoint (`/healthz`)

This endpoint is used to determine the health status of the API. It returns a HTTP 200 status code if the API is healthy.

```mermaid
sequenceDiagram
    participant API
    participant Check
    API->>+Check: GET /healthz
    Check-->>-API: HTTP 200
```

## Pprof endpoint (`/debug/pprof`)

This endpoint is used to collect continuous profiles for debugging purposes. It returns a continuous stream of profile data.

```mermaid
sequenceDiagram
    participant API
    participant Pprof Server
    API->>+Pprof Server: GET /debug/pprof
    Pprof Server-->>API: continuous stream
```

## Root endpoint (`/`)

This endpoint is a reverse proxy that performs the following steps:

1. Looks for an authorization header and checks if it's valid.
2. Checks if the user is an admin, and skips enforcement if so.
3. Gets the possible tenant labels for the user via providers (configmap or MySQL).
4. Enforces the appropriate tenant labels for the data source (loki or thanos).
5. Checks if the query escapes the defined tenant labels (e.g. namespace) for Loki, and sends the request to Loki.
6. Sends the request with tenant labels to the prom label proxy for Thanos, which enforces the query and sends it to Thanos.
7. Returns the response from upstream.

```mermaid
sequenceDiagram
    participant API
    participant Reverse Proxy
    participant Tenant Label
    participant Loki Server
    participant Thanos Server
    participant Prometheus Label Proxy
    participant Upstream Server
    API->>+Reverse Proxy: GET /
    Reverse Proxy->>+Tenant Label: Get possible tenant labels
    Tenant Label-->>-Reverse Proxy: Tenant labels
    Reverse Proxy->>+Tenant Label: Enforce appropriate tenant labels
    Tenant Label-->>-Reverse Proxy: Tenant labels
    Reverse Proxy->>+Loki Server: Send query to Loki (if applicable)
    Loki Server-->>-Reverse Proxy: Response from Loki (if applicable)
    Reverse Proxy->>+Thanos Server: Send query to Prometheus Label Proxy (if applicable)
    Prometheus Label Proxy->>+Tenant Label: Enforce tenant labels
    Tenant Label-->>-Prometheus Label Proxy: Tenant labels
    Prometheus Label Proxy->>+Thanos Server: Send query to Thanos
    Thanos Server-->>-Prometheus Label Proxy: Response from Thanos
    Reverse Proxy-->>-API: Response from upstream server
```

Note: 
- The root endpoint requires authentication and tenant labels for proper enforcement of data access policies.
- Loki is a log aggregation system, and Thanos is a distributed metrics system built on top of Prometheus.