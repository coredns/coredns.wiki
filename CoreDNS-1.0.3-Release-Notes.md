# Core

Small bugfix release and a new plugin: [*template*](https://coredns.io/plugins/template) was addded.

Manual pages are now generated from the READMEs, you can find them in the man/ directory. A coredns(1) and corefile(5) where also added.

# Plugins

The `fallthrough` directive was overhauled and now allows a list of zones to be specified. It will then only fallthrough for those zones, see `plugin/plugin.md`.

A new plugin *template* was added. It allows you to use Go (text) templates to craft a response, see <https://coredns.io/plugin/template> for docs.

* *dnssec* implements Cloudflares's NSEC blacklies better.
* *kubernetes*, adds a fix for `pod insecure` look ups for non-IP addresses.
* *health* adds a metrics for the duration it takes to GET /health. Useful for getting a sense of overloadedness of the process.