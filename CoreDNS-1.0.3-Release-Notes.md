# Core

Small bugfix release.

Manual pages are now generated from the READMEs, you can find them in the man/ directory. A coredns(1) and corefile(5) where also added.

# Plugins

The `fallthrough` directive was overhauled and now allows a list of zones to be specified. It will then only fallthrough for those zones, see `plugin/plugin.md`.

A new plugin *template* was added. It allows you to use Go (text) templates to craft a response, see <https://coredns.io/plugin/template> for docs.

* *dnssec*, implement Cloudflares nsec blacklies better.
* *kubernetes*, fix 'pod = insecure' lookups for non-IP addresses.