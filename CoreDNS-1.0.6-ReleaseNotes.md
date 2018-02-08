## Plugins

* A [*reload*](https://coredns.io/plugins/reload) plugin was added. This makes CoreDNS check for `Corefile` changes and reload automatically.
* The [*proxy*](https://coredns.io/plugins/proxy) plugin has a new policy, *first* which always chooses the first healthy upstream host. It also contains an important fix where a non-healthchecked target could be mark unhealthy forever.
* We now support zone transfers in the [*kubernetes*]((https://coredns.io/plugins/kubernetes) plugin.