# Core

...

# Middleware

* *erratic*: a new middleware that can drop queries. Useful for testing.
* *proxy*: fix a bug when a connection hangs and never gets release (#467)
* *proxy*: make it more generic and fold *httpproxy* into it. TODO: explain usage.
* *trace*: implements OpenTracing-based tracing using Zipkin
* *kubernetes*: Now implements the full [Kubernetes DNS Specification](https://github.com/kubernetes/dns/blob/master/docs/specification.md)