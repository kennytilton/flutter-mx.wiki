This war story was a no-brainer. Once I understood it. Until then I was a wreck.

### Background
I do not always worry about rebuilding _all_ the widgets under a container when really I just need to add or remove one. In TodoMVC, we would only have a few during testing, so just rebuild, I think.

Mind you, MX _does_ have an API for that, which btw goes further than just having a `:key` on each item, but that means I cannot just throw in a key and be done. So I tend to be lazy and not do that, and with TodoMVC I did exactly that.

### Bug Manifestation
After adding a new todo, all existing todo view widgets misbehaved a couple of ways. For one, they did not respond to double-clicks, although I could see the event was being caught and addressed partially. Quite a few debugging diagnostics got added trying to see what was going wrong.

### Sleuthing
The misbehavior made me wonder if I was looking at Flutter items not aligned with the f/mx items. Like, is this todo view the todo view I think it is? Possibly the Flutter Text was not aligned with the `f/mx` text proxy?

I realized I did not remember how, or if, I told Flutter when it could forget a Flutter widget. Examining the Flutter lifecycle doc, I saw that that was something Flutter determined on its own. And they mentioned the keys on items.

I checked the todo list items:
```
:key (m/ValueKey. (td-stg-id todo))
```
Uh-oh. The `SharedPreference` key for a to-do is a GUID, and never changes. So I was making a new proxy each time, but telling Flutter it could keep the same Flutter object.

### Confirmation
Just to confirm the hunch, I changed to `:key (m/UniqueKey.)` and the app started working.

### Fix

Use the existing MX mechanism to re-use a proxy widget if possible when building a list. 

Deets when it works.

