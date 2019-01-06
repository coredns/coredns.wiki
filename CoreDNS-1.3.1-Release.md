# Core

We're announcing some backwards incompatible changes with this release:

## upstream

The `upstream` directive used in various plugin will start ti *default* to the coredns process itself. This allow those resolution to take advantage of other plugins (i.e. caching).
The *etcd*'s plugin StubDomain subsystem relied heavily on this functionality and as such will be removed from that plugin.

## multiple endpoints in kubernetes

Multiple endpoints will not be supported going forward.

# Plugins

Mostly documentation fixes in various plugins. And a small fix where we stop setting the RA (recursion available) flag on responses in plugins that don't provide recursion.

# Authors
