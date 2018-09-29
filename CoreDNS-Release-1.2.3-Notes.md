# Core

The underlying DNS library has seen multiple updates to improve through put and memory.

# Plugins

* [*federation*](/plugins/federation) return a correct answer (SERVFAIL) ff availability-zone or region labels are missing from a node.
* [*route53*](/plugins/route53) add ...
* [*cache*](/plugin/cache) add a minttl option to set the minimal TTL for records being cached. The cache key moved to hash/fnv64.
* [*rewrite*](/plugin/rewrite) can now also rewrite TTLs
* [*kubernetes*](/plugin/kubernetes) 
   * uses less memory (hopefully!)
   * doesn't block on startup when connecting to the API server; returns SERVFAIL in the intermediate.
* [*reload*](/plugin/reload) allows the reload interval to be configured.