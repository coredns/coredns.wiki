CoreDNS is accepted as an inception project by the [CNCF](https://cncf.io)!
We moved repos: https://github.com/coredns is the main overarching repo.
We have a new logo!

# Core

* `ServeDNS` is extended to take a context. This allows (for instance) tracing to start at an earlier entrypoint.
* gRPC and TLS are made first class citizens. See ...


# Middleware

* *rewrite* now allows you to add or modify EDNS0 local or NSID options. The framework is in place to add additional EDNS0 types in the future.
* *etcd* when no upstreams are defined don't default to using 8.8.8.8/8.8.4.4; just do not resolve external names.
* *erratic* now can also delay queries.
* *metrics* will happily start as many listeners as you want (if you really need that).
* *startup* and *shutdown* allow for command to be run during startup or shutdown. These directly use the code from Caddy, see [Caddy's docs](https://caddyserver.com/docs/startup).
