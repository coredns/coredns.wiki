
# Core

* Rename `middleware.Middleware` to `plugin.Plugin`. This is backwards incompatible for external middleware, but you can update your middleware by just replacing `Middleware` with `Plugin`:
   ~~~
   sed 's/Middleware/Plugin/'g -i *.go
   sed 's/middleware/plugin/'g -i *.go    
   ~~~

# Middleware

* *etcd* drops debug queries in lieu of providing AXFR for debugging.
* *hosts* gets inline host definitions (not merged yet)
* *auto*, *file* now automatically reload after changes on disk now polls every minute (not merged yet)