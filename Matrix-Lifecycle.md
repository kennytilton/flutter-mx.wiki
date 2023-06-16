# Matrix Lifecycle
It may be no surprise: the Matrix lifecycles includes a beginning, middle, and end.
* _Beginning_ The API `make` function to create new models, and the immediate call to `md-awaken` to initialize and connect all reactive properties, including invoking any `watch` functions on those properties. We want models to hit the ground running, if you will, meaning they are fully operational as soon as `make` returns. Where property formulas `make` other models, those get recursively awakened.
* _Middle_ External events change individual properties, one at a time, with each change propagating fully to other, dependent properties. The entire DAG is made current with a change to X before `(mset! X 42)` returns, including dispatching any `watch` functions on the changing properties. Watch functions may enqueue reactive changes for execution after the change it is observing completes propagating.
* _End_ If a formula that made models runs again, and produces a different set of models, the lost models are "quiesced", whith any `on-quiesce` handlers being called, and with reach reactive `cell` also quiesced, disconnecting from other cells, and again having optional `on-quiesce` functions called.

Let us look at each in detail.

## Beginning -- A Big Bang

