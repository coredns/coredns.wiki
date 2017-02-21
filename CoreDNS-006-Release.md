# Core

Move CoreDNS to <https://github.com/coredns/coredns> together with several other repos. This will be the new home for CoreDNS development.

Fixed:

* Fix hot-reloading. This would fail with `[ERROR] SIGUSR1: listen tcp :53: bind: address already in use`.
* Allow removal of core middleware, see comments in [middleware.cfg](https://github.com/miekg/coredns/blob/master/middleware.cfg).

# Middleware

* *reverse*: middleware: allows CoreDNS to respond dynamicly to an PTR request and the related A/AAAA request.
* *proxy*: a new `protocol`: `grpc`: speak DNS over gRPC. Server side impl. resides [in this out of tree middleware](https://github.com/coredns/coredns-grpc).
* *file*: additional section processing for MX and SRV queries.
* *prometheus*: fix reloading
* *trace*: various improvements
