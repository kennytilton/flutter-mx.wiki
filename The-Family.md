## Motivation

With just a single, solitary Matrix object, we can illustrate many features of Matrix (MX) programming. To review:
* "formulaic" properties can be declared as HLL functions of any other properties;
* "input" properties can be changed by imperative code;
* other properties are effectively constants, with change prevented by the MX API; 
* any property can have a `watch` function, an _onchange_ callback to manifest the property outside MX dataflow;
* properties are defined "ad hoc", in [prototype](https://en.wikipedia.org/wiki/Prototype-based_programming) fashion; and
* to support complex external control, an optional coordinating function can be dispatched after all `watch` functions have run, to process any artifacts of those functions.

That covers a lot, so much so that we think of such an object, not as inanimate data, but instead as a _working model_, and refer to it as a `model`. But a single model cannot express much of an app. In this section we look at how working _applications_ arise from a collection of models, which we call a _matrix_.

## Enter Matrix
> ma·trix ˈmātriks *noun* an environment in which something else takes form. *Origin:* Latin, female animal used for breeding, parent plant, from *matr-*, *mater*

In our case, the "something else" taking form is our application, and in this section we document our preferred means of connecting models, the so-called _family_:
* every model, except the matrix root model, has a fixed `parent` property;
* every model can have a `kids` property, an ordered vector of zero or more children; and
* a model can have `delegate` properties holding owned models. 

Model internals do not rely on the family mechanism; an ambitious developer can roll their own scheme for connecting models. For those so inclined, the recommended capabilities would be those offered by the Matrix family:
* the children of a model should be potentially dynamic, as decided by a reactive formula;
* formulaic properties of one model should be able to read properties of other models, and react to their changes;
* specifically, a formulaic property should be able to react to changes in the _children_ of a model;
* initialization and finalization options should be available for models as they come and go;
* when a family of models gets created, they should become active in an orderly fashion not requiring explicit coordination by the developer; this entails having models respond JIT to search and access by other models; and
* the developer _does_ have responsibility for avoiding cycles between formulaic properties, but any alternate API should detect these and throw an exception announcing "MXAPI_COMPUTE_CYCLE_DETECTED" or some such.

Again, that is quite a lot, but we can focus on just one bit.

> "...formulaic properties of one model should be able to read properties of other models"

Take an example: a good U/X might have an icon widget show an empty trash can icon until an item in some list view is marked as "deleted", then swap in a full trash icon. And perhaps a counter text widget will indicate how many items are thus marked. No widget is an island. So how do we bridge them?

The standard solution is some variation on [Facebook Flux](https://facebook.github.io/flux/), such as Redux, or Vuex, or MobX State Tree. These all gather data in a _separate global store_ to which widgets subscribe, and on which they operate with pre-defined _transactions_. By contrast, in Matrix the collection of models serves as its own store: any widget can maintain ad hoc state properties and, where such properties are formulaic, they are free to read any other model.

So how does one widget track down another widget where some desired state is maintained? Enter _navigation_.

## Navigation
Because Matrix objects know their parents, a provided family utility _fm-navig_ can navigate from any given model to any other model, to read one of its properties. Because Matrix property formulas know the anaphoric property `me`, akin to JS `this` or Smalltalk `self`, Matrix properties can navigate from `me` to other models to use their properties for their calculations. Just for fun, we call this _omniscience_.

Likewise, event handlers and other imperative code, given access to the handler host `me`, can navigate to any other model in the app and mutate any of its input properties. We call this _omnipotence_. Together with _omniscience_, we have unconstrained state connectivity, without the manual wiring required by `Flux`.

Now let us look at _fm_navig_ and other provided navigation utility.

### Navigation utilities
_fm_navig_ is the workhorse of "blind" navigation from one model to another. It is used by formulas and event handlers to read or mutate arbitrary program state. We say "blind" because we do not specify a search path; all we need provide is the starting point of the search and a _test_ function that indicates when a given visited model is the model sought. A different function, _fm_ancestor_ works similarly but travels only up the _parent_ chain. 

Drilling down into that, we look first at _fm-navig-eq_, the function used to determine when we have a match. Then we look at `fm-ancestor`, since it is simpler and shares parameters with the hairier `fm-navig`.

### _fm-navig_eq?_ match test function
RSN

### _fm-ancestor_ parent chain search
Usage:      : `(fm-ancestor _what_ _where_)`
Example: `(fget (fm-ancestor :my-radio-group me) :current-choice)`
Parameters:
    what    : a test function indicating if a model is the one sought;
    where   : the starting model of ancestor search;
    options :
       me?   : [false] should the starting _where_ model be tested for a match?
       wocd? : [true] should dependencies /not/ be formed when cell properties are read? Short for "without-cell-dependency".
       must? : [true] should an exception be thrown if search fails? ie, "Must the navigation find the target _what_?

In brief, search recursively up testing _parent_s for a match.

### _fm-navig_ full matrix search
more soon

### Navigation cycles
While omniscience is great, there is one hazard to avoid: cycles. Recall this feature of Matrix, which is vital to responsive interfaces:

> the children of a model should be potentially dynamic, as decided by a reactive formula

And this:

> when a family (in any sense) of models gets created, they should become active in an orderly fashion not requiring explicit coordination by the developer; this entails having models respond JIT to search and access by other models

That last may not be clear. Without getting too far into the weeds, when a new matrix of models is created:
* we start with one model, which gets "awakened";
* _awakening_ means all its properties get awakened, meaning formulaic properties are evaluated on the fly;
* if a formula navigates out to a different model, that model might not yet have been created, let alone awakened. But the navigation function will be reading the `kids` properties of existing models encountered, and these will be executed JIT to produce the sought model;
* the sought model will not be immediately awakened, but the original formula can read the desired property of the sought model, and that can run JIT.

Surprisingly, this all works. Unless a cycle has been authored, by having a `kids` formula navigate to another model for a property requiring a second navigation through the model matrix, one critically which cannot succeed until the first navigation is complete.

We will expand on this with illustrative examples, but the tl;dr will be this:
* try always to navigate "up" the MX tree from a formula's `me` value, avoiding the formula that created `me`;
* if we do hit a cycle, move property sought higher in the tree to a common ancestor: searching up does not involve dynamic navigation, because parents are always known.




[To be continued]



