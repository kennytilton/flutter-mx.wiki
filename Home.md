## Welcome to the Flutter/MX Wiki

Flutter/MX (`f/mx` for short) applies the [Matrix](https://github.com/kennytilton/matrix/blob/main/README.md) reactive library to [Flutter](https://flutter.dev/), a Dart GUI, with [ClojureDart](https://github.com/Tensegritics/ClojureDart) as the implementation language.

### Flutter
Flutter is implemented in Google's statically typed [Dart](https://dart.dev/), a "client-optimized language for developing fast apps on any platform". By "any" they mean Web, mobile (iOS or Android), and even Win32, Cocoa, or UNIX desktops. 

### ClojureDart
ClojureDart is a port of Clojure to Dart, and comes with substantial Flutter support. That support includes dozens of self-contained example apps implemented using `cljd.flutter.alpha2` macrology to make Flutter more approachable. Widgets implemented using `alpha2` may be included as sub-components in an `f/mx` component, but not the other way around. 

### Matrix
Matrix breaks the mold of today's GUI frameworks in many ways, all in the interest of expressive power:
* no Flux/Redux/Vuex secondary store: GUI state is managed "in place";
* "point" reactivity: all reactivity consists of object properties depending on other objects' properties;
* transparency I: a property's dependencies are detected automatically. 
* transparency II: changing a property automatically updates its dependencies as needed (without glitches);
* dynamic dependency graph: a property's dependencies are recomputed each time it gets computed;

MORE TO COME!


## Next steps for Flutter/MX
We will be working on this for a while. To move things along for those just exploring `f/mx`, we plan first a code walkthrough of a few [CLJD Samples](https://github.com/Tensegritics/ClojureDart/tree/main/samples) that have been ported from `alpha/widget` to `f/mx`. That will let the reader cut straight to the chase of:
* `f/mx` constructor syntax twists; and
* the fun part, Matrix reactive dataflow mechanics.

The goal at first will be to support new developers actually coding `f/mx`, especially those already coding CLJD+Flutter.

More to come RSN.
