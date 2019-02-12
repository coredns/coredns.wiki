Deprecation notice:

* [/plugins/auto](*auto*) deprecates **TIMEOUT** and `no_reload` and defaults the use of `reload`. This brings [/plugins/file](*file*) and [plugins/auto](*file*) to use the same syntax for reload intervals.

The previous announced deprecations have been enacted. 

## Plugins

Random updates in documentation and fixes in tests and various plugins.

* [/plugins/kubernetes](*kubernetes*) fixes the logging now that kubernetes' client lib switched to klog from glog.
* [/plugins/hosts](*hosts*) fixes IPv4 addresses in IPV6 syntax.
* [/plugins/etcd](*etcd*) adds credential support and a fix for the reply when the `host` field is empty
* [/plugins/log](*log*) has been made more efficient.