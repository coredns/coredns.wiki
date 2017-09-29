# Core

* Rename `middleware.Middleware` to `plugin.Plugin`. This is backwards incompatible for external middleware, but you can update your middleware by just replacing `[Mm]iddleware` with `[Pp]lugin`:
   ~~~
   sed 's/Middleware/Plugin/'g -i *.go
   sed 's/middleware/plugin/'g -i *.go    
   ~~~

# Middleware

* *etcd* drops debug queries in lieu of providing AXFR for debugging.
* *hosts* gets inline host definitions that add or overwrite those from /etc/hosts.
* *auto*, *file* now automatically reload after changes on disk now polls every minute.
* *rewrite* can chain rules and perform multiple changes on a message.
* *kubernetes* uses now `protobuf` protocol to communicate with kubernetes api