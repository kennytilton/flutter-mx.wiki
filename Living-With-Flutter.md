Random Flutter war stories and how they were survived.

## Re-populated component not redrawn
_Problem:_ Tracing shows, for example, the children of a `grid-view+count` being rebuilt, but the screen only refreshes occasionally.

_Analysis:_ Tracing also shows `setState` being called automagically by `f/mx`, but Flutter, during its re-render, will blindly re-use an old widget _unless_ we use `keys` to dissuade it.

_Solution:_ Just add a `:key` to pass through to Flutter. In this case, if we see the same `File` object we are OK with the widget being re-used.
```
(fx/grid-view+count
   {:crossAxisCount 4}
   (mapv (fn [image-file]
            (fx/hero {:tag "imageHero"
                      :key (m/ValueKey (.-path image-file))} ;; <----- prevent re-use unless the path is the same
              (m/Image.file image-file
                    .width 240 .height 256
                    .fit m/BoxFit.cover)))
      (mget (fasc :scaffo) :image-files)))
```

## New package needs higher Mac OS X version
_Problem:_ We `flutter pub add flutter_tts`. A build for iOS works fine. A build for `macos` error says fluuter_tts needs a higher version and fails. Sadly, at this writing it does not say what is the current version nor even the version needed.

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