# Core

This is a big release that spans almost 6 weeks of development, slightly longer than normal. You may also have noticed that CoreDNS *wasn't* made the default in Kubernetes 1.13 due to increased memory used compared to kube-dns. This release contains a fix for that.

The underlying DNS library has seen multiple updates to improve throughput and memory and we have enabled REUSE_PORT on the ports CoreDNS opens on *nix.

# Plugins

* [*federation*](../tree/master/plugin/federation) return a correct answer (SERVFAIL) if availability-zone or region labels are missing from a node.
* [*route53*](../tree/master/plugin/route53)
    * refactor add-on to support batch querying of Route 53 along with all AWS record types (including `CNAME`).
    * add support for zones with overlapping domains (split config)
    * minor improvements (`fallthrough`, `upstream` options, AWS credentials file support)
* [*cache*](../tree/master/plugin/cache) add a minttl option to set the minimal TTL for records being cached. The cache key moved to hash/fnv64.
* [*rewrite*](../tree/master/plugin/rewrite) can now also rewrite TTLs
* [*kubernetes*](../tree/master/plugin/kubernetes) 
    * uses less memory (~30% less).
    * doesn't block on startup when connecting to the API server; returns SERVFAIL in the mean time.
    * support for using a `kubeconfig` file, including various auth providers (Azure not supported due to a compilation issue with that code).
* [*reload*](../tree/master/plugin/reload) allows the reload interval to be configured.
* [*forward*](../tree/master/plugin/forward) fix a crash when health checking is enabled in some circumstances.

The following people have helped make this release:
Aaron Riekenberg,
Billie Cleek,
Brad Beam,
Can Yucel,
Chris O'Haver,
Dmitry Ilyevskiy,
Eugen Kleiner,
Francois Tur,
John Belamaric,
Manuel Alejandro de Brito Fontes,
Manuel Stocker,
marqc,
Miek Gieben,
Nic Cope,
Paul G,
Ruslan Drozhdzh,
Tom Thorogood,
Yong Tang,
Zach Eddy.