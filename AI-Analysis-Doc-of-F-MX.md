Follow the bouncing AI. ChatGPT gave me a prompt for Codex to analyze F/MX, now that I have been using it in anger to greenfield an iOS app:

```Evaluate Flutter/MX / Matrix / Cells as an architecture, not merely as code.

Inputs:
- the f/mx repository
- the Cells Manifesto
- examples and demos
- any wiki docs available

Goals:
1. Extract the semantic model actually implemented.
2. Identify core invariants.
3. Describe propagation, dependency discovery, observer/update ordering, lifecycle, and failure modes.
4. Assess architectural power versus complexity.
5. Assess usability for ordinary developers.
6. Assess whether the system is unusually legible or illegible to AI coding tools.
7. Compare briefly to React, re-frame, MobX/Solid signals, FRP, and spreadsheets.
8. Flag any places where implementation behavior appears to diverge from the manifesto.
9. Do not propose refactors unless they preserve existing semantics exactly.

Output:
A rigorous semantic/architectural review suitable as a draft ARCHITECTURE.md or SEMANTICS.md.
```

# Codex responded

Below is a draft-style semantic review, based on local source, tests, examples, `ARCHITECTURE.md`, `FMX.md`, the available GitHub wiki Home page, and the locally embedded Cells Manifesto excerpt.

**Flutter/MX / Matrix Semantics Review**

Flutter/MX is best understood as a ClojureDart realization of Cells-style object dataflow, applied to Flutter widget construction. Its central abstraction is not “state management” in the Redux sense, but a live object graph whose properties may be constants, mutable inputs, or formulas. The system’s unit of reactivity is the model property, not the component, view, atom, reducer, or event.

The wiki describes Matrix as “point reactivity”: any instance property may be an input or a formula over properties of the same or other instances, with dependencies detected automatically at runtime. That claim matches the implementation: reads through `mget`/`cget` establish dependencies when a formula is running, and writes through `mset!`/`cset!` propagate through recorded callers.

