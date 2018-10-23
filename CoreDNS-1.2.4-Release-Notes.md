# Core

This is a micro release, in order to fix a critical bug in the kubernetes plugin introduced in the 1.2.3 memory optimizations.

# Plugins

* [*cache*](/plugins/cache) use zero of the minimal negative TTL (if not found in the packet)
* [*kubernetes*](/plugins/kubernetes) fix grave bug that made the plugin unusable in kubernetes.