
Stuff, release.


## Core

Add ability to *really* compile out the default plugins.

## Plugins

* A new plugin *route53* was added that enables serving zone data from AWS route53, see the [documentation](https://coredns.io/plugins/route53).
* *cache* doesn't apply a 5s minimum TTL anymore. It fixes prefetching *and* correctly sets the metrics for cache hits and misses.
* *dnssec* fixes handing out *expired* signatures after 8 days and properly filters out the qtype in the NSEC bitmap for NXDOMAIN responses.
* *log* adds message ID `{>id}` to the default logging.
* *health* has gotten a lameduck option that will nack health, but will keep the server running for a configurable duration
* *rewrite* can now rewrite answers for `name regex` matches. This prevents DNS clients from ignoring the answers due to a mismatch with the original question.