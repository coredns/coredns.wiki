## Core

The reverse zone syntax was extended to allow non-octet boundaries:
~~~
192.168.1.0/17 {
   ...
}
~~~
Will behave correctly and ... TODO: example here.


## Plugins

* *dnssec* will now insert DS records (and sign them) when it signs a delegation response.

## External Plugins