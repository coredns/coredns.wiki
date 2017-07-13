The 009 is mostly a bugfix release.

# Core

No changes.

# Middleware

* *secondary*: fix functionality and improve matching of notify queries.
* *cache*: fix data race.
* *proxy*: asynchronize healthchecks.
* *reverse*: new option `wildcard` that also catches all subdomains of a template.
* *kubernetes*: new option `autopath` that optimizes that searchpath and ndots combinatorial explosion.