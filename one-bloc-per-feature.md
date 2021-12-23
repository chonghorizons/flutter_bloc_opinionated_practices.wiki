## The Practice

Use one bloc per feature in your app/webpage/project

## Rationale

Do this to keep your code very modular.
Blocs aren't just for state management.

It's tempting to have one bloc capture all the state for many features. This can make it hard to debug and maintain.

> Tip: If you have 3 or fewer highly-related features on a model, you might use one bloc for all 3. But, if you have 20 different features for a model, each having 5-10 different events, that bloc will get very large and hard to maintain.

> Tip: If blocs need to share some common state, consider using a common [RepositoryProvider](use-respository-provider)

## Examples
See how the flutter_todos example uses separate blocs for:
1. List view + filtering
2. Edit todos
3. Stats page
4. Navigation

This is [discussed here](https://github.com/felangel/bloc/blob/593693be6021e35ec1df5cc59cb9381a206f5e84/docs/fluttertodostutorial.md#widget-tree).

TODO: Add a simple example of before and after code. Before is a bloc with multiple features. After is split up into multiple blocs.

## Advantages

* Code is more modular
* A large team can each work on their individual feature bloc, rather than possible breaking changes to a multi-feature bloc. (@chonghorizons)
* Easier to write tests for small blocs.
* Easier to debug.
* Also, see rationale.

## Disadvantages

* Doesn't work easily if blocs need to share state or communicate with one another.
* Added complexity of using RepositoryProvider if there are multiple blocs that share state.
* Some people have said "feature" is too ambiguous/subjective. They suggest "one bloc per page". A page might have multiple features.

## Votes

- @chonghorizons recommends >90% of the time.
- @exampleuser doesn't recommend, because XYZ.
- search the discord for "one feature per bloc". For example: https://imgur.com/a/5pK1FLl

