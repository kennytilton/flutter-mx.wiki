## Motivation

With just a single, solitary Matrix object, we can illustrate many features of Matrix (MX) programming. To review:
* "formulaic" properties can be declared as HLL functions of any other properties;
* "input" properties can be changed by imperative code;
* other properties are effectively constants, with change prevented by the MX API; 
* any property can have a `watch` function, an _onchange_ callback, to manifest the model externally; and
* to support complex external control, an optional coordinating function can be provided to run after all `watch` functions have run after one state change, to process any artifacts of those functions.

That covers a lot, so much so that we think of such an object, not as inanimate data, but instead as a _working model_, and refer it as a `model`. But a single model cannot express much of an app. In this section we look at how working _applications_ arise from a collection of models, which we call a _matrix_.

## Enter Matrix
> ma·trix ˈmātriks *noun* an environment in which something else takes form. *Origin:* Latin, female animal used for breeding, parent plant, from *matr-*, *mater*

In our case, the "something else" taking form is our application, and in this section we document our preferred means of connecting models, the so-called Family type:
* every model except the root has a `_parent` property;
* every model can have a `kids` property, an ordered vector of zero or more children; and
* a model can have `delegate` properties holding owned models. 

Model internals do not rely on the Family mechanism, so others are possible. The recommended capabilities would be those of Family:
* the children of a model should be potentially dynamic, as decided by a reactive formula;
* formulaic properties of one model should be able to read properties of other models, and react to their changes;
* specifically, a formulaic property should be able to react to changes in the _children_ of a model;
* initialization and finalization options should be available for models as they come and go;
* when a family (in any sense) of models gets created, they should become active in an orderly fashion not requiring explicit coordination by the developer; this entails having models respond JIT to search and access by other models; and
* the developer _does_ have responsibility for avoiding cycles, but any alternate API should detect these and throw an exception announcing "MXAPI_COMPUTE_CYCLE_DETECTED".

Again, that is quite a lot, but we can focus on just one bit.

> "...formulaic properties of one model should be able to read properties of other models"

Take an example: a good U/X might show a trash can icon as empty until an item in some list view is marked as "deleted". And perhaps a counter field will indicate how many items are thus marked. No widget is an island. So how do we connect them?

The standard solution is some variation on [Facebook Flux](https://facebook.github.io/flux/), such as Redux, or Vuex, or MobX State Tree. These all gather data in a _separate store_ to which widgets subscribe, and on which they operate with pre-defined _transactions_. By contrast, in Matrix the collection of models serves as its own store: any widget is free to read any other model. Enter _navigation_.

## Navigation

Because Matrix objects know their parents, a navigation utility can, given one object in an MX tree, navigate to any other model object and read one of its properties. Just for fun, we call this _omniscience_.

Likewise, event handlers and other imperative code, given access to the handler host `me`, can navigate to any other model in the app and mutate any of its input properties. 

[To be continued]



