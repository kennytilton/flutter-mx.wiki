## Motivation
Matrix code has always involved simple trees of models. This in turn makes coding simpler, with nesting alone expressing trees. HTML and many UI libraries work the same.

Not Flutter. As a full-blown OO library, it simply produced different structures for different widgets, where HTML adopted all-children-all-the-time. Furthermore, with Dart a strongly typed language, it was not an option to use :children for widgets with only one child. :children expects a collection.

As I cooked up the Flutter/MX wrappers for Flutter widgets, I did what I could to recreate the HTML consistency. 

## How I make a new wrapper
* First, find the Flutter constructor in the reference. 
For example, googling "flutter scaffold" offered many hits, but I grabbed the one advertising the [Scaffold class - material library - Flutter - Dart API docs](https://api.flutter.dev/flutter/material/Scaffold-class.html).

* Next, is it stateful?
Not always easy to determine! When in doubt, I look for a section called "Inheritance". Here is the entry for Scaffold:
```
Inheritance
Object > DiagnosticableTree > Widget > StatefulWidget (bingo!) > Scaffold
```
* Next, does it take :child or :children?

Scaffold does not. 

* Next, is there some attribute that would be a child in HTML, such as the content of a text widget?

Scaffold takes a `body`, a great candidate for a nested child. So:
```
(deftag tiltontec.flutter-mx.factory/k1-body-stateful scaffold m/Scaffold)
```
...which says we can code scaffolds as if they have one child, and the `f/mx` logic will pass that along to Flutter as `:body`.

```
(fx/scaffold
      {:appBar               (fx/app-bar
                               {:title (m/Text "Flutter/MX Counter")})
       :floatingActionButton (cF (fx/floating-action-button
                                   {:onPressed (as-dart-callback []
                                                 (mswap! (fm* :z-counter) :value inc))
                                    :tooltip   "Increment"}
                                   (m/Icon m.Icons/add)))}
      (fx/center
        (fx/column {:mainAxisAlignment m.MainAxisAlignment/center}
          (fx/text "You have pushed (+) this many times:")
          (fx/text {:style (fx/in-my-context [me ctx]
                             (.-headline4 (.-textTheme (m.Theme/of ctx))))}
            {:name  :z-counter
             :value (cI 0)}
            (str (md/my-value))))))
```

That is just one example of how the answers to these questions guide my choice of existing wrappers, and may even force the creation of new wrappers. Ping me any time you need any help here, ideally with an existing Dart/Flutter or CLJD/Flutter example to replicate.

Now let us work thru some more examples to discover the edge cases I have handled so far.

## Existing wrappers
to be continued