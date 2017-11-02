## Core

* The reverse zone syntax was extended to allow non-octet boundaries:
   ~~~
   192.168.1.0/17 {
      ... 
   }
   ~~~
   Will behave correctly.
* Lots of documentation clean ups.
* More platforms have binaries for each release.
* Docker manifest changes (TODO: extend)

## Plugins

* *dnssec* will now insert DS records (and sign them) when it signs a delegation response.
* *host* now checks for /etc/hosts updates in a separate go-routine.