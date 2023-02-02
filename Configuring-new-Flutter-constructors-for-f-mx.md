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


* k1-child-stateful: only one child is allowed, and that will be passed as `:child` to the constructor.
* k1-child-stateless: see stateful variant
* k1-content-stateless: only one child is allowed, and that will be passed as `:content` to the constructor.
* children-stateless: the MX `kids` get passed as `:children`.
* childless-stateless: simple. Examples: AppBar, DataTable, RoundedRectangleBorder, ListTile, FlutterLogo
* konly-param1-stateless: only one child allowed, and that is passed as the first parameter to the constructor. Examples: Text.



(defmacro konly-param1-stateful [fx-class fx-props mx-props only-kid]
  (let []
    `(tiltontec.flutter-mx.factory/make-fx (new tiltontec.flutter-mx.factory/FXDartWidget)
       ~fx-props
       (assoc ~mx-props
         :_param-1 (tiltontec.cell.core/cF ~only-kid)
         :fx-class (quote ~fx-class)
         :fx-gen (fn [me ctx]
                   (reify :extends (m/StatefulWidget
                                     .key (tiltontec.flutter-mx.core/fx-resolve me ctx
                                            (tiltontec.model.core/mget me :key)))
                     (~'createState [_#]
                       (reify :extends w/State
                         (^void ~'initState [this]
                           ;(.initState ~'^super this)
                           (tiltontec.flutter-mx.factory/record-fx$state me this)
                           (when-let [init (mget me :initState)]
                             (dpx :calling-initstate-of (tiltontec.cell.base/minfo me))
                             (init this me)))
                         (~'build [_# ctx]
                           (dpx :konly-param1-stateful-build-entry)
                           (with-flutter-ref
                             (~fx-class (tiltontec.flutter-mx.core/fx-render ctx
                                          (mget me :_param-1))
                               ~@(let [kvs (for [[k# _#] fx-props]
                                             [(symbol (str "." (name k#)))
                                              `(tiltontec.flutter-mx.core/fx-resolve ~k# me ctx
                                                 (tiltontec.model.core/mget me ~k#))])]
                                   (apply concat kvs))))))))))
       nil)))

(defmacro childless-stateful [fx-class fx-props mx-props]
  (let []
    `(tiltontec.flutter-mx.factory/make-fx (new tiltontec.flutter-mx.factory/FXDartWidget)
       ~fx-props
       (assoc ~mx-props
         :fx-class (quote ~fx-class)
         :fx-gen (fn [me ctx]
                   (reify :extends (m/StatefulWidget
                                     .key (tiltontec.flutter-mx.core/fx-resolve me ctx
                                            (tiltontec.model.core/mget me :key)))
                     (~'createState [_#]
                       (reify :extends w/State
                         (^void ~'initState [this]
                           ;(.initState ~'^super this)
                           (tiltontec.flutter-mx.factory/record-fx$state me this)
                           #_(when-let [init (mget me :initState)]
                               (init this me)))
                         (~'build [_# ctx]
                           (with-flutter-ref
                             (~fx-class
                             ~@(let [kvs (for [[k# _#] fx-props]
                                           [(symbol (str "." (name k#)))
                                            `(tiltontec.flutter-mx.core/fx-resolve ~k# me ctx
                                               (tiltontec.model.core/mget me ~k#))])]
                                 (apply concat kvs))))))))))
       nil)))


(defmacro prop-param1-childless-stateful [p1-prop-name fx-class fx-props mx-props]
  (let []
    `(tiltontec.flutter-mx.factory/make-fx (new tiltontec.flutter-mx.factory/FXDartWidget)
       ~fx-props
       (assoc ~mx-props
         :fx-class (quote ~fx-class)
         :fx-gen (fn [me ctx]
                   (reify :extends (m/StatefulWidget
                                     .key (tiltontec.flutter-mx.core/fx-resolve me ctx
                                            (tiltontec.model.core/mget me :key)))
                     (~'createState [_#]
                       (reify :extends w/State
                         (^void ~'initState [this]
                           ;(.initState ~'^super this)
                           (tiltontec.flutter-mx.factory/record-fx$state me this)
                           (when-let [init (mget me :initState)]
                             (init this me)))
                         (~'build [_# ctx]
                           (with-flutter-ref
                             (~fx-class (tiltontec.flutter-mx.core/fx-resolve :ico-prop me ctx
                                        (tiltontec.model.core/mget me ~p1-prop-name))
                             ~@(let [kvs (for [[k# _#] (dissoc fx-props p1-prop-name)]
                                           [(symbol (str "." (name k#)))
                                            `(tiltontec.flutter-mx.core/fx-resolve ~k# me ctx
                                               (tiltontec.model.core/mget me ~k#))])]
                                 (apply concat kvs))))))))))
       nil)))

