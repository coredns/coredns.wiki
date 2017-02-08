# Core

* A way to configure (external) middleware, edit `middleware.cfg` and do a `go gen && go build` and your middleware has been added. This allows for out-of-tree middleware to be easily added.

# Middleware

* *erratic*: a new middleware that can drop queries, limited in the current functionality, but useful for testing.
* *proxy*: fix a bug when a connection hangs and never gets release (#467)
* *proxy*: Fold *httpproxy* into it, which is now a normal proxy with a special `protocol`. Monitoring add a label `proxy_proto` which shows the protocol used (`dns` or `https_google`). See the proxy README.md for details.
* *trace*: a new middleware that implements OpenTracing-based tracing using Zipkin.
* *kubernetes*: Now implements the full [Kubernetes DNS Specification](https://github.com/kubernetes/dns/blob/master/docs/specification.md), including regular and headless services, endpoint hostnames, A, SRV, and PTR records.
* *kubernetes*: Implements the `pod` type for requests in both a Kube-DNS compatible mode (`insecure`) and a mode which validates that the IP in question belongs to a pod in the specified namespace (`verified`)
* *kubernetes*: Simplified the configuration of reverse zones. Instead of listing the zones in the zone list, you can just add a list of CIDRs using the `cidrs` option.
* *rewrite*: allow rewriting more bits of the incoming packet. This required some backward *incompatible* changes, e.g. a new **FIELD** keyword is now required. See the rewrite README.md for details.
* *reverse*: a new middleware that allows CoreDNS to respond dynamicly to an PTR request and the related A/AAAA request.
