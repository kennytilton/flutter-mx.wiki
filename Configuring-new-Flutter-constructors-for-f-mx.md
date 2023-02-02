## Motivation
Matrix code has always involved simple trees of models. This in turn makes coding simpler, with nesting alone expressing trees. HTML and many UI libraries work the same.

Not Flutter. As a full-blown OO library, it simply produced different structures for different widgets, where HTML adopted all-children-all-the-time. Furthermore, with Dart a strongly typed language, it was not an option to use :children for widgets with only one child. :children expects a collection.

As I cooked up the Flutter/MX wrappers for Flutter widgets, I did what I could to recreate the HTML consistency. 

## How I make a new wrapper
First, find the Flutter constructor in the reference.

Next, is it stateful?

Next, does it take :child or :children?

Next, is there some attribute that would be a child in HTML, such as the content of a text widget?

The answers to these questions guide my choice of existing wrappers, and may even force the creation of new wrappers. Ping me any time you need any help here, ideally with an existing Dart/Flutter or CLJD/Flutter example to replicate.

## Existing wrappers
to be continued