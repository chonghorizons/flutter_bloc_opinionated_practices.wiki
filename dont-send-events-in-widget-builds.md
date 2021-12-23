## The Practice

Don't send events to bloc in widget `build()` because they may run once or twice or unexpectedly. Only UI triggered by UI events.

## Rationale

This addresses issues of duplicate events and hard-to trace bugs.
* Stateless widgets are supposed to be pure functions of the state. This means [they can run multiple times](https://codewithandrea.com/articles/side-effects-flutter/), get disposed of when not in view, and then get rebuilt again later. They aren't meant to have side effects. This is especially true with animations.
* Stateful widgets have a life cycle and are rebuilt often.

> TIP: If you want something to run in the bloc once, put it in the bloc Constructor/Instantiation function. Not in the widget build.
> TIP: If you want to send the bloc an event when a widget rebuilds, think about the UI event that triggered it. Instead, send the bloc the event as part of the UI event. This might be described as "Trace it back to the click".
> TIP: For StatefulWidgets, move the `bloc.add(...)` to right before of after the `setState()` that triggers the rebuild, rather than putting `bloc.add(...)` in the `build()`.

See also the discussion based on a user question on the github:
https://github.com/felangel/bloc/issues/3008#issuecomment-988262821
https://github.com/felangel/bloc/issues/3008#issuecomment-989285403

## Examples
* See the errors in 


## Advantages
* Follows the general advice of [no side effects in `build()`](https://codewithandrea.com/articles/side-effects-flutter/)
* Easier to debug and maintain.
* Avoids some infinite loops.
* Easier to test.

## Disadvantages
* There might be some (rare) edge cases where the order of events matter precisely. There are other ways to handle making sure events happen in the right order. I think this is related to [bloc_concurrency](https://pub.dev/packages/bloc_concurrency).


## Votes
@chonghorizons follows this 100% of the time.


