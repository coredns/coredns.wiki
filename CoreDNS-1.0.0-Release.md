# Core

* Switched to semver and made this our 1.0.0 release!
* Stop vendoring "github.com/miekg/dns" and "golang.org/x/net/context". This enables external middleware to compile without tripping over vendored types that mismatch.
* Allow an easy way to specify reverse zones in the Corefile, just use (e.g) `10.0.0.0/24` as the zone name,
  CoreDNS tranlates this to 0.0.10.in-addr.arpa.
 
# Middleware

## New


## Updates

* *log* adds an `>rflags` replacer that shows the flags from the response - this has been enabled by default.
* *kubernetes* deprecates (but allow its use of) `cidr`; use the reverse syntax in the Corefile.