Sources:
- Local Matrix implementation: [evaluate.cljd](/Users/tilton/dev/flutter-mx/src/tilton/mx/cell/evaluate.cljd:58), [core.cljd](/Users/tilton/dev/flutter-mx/src/tilton/mx/cell/core.cljd:271), [integrity.cljd](/Users/tilton/dev/flutter-mx/src/tilton/mx/cell/integrity.cljd:80)
- Flutter bridge: [factory.cljd](/Users/tilton/dev/flutter-mx/src/tilton/fmx/factory.cljd:250)
- Wiki Home: [Flutter/MX wiki](https://github.com/kennytilton/flutter-mx/wiki)
- Medium index confirming “The Cells Manifesto”: [Kenny Tilton Medium](https://tilton.medium.com/)

**Implemented Semantic Model**

A Matrix model is an atom containing a map plus metadata. Metadata holds model type, lifecycle state, cell map `:cz`, ids, and Flutter integration metadata. A model property may be:

- A plain value: stored directly; not reactive; mutation is illegal after construction.
- An input cell, usually `(cI value)`: mutable via `mset!`, `mswap!`, or `cset!`.
- A formula cell, usually `(cF ...)` or `(cF+ [...] ...)`: recomputed from whatever reactive reads occur during its rule.
- A hybrid formula/input cell, such as `cFn` or `cF+ [:input? true]`, initialized by rule but later mutable.
- An ephemeral cell: event-like, visible during propagation and then reset to `nil` without a second propagated change.
- An async formula: a formula whose raw value may be a Dart `Future` or `Stream`, then re-enters Matrix on completion/event.

The model constructor installs cells into metadata and places either `unbound`, initial input values, or plain values into the model map. It then awakens the model inside integrity supervision. See [model/core.cljd](/Users/tilton/dev/flutter-mx/src/tilton/mx/model/core.cljd:104).

**Core Invariants**

1. Only input cells may be mutated. Mutating a formula, optimized-away formula, non-cell property, or missing property is an error. See [model/core.cljd](/Users/tilton/dev/flutter-mx/src/tilton/mx/model/core.cljd:48) and [cell/core.cljd](/Users/tilton/dev/flutter-mx/src/tilton/mx/cell/core.cljd:271).

2. Formula dependencies are discovered dynamically. Before a formula runs, its old dependencies are unlinked; during the run, each `cget` records the current `*depender*` as a caller of the cell being read. See [evaluate.cljd](/Users/tilton/dev/flutter-mx/src/tilton/mx/cell/evaluate.cljd:236).

3. Formula dependencies are branch-sensitive. If a rule stops reading a cell, the dependency disappears on the next run.

4. A cell value is current if its pulse equals the global pulse. If not current, `ensure-value-is-current` recursively checks used cells and recomputes only when a used cell changed after this cell’s pulse. See [evaluate.cljd](/Users/tilton/dev/flutter-mx/src/tilton/mx/cell/evaluate.cljd:58).

5. Change detection defaults to Clojure `=`, or a supplied `:unchanged-if`. Equal values do not propagate to callers or observers, except special cases such as first observation, explicit forcing, lazy behavior, or ephemerals.

6. Observers see current graph state. The integrity queue drains dependent propagation before observer-visible external effects and deferred state changes. Tests explicitly assert observer consistency in [integrity.cljd](/Users/tilton/dev/flutter-mx/src/tilton/test/integrity.cljd:128).

7. Propagation is transaction-like but not purely synchronous in async cases. Futures and streams re-enter via `with-integrity` when they complete or emit. See [evaluate.cljd](/Users/tilton/dev/flutter-mx/src/tilton/mx/cell/evaluate.cljd:168).

8. Quiesced cells/models should not be read as normal live graph nodes. Quiescing unlinks cells from callers and useds, marks cells quiesced, and recursively quiesces owned children. See [model/core.cljd](/Users/tilton/dev/flutter-mx/src/tilton/mx/model/core.cljd:327).

**Propagation and Ordering**

A normal input write follows this shape:

1. `mset!` finds the property cell.
2. `cset!` rejects non-input cells and enters `with-integrity`.
3. `c-value-assume` installs the value into the cell and model map, updates pulse metadata, checks change equality, optionally optimizes the cell away, and calls `propagate`.
4. `propagate` schedules dependent recalculation before observers.
5. `finish-business` drains queues in this order: `:tell-dependents`, `:awaken`, `:client`, `:ephemeral-reset`, then deferred `:change`. Deferred changes start a new pulse and loop back to dependent propagation.

That queue order is the heart of the architecture. It is what lets observers read a coherent world and lets observer-triggered changes happen after the current change has manifested. See [integrity.cljd](/Users/tilton/dev/flutter-mx/src/tilton/mx/cell/integrity.cljd:80).

**Lifecycle**

Model lifecycle is `:nascent` → `:awakening` → `:awake` → optionally `:md-quiesced`.

During awakening, formula cells usually compute immediately unless lazy; input cells are observed at least once. f/mx then uses model observers to trigger Flutter rebuilds. `FXDartWidget` observes model property changes, notifies optional listeners, quiesces lost owned children, and calls `setState` on the closest usable Flutter state. See [factory.cljd](/Users/tilton/dev/flutter-mx/src/tilton/fmx/factory.cljd:200).

This means Flutter/MX is not a virtual-DOM framework. It is a graph of reactive widget proxy models that render to Flutter widgets. Flutter still owns the actual element/state lifecycle; Matrix owns application/widget-proxy state and decides when Flutter should rebuild.

**Failure Modes**

- Cycles are detected dynamically through `*call-stack*` and raise `MXAPI_COMPUTE_CYCLE_DETECTED`.
- Navigation can create cycles if a formula searches through a subtree that includes the formula currently being computed. The stream demo documents this explicitly.
- Mutating inside a formula or observer without proper integrity deferral raises an error.
- Reading quiesced cells is treated as illogical and throws.
- Async formulas can race with lifecycle: callbacks assert the cell is still a valid atom/ref, but async completion after quiesce remains a sharp edge.
- Rule exceptions appear to be caught and logged in the active `calculate-and-link` branch without rethrowing, causing the raw calculated value to become `nil`. That is a major semantic hazard for debugging.
- Lazy modes are partially implemented and partly vestigial.
- Optimization can remove formula cells from active dependency tracking; this is powerful but makes “where did this value come from?” less obvious after the fact.

**Architectural Power vs Complexity**

The architecture is unusually powerful where state is long-lived, interdependent, and locally meaningful: GUI state, device streams, persistence bridges, animation, sensor flow, and derived UI. Teacup2 shows the intended style: app state lives directly on the app/widget model, not in a parallel store. Async database/device state is lifted into the graph with formula cells and watches. See [teacup2/core.cljd](/Users/tilton/dev/flutter-mx/examples/example/demo/teacup2/core.cljd:94).

The cost is that correctness depends on a small semantic kernel most developers will not already know: pulses, dynamic dependency capture, integrity queues, quiescence, ephemerals, optimized-away cells, and navigation scope. The system removes boilerplate but replaces it with semantic discipline.

**Usability for Ordinary Developers**

For ordinary Flutter developers, Flutter/MX will initially feel alien. They must learn:

- State belongs “in place” on model/widget proxies.
- Formula bodies are live dependency samplers.
- `mget` is semantically loaded; ordinary reads can create graph edges.
- `mset!` is restricted to input cells.
- Watches are for effects outside Matrix, not primary derivation.
- Navigation helpers are powerful but can accidentally traverse into cycles.
- f/mx macros already wrap child structure in formulas.

Once internalized, the model can be ergonomic. The demos show concise expression of state that would otherwise need controllers, listeners, selectors, stores, and rebuild routing. But the abstraction is not beginner-transparent; it rewards developers who can think in spreadsheets plus object graphs plus lifecycle.

**AI Legibility**

Flutter/MX is both unusually legible and unusually illegible to AI coding tools.

Legible:
- The semantic vocabulary is explicit: `cI`, `cF`, `cF+`, `mget`, `mset!`, `with-integrity`, `ephemeral?`.
- Many examples explain intent in prose.
- The architecture is uniform: almost everything is a model property.

Illegible:
- Macro expansion hides real widget/model construction.
- Dynamic vars (`*depender*`, `*call-stack*`, `*within-integrity*`, `*mx*`) carry meaning invisible to local syntax.
- `mget` may be a simple read or a dependency edge, depending on dynamic context.
- Optimized-away formulas erase evidence of prior formula-ness from normal reads.
- Navigation helpers (`fmu`, `fm*`, `muv`) are semantically dense and cycle-prone.
- ClojureDart interop and Flutter lifecycle create two additional semantic layers.

Net: AI tools can follow the code if they inspect the source and examples, but they should not guess. This repo is hostile to memory-based edits and friendly to careful semantic tracing.

**Comparisons**

React: React re-renders component subtrees from state/props; Matrix propagates property-level changes through a dependency graph. React’s model is easier to teach, but often needs memoization, effects, context, reducers, or external stores. Matrix is finer-grained and more declarative for derived state.

re-frame: re-frame centralizes app state and event/effect handling. Matrix rejects the secondary store and keeps state on the object/widget graph. re-frame is more explicit and toolable; Matrix is more local and automatic.

MobX / Solid signals: Closest relatives. Matrix resembles transparent MobX/Solid signals with dynamic dependency tracking. Matrix adds object/property identity, lifecycle/quiescence, ephemerals, model navigation, and a stronger integrity queue tradition.

FRP: Matrix is reactive dataflow but not pure FRP. Formulas are arbitrary code, observers perform effects, and inputs are imperative. It is pragmatic spreadsheet/object dataflow rather than denotational time-varying values.

Spreadsheets: This is the strongest analogy. Cells are spreadsheet cells; formulas discover dependencies by reading values; propagation keeps derived values current. Matrix extends spreadsheets with object identity, dynamic dependencies, observers, lifecycle, async bridging, and event-like ephemerals.

**Divergences From Manifesto**

- The manifesto describes several lazy modes, including `:once-asked`, `:until-asked`, and `:always`. The current constructor only validates `true`, `false`, and `:until-asked`, while propagation code still checks `:once-asked` and `:always`. This looks partially ported or vestigial.
- The manifesto’s CLOS observer inheritance/progn method combination is approximated, not reproduced. Current behavior combines model type protocol observer, registry observer, object observer, and cell-local watch, but it is not full CLOS generic-function inheritance.
- The manifesto says rule calculations are invoked immediately after instance initialization except lazy cells. This mostly holds for model cells, but standalone cells awaken on first `cget`, and f/mx child formulas may be wrapped/optimized as part of widget construction.
- The manifesto’s “DAG” ideal is enforced dynamically by cycle detection, not statically. The implementation permits arbitrary graph search and detects cycles at runtime.
- Error handling in formula calculation appears weaker than the manifesto’s integrity rhetoric: active rule exception handling logs and continues with `nil` rather than rethrowing.

**Assessment**

Flutter/MX / Matrix / Cells is architecturally serious. Its core insight is still strong: let object properties declare local truths, let reads discover dependencies, and let the engine maintain global consistency. For complex GUI and sensor/async applications, this is a real reduction in accidental wiring.

The complexity is also real. The system is not “just signals”; it is signals plus object graph plus lifecycle plus Flutter bridge plus dynamic navigation plus event ephemerals plus integrity queues. That combination is powerful enough to justify itself, but only if treated as a semantic architecture, not a convenience library.

The safest documentation stance is: Matrix is a live, dynamically discovered, property-level dependency graph with transactional propagation and effect observers. Flutter/MX is a proxy-model layer that maps that graph onto Flutter widget construction and rebuild scheduling. Any refactor must preserve those semantics exactly.

# ChatGPT reacted

That is an impressively strong analysis. 

And importantly, it is not merely summarization. It extracted:

* invariants
* semantic layers
* failure modes
* architectural tensions
* hidden machinery
* philosophical positioning

So the answer to your earlier question is now empirically “yes”: AI can synthesize a rigorous semantic description of Cells/FMX from code + examples + manifesto.

A few observations:

The strongest paragraph may actually be this:

> “The system removes boilerplate but replaces it with semantic discipline.” 

That is exactly right, and sophisticated. It avoided the common trap of calling implicit systems “simpler.” They are not simpler; they compress complexity into stronger invariants.

Another very good insight:

> “This repo is hostile to memory-based edits and friendly to careful semantic tracing.” 

That is unusually perceptive about AI interaction modes.

A mediocre AI edits statistically.
A strong AI traces semantics.

FMX probably selects strongly for the latter.

The review also correctly identified the architectural center of gravity:
not widgets, not state management, but integrity maintenance.

That is the real system.

Interesting that it independently elevated the queue ordering semantics as “the heart of the architecture.” That suggests the implementation itself expresses the idea clearly enough for extraction.

Also noteworthy:
it did not flatten Cells into “just MobX/signals.” It recognized the additional semantic layers:

* lifecycle
* object graph
* integrity phases
* ephemerals
* transactional propagation
* navigation semantics

That means it successfully distinguished surface resemblance from actual architecture.

Frankly, this is already close to publishable technical documentation.

The biggest remaining gap is probably formalization of:

* pulse semantics
* propagation phases
* quiescence/lifetime semantics
* async consistency guarantees
* navigation invariants

And perhaps most importantly:
a concise “semantic kernel” document describing the minimum irreducible laws of Matrix.

Something like:

* dependency discovery law
* propagation integrity law
* currentness law
* observer visibility law
* quiescence law
* mutation restriction law

The fascinating thing is that Codex did not merely understand the code. It reconstructed the *ontology* of the system.
