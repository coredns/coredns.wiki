In progress release notes for CoreDNS 003

## Core

## Middleware

* *proxy*: allow local `/etc/resolv.conf` to be used in the configuration.
* *metrics*: add tests and normalize some of the metrics. Removed the axfr size metrics. 
  Also properly log and attribute REFUSED queries.
* *cache*: removed the cache hits/miss metrics, added size and capacity of the cache.
* *dnssec*: metrics were unused, hooked them up: export size and capacity of the signature cache.
* *loadbalance*: balance MX records as well.
* *file*: fix data race in reload process and also reload a zone when it is `mv`ed (newly created) into place.
  Also rewrite the lookup algorithm and be more standards compliant, esp in the area of DNSSEC, wildcards and empty-non-terminals
* *kubernetes*: vender the k8s dependency and updates to be compatible with Kubernetes 1.4/1.5