(defmacro k1-body-stateful [fx-class fx-props mx-props body]
  (let []
    (assert (not (contains? fx-props :body))
      (str "For " fx-class ", provide the body as (the only) child widget, not as a parameter."))
    `(tiltontec.flutter-mx.factory/make-fx (new tiltontec.flutter-mx.factory/FXDartWidget)
       ~fx-props
       (assoc ~mx-props
         :fx-class (quote ~fx-class)
         :fx-gen (fn [me ctx]
                   (reify :extends (m/StatefulWidget
                                     .key (tiltontec.flutter-mx.core/fx-resolve me ctx
                                            (tiltontec.model.core/mget me :key)))
                     (~'createState [_#]
                       (reify :extends w/State
                         (^void ~'initState [this]
                           ;(.initState ~'^super this)
                           (tiltontec.flutter-mx.factory/record-fx$state me this)
                           (when-let [init (tiltontec.model.core/mget me :initState)]
                             (init this me)))
                         (~'build [_# ctx]
                           (let [bod# (tiltontec.flutter-mx.core/fx-resolve :kid1 me ctx
                                        (first (tiltontec.model.core/md-kids me)))]
                             (with-flutter-ref
                               (~fx-class
                               .body bod#
                               ~@(let [kvs (for [[k# _#] fx-props]
                                             [(symbol (str "." (name k#)))
                                              `(tiltontec.flutter-mx.core/fx-resolve ~k# me ctx
                                                 (tiltontec.model.core/mget me ~k#))])]
                                   (apply concat kvs)))))))))))
       (tiltontec.model.core/cFkids ~body))))


(defmacro k1-home-stateful [fx-class fx-props mx-props & children]
  (let []
    ;(assert (not (contains? fx-props :home)) "k1-home-stateful passed :home param in FX props, but expects :home as first child")
    ;(assert (not (contains? mx-props :home)) "k1-home-stateful sees :home in MX props, but expects :home as first child")
    `(tiltontec.flutter-mx.factory/make-fx (new tiltontec.flutter-mx.factory/FXDartWidget)
       ~fx-props
       (assoc ~mx-props
         :fx-class (quote ~fx-class)
         :fx-gen (fn [me ctx]
                   (reify :extends (m/StatefulWidget
                                     .key (tiltontec.flutter-mx.core/fx-resolve me ctx
                                            (tiltontec.model.core/mget me :key)))
                     (~'createState [_#]
                       (reify :extends w/State
                         (^void ~'initState [this]
                           ;(.initState ~'^super this)
                           (tiltontec.flutter-mx.factory/record-fx$state me this)
                           (when-let [init (tiltontec.model.core/mget me :initState)]
                             ;; this is where widgets can build controllers who vsync
                             (init this me)))
                         (~'build [_# ctx]
                           (let [bod# (tiltontec.flutter-mx.core/fx-resolve :kid1 me ctx
                                        (first (tiltontec.model.core/md-kids me)))]
                             (with-flutter-ref
                               (~fx-class
                               .home bod#
                               ~@(let [kvs (for [[k# _#] fx-props]
                                             [(symbol (str "." (name k#))) ;;k#
                                              `(tiltontec.flutter-mx.core/fx-resolve ~k# me ctx
                                                 (tiltontec.model.core/mget me ~k#))])]
                                   (apply concat kvs)))))))))))
       (tiltontec.model.core/cFkids ~@children))))



(defmacro prop-param1-childless-stateless [prop fx-class fx-props mx-props]
  (let []
    `(tiltontec.flutter-mx.factory/make-fx (new tiltontec.flutter-mx.factory/FXDartWidget)
       ~fx-props
       (assoc ~mx-props
         :fx-class (quote ~fx-class)
         :fx-gen (fn [me ctx]
                   (with-flutter-ref
                     (~fx-class (tiltontec.flutter-mx.core/fx-resolve ~prop me ctx
                                (tiltontec.model.core/mget me ~prop))
                     ~@(let [kvs (for [[k# _#] (dissoc fx-props prop)]
                                   [(symbol (str "." (name k#)))
                                    `(tiltontec.flutter-mx.core/fx-resolve ~k# me ctx
                                       (tiltontec.model.core/mget me ~k#))])]
                         (apply concat kvs))))))
       nil)))

