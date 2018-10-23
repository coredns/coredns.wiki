# Core

Correctly make the reply fit in the client's buffer, esp when EDNS0 is not used by the client.

Documentation updates for various plugins.

## Plugins

* [*cache*](/plugins/cache) - reset min TTL default back to 5 second (instead of 0)
* [*dnssec*](/plugins/dnssec) - allow ZSK/KSK split as well as CSK
* [*rewrite*](/plugins/rewrite) - answer rewrite is now automatic for _exact_ name rewrites

## Brought to you by

Andrey Meshkov

Chris O'Haver

Francois Tur

Kevin Nisbet

Manuel Stocker

Miek Gieben

Ruslan Drozhdzh

Sandeep Rajan

Yong Tang