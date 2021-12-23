## The Practice

Don't use BlocConsumer unless BlocProvider and BlocListener won't work.

## Rationale
It's listed in the docs: https://pub.dev/documentation/flutter_bloc/latest/flutter_bloc/BlocConsumer-class.html

Also discussed by Rolly here: https://discord.com/channels/649708778631200778/916686467147915296/922045218583347210

## Examples
none. See rationale and link to docs. BlocConsumer is a convenience method that reduces boilerplate.

## Advantages
* Not using BlocConsumer helps the programmer be specific about whether they want a BlocProvider (build a Widget in the current widget hierarchy) or BlocListener (run some statements. The statements may generate widgets like SnackBar or do a Navigator.pop or Navigator.push.)

## Disadvantages
* None that I am aware of.

## Votes
@chonghorizons recommends this 99% of the time.