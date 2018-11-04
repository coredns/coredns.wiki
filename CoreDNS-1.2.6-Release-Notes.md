# Core

Ignore the error when setting SO_REUSEPORT on a socket; this makes CoreDNS work on older kernels.

# Plugin

* [*etcd*](/plugins/etcd) has seen minor bugfixes.
* [*loop*](/plugins/loop) fixes  a bug when dealing with a failing upstream.
* [*log*](/plugins/log) unifies all logging and always use RFC3339 timestamps (with millisecond accuracy).
* [*cache*](/plugins/cache) got some minor optimizations.
* [*errors*](/plugin/errors) (and *log*) gotten a new option (`consolidate`) to suppress loging.
* [*hosts*](/plugins/hosts) will now read the `hosts` file without holding a write lock.
* [*route53*](/plugin/route53) makes the upstream optional.

# Authors
Carl-Magnus Björkell
Chris O'Haver
Dzmitry Razhanski
Francois Tur
Jiacheng Xu
Matthias Lechner
Miek Gieben
Ruslan Drozhdzh
Stuart Nelson