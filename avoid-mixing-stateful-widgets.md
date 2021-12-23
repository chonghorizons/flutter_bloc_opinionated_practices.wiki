## The Practice

Avoid mixing stateful widgets with bloc

## Rationale

Bloc can manage state so that directly creating a StatefulWidget is usually unnecessary.

In particular, if you are used to having a TextEditingController, you can use a Bloc instead of a text editing controller. See [this example](https://github.com/felangel/bloc/blob/593693be6021e35ec1df5cc59cb9381a206f5e84/docs/fluttertodostutorial.md#edittodopage).

NOTE: This is probably too strict if you are adding bloc to an existing large codebase. But, if you are starting a new codebase, this is a pattern that can be helpful.

## Examples

The flutter todos example ([v8](https://github.com/felangel/bloc/blob/docs/flutter-todos-v8.0.0/docs/fluttertodostutorial.md)) avoids the use of StatefulWidgets completely.


Note: Older versions did use StatefulWidgets. But they were removed.
<details><summary>details
</summary>
[older alternate version](https://github.com/felangel/bloc/blob/21a646365a6fb861c579a9fa8b406b3083e40ac8/examples/flutter_firestore_todos/lib/screens/add_edit_screen.dart)

```dart

class AddEditScreen extends StatefulWidget { // This is the older version
  final bool isEditing;
  final OnSaveCallback onSave;
  final Todo todo;

  AddEditScreen({
    Key key,
    @required this.onSave,
    @required this.isEditing,
    this.todo,
  }) : super(key: key ?? ArchSampleKeys.addTodoScreen);
```

</details>


## Advantages
* Blocs are based on ~~StatefulWidget~~ Provider and have helpful methods dealing with the widget ~~lifecycle~~ build and rebuild process. Provider doesn't use StatefulWidgets, instead using [a pattern similar to InheritedWidget](https://github.com/rrousselGit/provider/blob/85305b97f712e5ecb6f635885d6e049cbae45b74/README.md#:~:text=A%20wrapper%20around%20InheritedWidget%20to%20make%20them%20easier%20to%20use%20and%20more%20reusable.) where props are passed down.
* Using blocs, you bypass all the issues of StatefulWidgets. But you also bypass the benefits of Stateful Widgets.
  * Bloc, Provider, and [InheritedWidgets](https://api.flutter.dev/flutter/widgets/InheritedWidget-class.html) all share simpler ~~lifecycles~~ build and rebuild processes and approach to state.
* If you mix blocs and StatefulWidgets, it's easier to get confused or have things that are hard to debug.
  * See https://github.com/felangel/bloc/issues/3008#issuecomment-989285403
  * See https://github.com/felangel/bloc/issues/2938#issuecomment-993019163

## Disadvantages
* Sometimes it may be unavoidable or advantageous to use a StatefulWidget. For example, I'm not aware of blocs being used for `Animations` and controlling tickers.
* Even without stateful widgets, rebuilding behavior can be tricky. Using const isn't a guarantee that widgets won't rebuild. See https://stackoverflow.com/a/56666801/233382
* It you're already familiar with StatefulWidgets, that will be easier for you to use.

## Votes
@chonghorizons recommends this 80-95% of the time. Sticking with one state management makes it easier.


