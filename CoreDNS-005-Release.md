# Core

...

# Middleware

* *erratic*: a new middleware that can drop queries. Useful for testing.
* *proxy*: fix a bug when a connection hangs and never gets release (#467)
* *proxy*: make it more generic and fold *httpproxy* into it. TODO: explain usage.
  metrics changed, `proto` was dropped and `protocol` added that signifies the protocol used to talk to the upstream.

* *kubernetes*: multiple fixes + ...