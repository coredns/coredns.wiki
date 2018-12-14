# Core

In this release we do the EDNS0 handling in the server and make it compliant with https://dnsflagday.net/. This fits
a theme where we move more and more protocol details into the server. This makes life easier for plugin authors.

# Plugins

* [*rewrite*](/plugins/rewrite) fixes a bug where a rule would eat the first character of a name
* [*log*](/plugins/log) now supported the [*metadata*](/plugins/metadata) labels. It also fixes a bug in the formatting of a plugin logging a info/failure/warning
* [*forward*](/plugin/forward) removes the dynamic read timeout and uses a fixed value now.
* [*kubernetes*](/plugin/kubernetes) now checks if a zone transfer is allowed. Also allow a TTL of 0 to avoid caching in the cache plugin.
* [*k8s_external*](/plugin/ks8_external) a new plugin that allows external zones to point to in-cluster services.

# Authors
