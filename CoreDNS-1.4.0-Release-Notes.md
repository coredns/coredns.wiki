Our first release after graduating to huhuh level in CNCF!


Deprecation notice:

* [*auto*](/plugins/auto) will deprecate **TIMEOUT** and `no_reload` and defaults the use of `reload`. This makes [*file*](/plugins/file) and [*auto*](/plugins/auto) to use the same syntax for reload intervals.
* [*health*](/plugins/health) will revert back to report process level health without plugin status. A new *ready* plugin will make sure plugins have at least completed their startup sequence.
* The [*proxy*](/plugins/proxy) will be moved to an external repository and as such be deprecated from the default set of plugin; use the [*forward*](/plugins/forward) as a replacement.

The previous announced deprecations have been enacted. 

The (unused) gRPC watch functionally was removed.

## Plugins

Random updates in documentation and fixes in tests and various plugins.

* [*kubernetes*](/plugins/kubernetes) fixes the logging now that kubernetes' client lib switched to klog from glog.
* [*hosts*](/plugins/hosts) fixes IPv4 addresses in IPV6 syntax.
* [*etcd*](/plugins/etcd) adds credential support and a fix for the reply when the `host` field is empty.
* [*log*](/plugins/log) has been made more efficient.
* [*forward*](/plugins/forward) drops out of order messages, this is solve occasionally FORMERRs people saw. 