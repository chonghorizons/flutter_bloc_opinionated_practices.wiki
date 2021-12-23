Each BlocListener will run exactly one time every time the state changes. (Via a bloc `Emitter.emit()` call).

So, if you have a BlocListener for every page, then it will fire many times.

Specifically, if you Navigator stack is like this

Home -> Page 1 -> Page 2 -> Page 3

If you put a blocListener on all 4 of these pages, it will run 4 times for each state change.

See this long-drawn out discussion at https://github.com/felangel/bloc/issues/2938

Possible Fixes:
* One have one blocListener only for the home page.
* Implement logic where only the top-level page listens, using [BlocListener's `listenWhen` property](https://bloclibrary.dev/#/flutterbloccoreconcepts?id=bloclistener).
