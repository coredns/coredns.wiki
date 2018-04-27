# Core

The `-log` flag actually doesn't do anything, so this is a deprecation notice that this flag will be removed in the next release.

# Plugins

* Deprecation notice for the *reverse* plugin.
* Deprecation notice for the `https_google` protocol in *proxy*.
* All in-tree plugin serve metrics with a `server` label.
* [*etcd*](/plugins/etcd) supports A and AAAA record under the zones' apex.
* [*rewrite*](/plugins/rewrite) now handles `continue` in response rewrites.