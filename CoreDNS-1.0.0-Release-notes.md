# Core

* We've renamed `middleware.Middleware` to `plugin.Plugin`. This is backwards incompatible for external ~~middleware~~ plugins, but you can update your plugin by just replacing `[Mm]iddleware` with `[Pp]lugin`:
   ~~~
   sed 's/Middleware/Plugin/'g -i *.go
   sed 's/middleware/plugin/'g -i *.go    
   ~~~
From now on we'll use the term *plugin*.
* We've sent a proposal to make CoreDNS the default in Kubernetes: https://github.com/kubernetes/community/pull/1100

# Plugins

* *etcd* drops debug queries.
* *hosts* gets inline host definitions that add or overwrite those from /etc/hosts.
* *auto*, *file* automatically reloads after changes on disk now polls every minute (inotify wasn't working).
* *rewrite* can chain rules and perform multiple changes on a message.
* *kubernetes* uses `protobuf` protocol to communicate with kubernetes api.
* *dnstap* saw several fixes, including sending tap messages out-of-band.
* *cache* apply configured TTL to first answer returned.
   * Don't cache TTL=0 messages.
* *proxy* smaller timeouts and the health check GET was given a timeout.
  * Better metrics: add a request counter metrics and change the 'from' label to 'to' so we count/duration per upstream.
* *dnssec* sign NODATA responses.