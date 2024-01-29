A glossary of frequently used navigation helpers, and pointers on how to roll your own.

These are as they have evolved over the years, and they work for one developer. Feel free to come up with your own personal toolkit.

Helper|params| Description
--- | :----------------------------- | :---
fmu | `[name & [me]]` | Search "up", a misnomer for `:out`, excluding the starting point, which defaults lexically to 'me'.
fmu-inc | `[name & [me]]` | Search "up", a misnomer for `:out`, inclusive of the starting point, which defaults lexically to 'me'.
fasc | `[name & [me]]` | Search strictly up `:mx` edges, exclusive of the starting point, which defaults lexically to 'me'.
fasc-inc | `[name & [me]]` | Search strictly up `:mx` edges, inclusive of the starting point, which defaults lexically to 'me'.
mav | `[PROP]` | Search strictly up from `me` inclusive, to the first node containing property PROP, and return the value.
RSN | | More

tilton.mx.api/fasc (macro) [name & [me]]  Search strictly up exclusive of start