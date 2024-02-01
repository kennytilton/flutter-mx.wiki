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

### Rolling your own helpers
Above we see the helpers this author likes. You may not like them. And you may not like super terse macro names, or lexical capture. This section will help you create your own, or none at all.

To avoid macrology altogether, just use [the navig utility](https://github.com/kennytilton/flutter-mx/wiki/Navigation#navig-full-matrix-search).

To create your own helpers, emulate this example, which:
* searches out...
* for a property that defaults to `:value`...
* from a starting node that defaults to `me`.

```
(defmacro muv-inc
  "MUV inclusive of the starting point"
  [name & [prop me]]
  (let [prop (or prop ':value)
        me-ref (or me 'me)]
    `(let [other# (tilton.mx.model.navigate/navig ~name ~me-ref
                    :me? true :out true :inside? false)]
       (tilton.mx.model.base/mget other# ~prop))))
```
n.b. Remember to consult the documented defaults for each `navig` parameter when coding your own `navig` call!

If you are new to macrology, just follow the above pattern/example carefully, and ask for help in the #matrix channel on the Clojurians Slack. Important points:
* when referencing any utility such as `mget`, qualify that with a namespace;
* if you want to emit code that includes a temporary value such as `other#`, always use a name with a trailing hash cymbol; and
* defaulting `me-ref` to `'me` means the var `me` must be bound in the code where `muv-inc` is invoked.

#### Above all
Ask for help any time! I am @kennytilton on the #Clojurians Slack.
