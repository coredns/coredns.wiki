Core

Plugins

* a new [*ready*](/plugins/ready) was added that signals a plugin is ready to receive queries. First user is the *kubernetes* plugin.
* a [*grpc*](/plugins/grpc) was added to implements forwarding gRPC.
* the [*trace*](/plugins/trace) saw a bunch of improvements and now allows setting extra tags on a trace.
* the [*route53*](/plugins/route53) now supports wildcards