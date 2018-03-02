# Core


# Plugins

* The plugins *shutdown* and *startup* where marked deprecated in 1.0.6. This release removes them. You should use [*on*](/explugins/on) instead.
* A number of plugins can only be used once in a server block, but didn't make this explicit. I.e.[*dnssec*](/plugins/dnssec) would silently overwrite earlier config. The following plugins now return an error when used multiple times **in a single Server Block**:
*cache*,
*dnssec*,
*errors*,
*forward*,
*hosts*,
*nsid*,
*metrics*,
*kubernetes*,
*pprof*,
*reload*,
*root*.
* A new plugin was added: *reload*, which watches for changes in your Corefile and then automatically will reload the process.