## The Practice

context.read() only within onPressed or onChanged callback to notify a bloc/cubit

## Rationale

[`context.read()`](https://pub.dev/documentation/provider/latest/provider/ReadContext.html) and `context.listen()` and `context.select()` are exposed from Provider and will work since bloc is built using Provider.

However, the "pure" bloc way of doing things is to use BlocBuilder and BlocListener as much as possible. That way you don't have to think about how Provider works too.

There are two cases where using context.read() and its cousins make sense.

## Case 1: Avoid boilerplate

with BlocBuilder:
```dart
floatingActionButton: BlocBuilder<BlocA, BlocAState>(
  builder: (context, state) {
    return Widget1(
      onPressed: () {
        doSomething(state); // where state is used.       
      }
    );
  }
)
```

with context.read():
```dart
floatingActionButton: Widget1(
      onPressed: () {
        state=context.read<BlocA>().state;
        doSomething(state); // where state is used.       
      }
)
```

So, you're skipping the boilerplate

## Case 2: control rebuilds
If you use a BlocBuilder like in Case 1, the widgets will rebuild every time a new state is emitted by the bloc. For a floating action button, this probably won't be a big deal in terms of performance.

However, some rebuilds might need to be avoided.

using context.read in the 2nd snippet of Case1, the state won't be read until the button is pressed.

For more details see:

https://github.com/felangel/bloc/blob/774d1c1733acd9a01b544b6f79813518361c0169/docs/migration.md#:~:text=user%27s%20name%20changes.-,context.read,-Even%20though%20it

Note that in the bloclibrary.dev, context.read() isn't discussed extensively.

## Examples
https://discord.com/channels/649708778631200778/649708993773699083/920905541734240286 has a very clear example and discussion of when `context.read()` is used when it isn't necessary.

https://github.com/felangel/bloc/blob/774d1c1733acd9a01b544b6f79813518361c0169/docs/migration.md#:~:text=user%27s%20name%20changes.-,context.read,-Even%20though%20it describes the finer details of context.read, context.watch, and context.listen

## Advantages
* Context.read() can easily be used incorrectly if used for display UI. For example, it doesn't update or trigger a rebuild. If you were to write a the flutter counter example using bloc (instead of StatefulWidget), if you use context.read() and not use a BlocBuilder, the counter will never update.

## Disadvantages
* Some cases require using context.read or context.watch or context.select for performance reasons.
* Some cases require using context.read or context.watch or context.select to control rebuilds.
  * Rebuilds can also be controlled using [buildWhen](https://pub.dev/documentation/flutter_bloc/latest/flutter_bloc/BlocBuilder-class.html#:~:text=on%20BlocA%27s%20state%0A%20%20%7D%0A)-,An%20optional%20buildWhen,-can%20be%20implemented)
* If you are adding/converting a large codebase from Provider to bloc, you don't have to rewrite code if you just keep your context.read, context.watch, context.select code.

## Votes
@chonghorizons recommends 90% of the time to avoid using context.read, except in onPressed and onChanged.