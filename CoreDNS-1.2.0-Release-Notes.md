Bumping to 1.2.0 because of deprecating:

Docker build uses multistage container builds; and now is just "FROM scratch". All architecture
have access to TLS cerficates.

etcd will moved to etcd3 only in the next release

*  *reverse plugin*
* *google_https* in *proxy*
* file plugin search for locally hosted cnames, fixes #1864
* log: always log in seconds not micro, or mille seconds
* plugin/forward: erase expired connections by timer