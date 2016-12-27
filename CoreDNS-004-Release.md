

# Middleware

* *file|auto*: resolve external CNAME when an upstream (new option) is specified.
* *file|auto*: allow port numbers for transfer from/to to be specified.
* *file|auto*: include zone's NSset in positive responses.
* *auto*: close files and don't leak file descriptors.
* *httpproxy*: new middleware that proxies to <https://dns.google.com> and resolves your requests over an encrypted connection. This middleware will probably be morphed into *proxy* at some point in the feature. Consider it experimental for the time being.
* *metrics*: `reponse_size_bytes` and `request_size_bytes` export the actual length of the packet, not the advertised bufsize.
* *log*: `{size}` is now the length in bytes of the request, `{rsize}` for the reply. Default logging is changed to show both.