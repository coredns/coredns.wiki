Planning for release 008 some time in the first half of June.

# Core

* 


# Middleware

* *chaos* now returns the correct `version.bind` `TXT` record.
* *kubernetes*
   * Now returns a proper NS record for the cluster domain
   * Supports `ExternalName` services, which was an oversight in the 1.0.0 version of the [Kubernetes dns spec](https://github.com/kubernetes/dns/blob/master/docs/specification.md)
   * Has had some other bug fixes
* *file* now supports DNAME [RFC 6672](https://tools.ietf.org/html/rfc6672)
* *secondary* now behaves properly if queried before the zone has been transferred
