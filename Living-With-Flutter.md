Random Flutter war stories and how they were survived.

## Life with Dart lib breaking changes
_Problem:_ The app was refusing to build because sth somewhere was hitting a File function with the wrong number of parameters.

_Info:_ The app was building with File 3.1.4, which was current. So some dependency was counting on 3.1.2

_Failed solution:_ Manually check and upgrade all direct dependencies. This failed because `pubspec.lock` still listed File 3.1.2.

_Solution:_
* run `dart pub outdated` just to see what will happen next; and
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