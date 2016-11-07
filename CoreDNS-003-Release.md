In progress release notes for CoreDNS 003

## Core

Refused queries are properly logged and exported if metrics are enabled.
This release has all the features need to replace kube-dns in Kubernetes with only CoreDNS.

## Middleware

* *proxy*: allow  `/etc/resolv.conf` to be used in the configuration.
* *metrics*: add tests and normalize some of the metrics. Removed the AXFR size metrics. 
  Also properly log and attribute REFUSED queries.
* *cache*: Added size and capacity of the cache (for both `denial` and `success` cache types). Don't cache meta data records and zone transfers.
* *dnssec*: metrics were unused, hooked them up: export size and capacity of the signature cache.
* *loadbalance*: balance MX records as well.
* *file*: fix data race in reload process and also reload a zone when it is `mv`ed (newly created) into place.
  Also rewrite the zone lookup algorithm and be more standards compliant, esp. in the area of DNSSEC, wildcards and empty-non-terminals; handle secure delegations.
* *kubernetes*: vender the k8s dependency and updates to be compatible with Kubernetes 1.4/1.5