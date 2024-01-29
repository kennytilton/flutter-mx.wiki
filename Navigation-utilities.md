A glossary of frequently used navigation helpers from `tilton.mx.api`, and pointers on how to roll your own.

These are as they have evolved over the years, and they work for one developer. Feel free to come up with your own personal toolkit.

Helper|params| Description
--- | :----------------------------- | :---
fmu | `[name & [me]]` | Search "up", a misnomer for `:out`, excluding the starting point, which defaults lexically to 'me'.
fmu-inc | `[name & [me]]` | Search "up", a misnomer for `:out`, inclusive of the starting point, which defaults lexically to 'me'.
fm* | `[name & [me]]` | Search for `name` including me, inside me, and around me, in that order. Must find NAME.
fm*v | `[name & [prop me]]` | Search for NAME everywhere and return PROP, defaulting to `:value`. Must find.
fasc | `[name & [me]]` | Search strictly up `:mx` edges, exclusive of the starting point, which defaults lexically to 'me'.
fasc-inc | `[name & [me]]` | Search strictly up `:mx` edges, inclusive of the starting point, which defaults lexically to 'me'.
mav | `[PROP]` | Search strictly up from `me` inclusive, to the first node containing property PROP, and return the value.
muv | `[name & [prop me]]` | First `fmu` NAME then `mget` PROP, defaulting to `:value`."
muv-inc | `[name & [prop me]]` | First effectively `fmu-inc` NAME then `mget` PROP, defaulting to `:value`."
m*v | `[name & [prop me]]` | fm* NAME and return PROP, defaulting to :value, starting from ME, default 'me
