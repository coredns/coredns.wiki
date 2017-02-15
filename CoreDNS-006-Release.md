# Core

* Fix hot-reloading. This would fail with `ERROR] SIGUSR1: listen tcp :53: bind: address already in use`.

# Middleware

* *reverse*: middleware: allows CoreDNS to respond dynamicly to an PTR request and the related A/AAAA request.
* *proxy*: a new `protocol`: `grpc`: speak DNS over gRPC. Server side impl. resides [in this out of tree middleware](https://github.com/infobloxopen/coredns-grpc).
