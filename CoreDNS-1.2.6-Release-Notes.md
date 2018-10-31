# Core

Ignore the error when setting SO_REUSEPORT on a socket; making coredns work on older kernels.

# Plugin

* *etc*; minor bugfixes
* *loop*; fix when dealing with a failing upstream
* *log*; unify all the logging and making timestamp outputted RFC3339 with millisecond accuracy.