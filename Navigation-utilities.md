A glossary of frequently used navigation helpers, and pointers on how to roll your own.

These are as they have evolved over the years, and they work for one developer. Feel free to come up with your own personal toolkit.

Helper|Namespace| Description
--- | :----------------------------- | :---
fmu | tilton.mx.api | Search "up", a misnomer for `:out`, excluding the starting point, which defaults lexically to 'me'.
fmu-inc | tilton.mx.api | Search "up", a misnomer for `:out`, inclusive of the starting point, which defaults lexically to 'me'.
fasc | tilton.mx.api | Search strictly up `:mx` edges, exclusive of the starting point, which defaults lexically to 'me'.
fasc-inc | tilton.mx.api | Search strictly up `:mx` edges, inclusive of the starting point, which defaults lexically to 'me'.
RSN | | More

tilton.mx.api/fasc (macro) [name & [me]]  Search strictly up exclusive of start