## Core

## Plugins

* *kubernetes* adds an `endpoint_pod_names` option to use the name of a pod as the hostname rather the hosts's hostname for lookups (when pods mode is set to `insecure` or `verified`).
* *log* removes the `stdout` config item. All logs are written to standard output, so it is weird to keep `stdout` in the config. This change is **backwards incompatible**.
* *metrics* fix duration metrics and rename (TODO better): **backwards incompatible**

