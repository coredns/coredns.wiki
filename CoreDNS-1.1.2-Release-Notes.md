# Core

# Plugins

* *forward*: received a large pile of fixes and improvements, 
* *log*: allow `OR`ing of log classes.
* *metrics*: add server label to make each metrics unique to the server handling it.
  This impact all plugins, currently *proxy* and *forward* have been updated to include a server label.
* *debug*: when enabled plugin show their `log.Debug` output (none of the included plugins use this yet).
* *kubernetes*: small fix for apex queries.