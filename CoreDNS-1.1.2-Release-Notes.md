# Core

# Plugins

* *forward*: received a large pile of fixes and improvements.
* *reload*: the *metrics* and *health* plugin saw fixes for this reload issue, still not 100% perfect, but a whole lot better than it was.
* *log*: allow `OR`ing of log classes.
* *metrics*: add server label to make each metrics unique to the server handling it.
  This impacts all plugins, currently *proxy* and *forward* have been updated to include a server label.
* *debug*: when enabled plugin show their `log.Debug` output (none of the included plugins use this yet).
* *kubernetes*: small fix for apex queries.