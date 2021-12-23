## The Practice

context.read() only within onPressed or onChanged callback to notify a bloc/cubit

## Rationale

`context.read()` and `context.listen()` and `context.watch()` are from Provider and will work since bloc is built using Provider.

However, the bloc way of doing things is to use BlocBuilder and BlocListener as much as possible.

There are two cases where using context.read() and its cousins make sense.

## Case 1: Avoid boilerplate

floation
## Case 2:


https://github.com/felangel/bloc/blob/774d1c1733acd9a01b544b6f79813518361c0169/docs/migration.md#:~:text=user%27s%20name%20changes.-,context.read,-Even%20though%20it

## Examples
https://discord.com/channels/649708778631200778/649708993773699083/920905541734240286 has a very clear example and discussion of when `context.read()` is used when it isn't necessary.

https://github.com/felangel/bloc/blob/774d1c1733acd9a01b544b6f79813518361c0169/docs/migration.md#:~:text=user%27s%20name%20changes.-,context.read,-Even%20though%20it describes the finer details of context.read, context.watch, and context.listen

## Advantages
## Disadvantages

## Votes
@chonghorizons recommends 90% of the time.