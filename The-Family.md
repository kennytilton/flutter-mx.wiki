## Motivation

A single Matrix object can manifest many features of Matrix programming:
* any property can be associated with an _onchange_ callback;
* formulaic properties can be declared as HLL functions of any other property; and
* so-called "input" properties can be assigned to, aka mutated, by arbitrary imperative code, including _onchange_ calllbacks.

That is nice, but one object cannot express much of an app. While there is nothing mandatory about this, and developers are free to go a different way, Matrix includes support for what we call "families": every object other than the root knows its parent object, and an object can have zero or more _kids_.

Some details: the parent property must be provided when an MX instance is created, and cannot be changed. The _kids_ property can be an MX formula, and compute dynamic application shape at run time.

In `mxWeb`, the HTML UI wrappd by Matrix, this tree structure aligns with the DOM tree structure. In `Flutter/MX`, where structure goes beyond `child/children` to include Flutter objects as non-child _delegates_ properties, we still view the core structure as a simple tree of parent/kids.

## Omniscience and Omnipotence

Because Matrix objects know their parents, a navigation utility can, given one object in an MX tree, navigate to any other model object and read one of its properties.We call this _omniscience_.

Likewise, event handlers and other imperative code, given access to the handler host `me`, can navigate to any other model in the app and mutate any of its input properties. 

In both cases of `mxWeb` and `f/mx`, the parent-child structure is implicit in the nesting of widgets under widgets.



