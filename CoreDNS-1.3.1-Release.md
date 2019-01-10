# Core

We're announcing some backwards incompatible changes with this release:

## upstream

The `upstream` directive used in various plugin will start ti *default* to the coredns process itself. This allow those resolution to take advantage of other plugins (i.e. caching).
The *etcd*'s plugin StubDomain subsystem relied heavily on this functionality and as such will be removed from that plugin.

## multiple endpoints in kubernetes

Multiple endpoints will not be supported going forward.

# Plugins

Mostly documentation fixes in various plugins. And a small fix where we stop setting the RA (recursion available) flag on responses in plugins that don't provide recursion.

* [*log*](/plugins/log) now allows multiple names to be specified.
* [*import*](/plugin/import) was added to give it a README.md to make it's documentation more discover able.
* [*kubernetes*](/plugin/kubernetes) `TTL` is also applied to negative responses (NXDOMAIN, etc).

# Authors
