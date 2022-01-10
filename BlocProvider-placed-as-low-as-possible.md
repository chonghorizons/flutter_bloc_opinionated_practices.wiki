## The Practice
BlocProvider placed as low as possible in the widget tree.
AKA: Put blocs as low as possible.
AKA: Don't put BlocProvider at the top of your app.


## Rationale

`BlocProvider` placement should consider 3 things:
1. BlocProvider must be placed above anything that uses the bloc.
2. It's a widget. Remember widgets build and may rebuild. If BlocProvider rebuilds, it will generate a new instance of the Bloc!
> Tip: Rebuilding can be tricky/nuanced. If you don't want to read the docs on when build is called (which differs for [Stateful](https://api.flutter.dev/flutter/widgets/State/build.html) and [Stateless](https://api.flutter.dev/flutter/widgets/StatelessWidget/build.html) Widgets), log our build events and get a feel for when important widgets get built or rebuilt.
3. Sometimes you will want multiple bloc instances (like, multiple posts on a message board. One PostBloc per post.). Sometimes you won't.

### One instance of a bloc
If your app only has one instance of the bloc:
* It can go right at the top, e.g. above MaterialApp. (not recommended)
* It will be above all widgets that use the bloc.
* It won't rebuild. It won't dispose.

> TIP: If your bloc is very resource-intensive, then you might want to create it and dispose of it efficiently. NOTE: you might need to use the [lazy](https://stackoverflow.com/questions/66124516/what-is-the-impact-of-the-lazy-flag-in-blocprovider) option.
> TIP: If your bloc is at the top, its loading might slow app startup.

Better practice:
* Put the BlocProvider as low as it can go.

### Multiple instances of a bloc
* It can't go right at the top, because you have multiple blocs.
* It will probably go in some list, e.g. a ListView. Each item might have its own bloc.
* It will be built when it is used.


## Examples
See the widget tree for the flutter todos example, discussed here: https://github.com/felangel/bloc/blob/593693be6021e35ec1df5cc59cb9381a206f5e84/docs/fluttertodostutorial.md#widget-tree

NEEDED: Example of multiple instances of the same bloc.

## Advantages
* If you add features and need multiple instances of the same bloc, then you can't have BlocProvider at the top.
* Otherwise, the advantages of this are mainly that you, the programmer, better understand when you need BlocProvider and where to put it in your widget tree.
* Sometimes you can't put BlocProviders at the top. 
  * Putting BlocProviders at the very top can lead to a programmer-laziness. Taking a little bit of time to think about how low it can go can help you better understand your widget hierarchy.
* There may be some performance advantages to putting BlocProvider lower, but these are pretty minimal and can probably be addressed by using the `lazy:false` option.

## Disadvantages
* You have to think more carefully about how low BlocProvider can go.

## Votes
* @chonghorizons recommends this 50% of the time. When you are starting, it can be fine to put your BlocProvider at the top. You can always refactor later to move it as low as it can go.
* VGV has a style guide that says to put blocs as low as possible except `Navigation/Routing` and `auth` and `blocs that feed state related to the root widget`. See list item #4 here: https://github.com/felangel/bloc/pull/2859#issuecomment-1004018783

## Related
[[blocbuilders-as-low-as-possible]]