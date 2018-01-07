# Core

Small bugfix release.

Manual pages are now generated from the READMEs, you can find them in the man/ directory. A coredns(1) and corefile(5) where also added.

# Plugins

The `fallthrough` directive was overhauled and now allows a list of zones to be specified. It will then only fallthrough for those zones, see `plugin/plugin.md`.

A new plugin *template*, bla bla template (have to see if it makes the release)

* *dnssec*, implement Cloudflares nsec blacklies better.
* *kubernetes*, fix 'pod = insecure' lookups for non-IP addresses.