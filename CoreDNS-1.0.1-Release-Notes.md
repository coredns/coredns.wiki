# Core

No changes

# Plugins

## New
* *nsid* plugin was added, this plugin implements RFC 5001, allowing you to uniquely identify a CoreDNS instance.

Also a bunch of new external plugins were added to coredns.io/explugins.

## Updates

* *file* fixes a crash when an request with a DO bit (pretty much the default) hits an unsigned zone. The default configuration should recover the go-routine, but this is nonetheless serious. *file* received some other fixes when returning (secure) delegations.
* *dnstap* plugin is now 50% faster.
* *metrics* fixed the start time bucket for duration.