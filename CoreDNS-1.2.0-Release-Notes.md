# Core

* watch functionality when CoreDNS is used as a gRPC server.

# plugins

* New plugin *metadata* that can add metadata to a query (via the context).

* The *etcd* plugin now supports etcd version 3 (only!)
* Fix a race/crash in the *cache* plugin when prefetch is enabled.
* *forward* has a `prefer_udp` option.
* *secondary* fix zone expiration, don't expire zone if we can reach the primary, but no zone changes. 