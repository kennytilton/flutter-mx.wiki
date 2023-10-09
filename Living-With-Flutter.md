Random Flutter war stories and how they were survived.

## "Just Use `cF`"&trade;

Anyone who caught my London presentation may recall an emphasis on granularity, specifically me calling out the Web/MX option to give the color property of the style attribute is own rule. The "win" is partly efficiency, partly making apps easy to build/debug. Always nice.

Well, over the weekend I happened to explore generating more wrappers for the Flutter API, and decided to change things like m/TextStyle to fx/text-style. That went fine but was a yawn without any rules on individual style properties. Then I remembered all my bragging on granularity:
```
(column {:mainAxisAlignment m/MainAxisAlignment.center}
  (text
    {:style (cF (fx/text-style
                  ;; !!!!!!!!! some silly rules demo-ing granularity... !!!!!!!!!!!!
                  {:color    (cF (if (even? (mget (fm* :counter) :value))
                                   m/Colors.red m/Colors.black))
                   :fontSize (cF (+ 24.0 (* 1.0 (mget (fm* :counter) :value))))}))}
    "The button push count is now:")
  (text
    {:style (fx/in-my-context [me ctx]
              (-> (m/Theme.of ctx) .-textTheme .-displayLarge))}
    {:name  :counter
     :value (cI 0)}
    (str (mget me :value))))
```
Sadly, in a world dominated by ReactJS "setState" granularity, we do not get the efficiency win -- the whole text widget gets rebuilt, whereas in HTML we can do targeted setProperty -- but the ability to decompose the app code into manageable bites is still nice.

Speaking of setState, if the (fx/text-style..) is not wrapped in a cF formula, the style thinks it is modifying the column. Normally this does not happen because the DOM is just a tree, and MX macrology always wraps children in cF. I explored making the cF optional, but the MX auto-construction relies heavily on widget instantiation being silently deferred, and cFs are deferred.

The funny thing is that, without the cF there was no stateful widget above the text-style, so f/mx could not find a place to setState and no updates occurred! Adding an explicit stateful-builder wrapper around the text sufficed, but feels noisier/heavier. 

Opinions welcome, but it strikes me as an easier D/X to remember "always build reactive structure in formulas" vs. "if sth is not being refreshed, then try wrapping it in stateful-builder". tbh, even in Web/MX I never did dynamic/reactive outside a formula. And Dart veterans may even be more comfortable with "always wrap dynamic widgets in stateful-builder"!

Another fun note. f/mx 2.0 no longer blindly allocates State on every widget. Yay. Instead, it looks at the f/mx proxy at build time to decide if a widget will need a setState to support dynamism and hence should build statefully. Wrapping the text-style in cF was necessary not just so it could see it was modifying the text, but also so the text got built with state so there would be sth to setState.

Final (?) fun note. I was playing with the famous Counter demo, which is so simple that there was nothing above the text-style that was stateful, so I could "see" the bug: only the counter updated. Had there been a stateful widget higher, the setState would be of an unnecessarily high widget, causing excessive rebuilding. The text would have rebuilt along with the excess, so this bug would not have been visible without profiling.

## Re-populated component not redrawn
_Problem:_ Tracing shows, for example, the children of a `grid-view+count` being rebuilt, but the screen only refreshes occasionally.

_Analysis:_ Tracing also shows `setState` being called automagically by `f/mx`, but Flutter, during its re-render, will blindly re-use an old widget _unless_ we use `key`s to dissuade it.

_Solution:_ Just add a `:key` to pass through to Flutter. In this case, if we see the same `File` object we are OK with the widget being re-used.
```
(fx/grid-view+count
   {:crossAxisCount 4}
   (mapv (fn [image-file]
            (fx/hero {:tag "imageHero"
                      :key (m/ValueKey image-file)} ;; <----- prevent re-use unless the path is the same
              (m/Image.file image-file
                    .width 240 .height 256
                    .fit m/BoxFit.cover)))
      (mget (fasc :scaffo) :image-files)))
```

## New package needs higher Mac OS X version
_Problem:_ We `flutter pub add flutter_tts`. A build for iOS works fine. A build for `macos` error says flutter_tts needs a higher version and fails. Sadly, at this writing it does not say what is the current version nor even the version needed.

_Solution:_
* Check pub.dev for [flutter_tts](https://pub.dev/packages/flutter_tts). Scroll down to a Mac OS X entry. Note that it says `10.15`.
* Edit `macos/PodFile` and change the first line to say `platform :osx, '10.15'`; and
* open `Runner.xcodeproj` in XCode. On the left select the top `Runner` entry and above that the `Project navigator` icon on the left, a folder icon. In the panel to the right, select the "General" tab. Find the "Minimum Deployments" section and open if necessary to see the "macOS" dropdown. Select `10.15` and exit XCode. 

A `macos` build should now succeed.

## `macos` builds start throwing odd errors
_Problem:_ After fiddling with the contents of `macos`, builds start failing and we cannot get back.

_Solution:_
* `cd` into the project directory
* `rm -rf macos`
* `clj -M:cljd init` This will recreate `macos` (but see next bullet). Do _not_ use `flutter create --platforms=macos .` for this; `cljd init` makes adjustments needed by CLJD;
* if the above fails, try zapping the `ios` directory as well; and
* if we have bumped the "osx" version as per the above, repeat those steps; `cljd init` defaults to 10.14 at this writing.

## Life with Dart lib breaking changes
_Problem:_ The app was refusing to build because sth somewhere was hitting a File function with the wrong number of parameters.

_Info:_ The app was building with File 3.1.4, which was current. So some dependency was counting on 3.1.2

_Failed solution:_ Manually check and upgrade all direct dependencies. This failed because `pubspec.lock` still listed File 3.1.2.

_Solution:_
* run `dart pub outdated` just to see what will happen in the next step; then
* run `dart pub upgrade` to upgrade dependencies. This takes care of pubspec.lock.

## Eliminating pointer responsiveness on display only TeXViewInkWell
_Problem:_ Tapping a TeXViewDocument meant for display only caused an error on the onTap function being null.

_Inadequate solution:_ Specify a dummy NOP: `.onTap (fn [^String id])`. This eliminates the error, but when we tap the TeXViewDocument we still get a ripple effect. We can also specify `.rippleEffect false`, but there is a better way to handle the whole situation.

_Failed solution:_ Wrap the inkwell in an IgnorePointer widget. This fails because IgnorePointer accepts only a Widget as a child, and TexViewInkWell is not a Widget.

_Solution:_ Wrap the outer TeXView, a Widget, in IgnorePointer.
```
(w/IgnorePointer
  .ignoring true
  .child
  (tk/TeXView
    .child (tk/TeXViewColumn
             .children
             [(tk/TeXViewInkWell
   ...etc...
```
_Other:_ IgnorePointer had not yet been wrapped by `f/mx`. Above we just used the Dart widget directly, which can be done because everything below it was also native Dart. But we also took a moment to add to the `f/mx` wrappings. We checked the [Flutter IgnorePointer doc](https://api.flutter.dev/flutter/widgets/IgnorePointer-class.html), saw there was one optional child, and went with:
```
(deftag tiltontec.flutter-mx.factory/k1-child-stateless ignore-pointer m/IgnorePointer)
(deftag tiltontec.flutter-mx.factory/k1-child-stateless absorb-pointer m/AbsorbPointer)
```
"Ignore" completely ignores pointer events, letting them percolate up the view hierarchy; "Absorb" ignores except to consume the event so no one else sees it.