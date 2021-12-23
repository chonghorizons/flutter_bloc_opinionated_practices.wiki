## The Practice

Use RepositoryProvider; bloc communicates via RepositoryProvider to get/set data

## Rationale

If blocs independently access a data provider API (like a cloud datastore / database or REST API), then one might need to implement a lot of logic to handle edge cases where multiple blocs might call the API at once. Adding a Repository layer gives a single point in the app's `\lib` where all the API logic is handled.

Furthermore, if multiple blocs use the same data, the the repository coordinates data set/get calls and can handle notifying the appropriate blocs. This is an alternative to bloc-to-bloc communication.

Even if this is not the case, hardcoding your API calls makes it hard/impossible to do widget tests. Modular code allows more fine-grained modular testing.


## Examples

https://bloclibrary.dev/#/flutterweathertutorial for using a repository with a single bloc.

https://github.com/chonghorizons/bloc/blob/patch-2/docs/fluttertodostutorial.md#data-layers for a diagram and code for using repository with 3 blocs that interact and communicate via the repository. (This might be an old version of the docs. It's currently under discussion if this will make it to the main docs online. This version might be newer: https://bloclibrary.dev/#/fluttertodostutorial

Question/Issue of trying to understand how 3 blocs interact with one repository: https://github.com/felangel/bloc/issues/3050

## Advantages
See [Rationale](#Rationale)

## Disadvantages
* More complex, extra boilerplate.
* Maybe not needed if only one bloc talks to one API and it's simple.

If you're going to write tests, then having a Repository will help modularize your code for testing. So you'll need to do something like it anyway.


## Votes

* @choghorizons recommends this 25% of the time to start, and >90% of the time: If you are just doing an MVP and not writing tests, there's no need to use a repository to start. But just know that you will need to refactor later if you want to write good tests and have it be modular. I discuss the pros and cons of Repositories in this issue comment: https://github.com/felangel/bloc/issues/3055#issuecomment-989340756


## Related
https://github.com/chonghorizons/flutter_bloc_opinionated_practices/wiki/no-direct-API-calls



