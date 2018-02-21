## Core

We've moved to a OWNERS file model, where each plugin now has an OWNERS file listing people involved with this plugin. 

## Plugins

* A plugin called [*forward*](https://coredns.io/plugins/forward) has been included in CoreDNS, this was, up until now, an external plugin. Supports DNS-over-TLS and has different way of health checking an upstream.
* The [*proxy*](https://coredns.io/plugins/proxy) plugin has a new policy, *first* which always chooses the first healthy upstream host. It also contains an important fix where a non-healthchecked target could be mark unhealthy forever.
* We now support zone transfers in the [*kubernetes*](https://coredns.io/plugins/kubernetes) plugin.
* The [*bind*](https://coredns.io/plugins/bind) now supports multiple listening addresses.
* Bugfixes, improvements and documentation fixes in various other plugins.