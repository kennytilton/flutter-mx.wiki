# Matrix Lifecycle
No surprise: the Matrix (MX) lifecycle includes clear beginning, middle, and end stages.
* _Beginning_ The API `make` function to create new models, and the immediate call to `md-awaken` to initialize and connect all reactive properties, including invoking any `watch` functions on those properties. We want models to hit the ground running, if you will, meaning they are fully operational as soon as `make` returns. Where property formulas `make` other models, those get recursively awakened.
* _Middle_ External events change individual properties, one at a time, with each change propagating fully to other, dependent properties. The entire DAG is made current with a change to X before `(mset! X 42)` returns, including dispatching any `watch` functions on the changing properties. Watch functions may enqueue reactive changes for execution after the change it is observing completes propagating.
* _End_ If a formula that made models runs again, and produces a different set of models, the lost models are "quiesced", with any `on-quiesce` handlers being called, and with reach reactive `cell` also quiesced, disconnecting from other cells, and again having optional `on-quiesce` functions called.

Let us look at each in detail.

## Beginning -- A Big Bang
The largest MX app, consisting perhaps of dozens of widgets, gets created by a single call to `make`, to create and activate one `model`. The rest of the app gets created as formula properties of the first model are evaluated, some of which create other models. This continues recursively, until a full application structure is produced, rooted by the original.

Let us look at the details of the processing done by `make`:
* some internals housekeeping we can ignore;
* each property gets awakened, in the order they appear;
  * if a property is provided an _input cell_, the initial value is installed in the property;
  * if a property receives a _formula cell_, the formula is run at once to produce the property's initial value;
  * a formula->input cell runs once to compute an initial value from arbitrary other state, then convert to an input cell. This can be compared to an OO constructor function doing interesting one-time initialization of a new instance; 
  * if a property has a `watch` function, it gets dispatched at once in case a widget requires external initialization;
  * a watch function can decide to make a state change, but must use a "deferral" API to enqueue the change for later.
  * n.b.: the _prior-value_ passed to the watch function during `md-awaken` is the symbol `unbound`.
  * if a formula `make`s nested models, they are immediately awakened. This can recursively expand as far as memory allows. Hence `Big Bang`.

#### JIT Structure
The experienced MX developer may spot something scary in the Big Bang:
* given: formulas are free to navigate to any other model in the larger "Matrix" of models; and
* given: properties are awakened in no particular order: 
* problem: how can a formula be sure the model to which it has to navigate has been created?

The answer is JIT state. The navigation utility does an expanding depth-first, left-to-right starting from some model starting point. It does this by asking for the `kids` of the model. If they have not been computed, they will be just in time (JIT). If the descendant search fails, the parent of the original model is recursively searched similarly, skipping the original.

Note that as the search continues and models are created on the fly, these are enqueued for their own awakening.

```
We were surprised when this worked, and took it as a good sign that it does.
```

## Middle
The middle phase of a model's life is simple:
* if they have input cells, arbitrary procedural code can mutate them;
* if they have formula cells, these might get triggered by a change to dependencies, input or formulaic;
* if a property changes, any watch function will run;
* nb. watch functions, can enqueue mutations of input cells for execution once the current mutation finishes propagating
* nb. because formulas can compute _structure_, the overall population of models, the _matrix_, changes over time to make apps responsive.

## End
When a containing model decides it no longer needs nested models, their abandonment is noted by MX internals and they are quiesced.

The function `md-quiesce` calls `c-quiesce` on any cells attached to properties, then adjusts the model's _meta_ to indicate it is no longer active. If it has an `on-quiesce` property, that will be dispatched by the MX engine. Useful for resource clean-up.

Likewise, any cell can have an `on-quiesce` property, and those get dispatched.

Finally, all cells "unlink" the two-way connections they have with dependents or dependencies.