# Core

* Switched to semver and made this our 1.0.0 release!
   * This release has **backwards incompatible changes**!
   * *autopath* is now a middleware and has less options.
   * *federation* is now a middleware.
* Stop vendoring `github.com/miekg/dns` and `golang.org/x/net/context`. This enables external middleware to compile without tripping over vendored types that mismatch.
* Allow an easy way to specify reverse zones in the Corefile, just use (e.g) `10.0.0.0/24` as the zone name,
  CoreDNS tranlates this to 0.0.10.in-addr.arpa. This is only done when the netmask is a multiple of 8 and for both IPv4 and IPv6.
* Bug and stability fixes.
 
# Middleware

Make *kubernetes*, *file*, *secondary*, *hosts*, *erratic* and *metrics* now fail on unknown properties in the Corefile.

## New

* *federation*: enables federation via kubernetes.
* *autopath*: enables autopath-ing. Can be used standalone, but its main use is with kubernetes.

## Updates

* *log* adds an `>rflags` replacer that shows the flags from the response - this has been enabled by default.
* *kubernetes* deprecates:
   * `cidr`: use the reverse syntax in the Corefile
   * `federation`: use the new *federation* middleware
   * `autopath`: use the new *autopath* middleware
* *kubernetes*:
   * add TTL option allowing to set minimal TTL for responses.
   * Multiple k8s API endpoints could be specified, separated by `","`s, e.g. `endpoint http://k8s-endpoint1:8080,http://k8s-endpoint2:8080`. CoreDNS will automatically perform a healthcheck and proxy to the healthy k8s API endpoint.
* *etcd* adds `fallthrough`. This brings the *etcd* middleware inline with the other middleware if you want to fallthrough to other ones; you **must** specify the `fallthrough` keyword. For example, if you want to resolve external names in addition to local ones in a docker cluster, Corefile may look like this:
```
    .:53 {
        etcd local.site {
            fallthrough
            path /coredns
            endpoint http://127.0.0.1:2379
            upstream 208.67.222.222:53
        }
        bind 172.17.0.1
        proxy . 208.67.222.222:53
    }
```
* *rewrite*: allow for *dynamic* properties to be used, like client IP address in rewrite rules, i.e.
`rewrite edns0 local set 0xffee {client_ip}`
* *dnstap* now reports messages proxied by *proxy*, and support remote IP endpoints by specifying `tcp://`.
* *dnssec* now warns if keys can't be used to sign the configured zones.
* *health* now allows for per middleware health status; no middleware makes use of this yet, though.
* *fix*: srv requests for kubernetes middleware [#823](https://github.com/coredns/coredns/pull/823) (test coverage [#1010](https://github.com/coredns/coredns/pull/1010))