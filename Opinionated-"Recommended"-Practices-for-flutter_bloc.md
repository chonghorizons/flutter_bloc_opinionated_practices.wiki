## Context
This relates to the flutter_bloc package on https://bloclibrary.dev/#/ and at pub.dev at https://pub.dev/packages/flutter_bloc.

flutter_bloc is [very flexible by design](#Flexible). You don't have to do things a certain way.

But, if you are new to flutter_bloc, then it might help to read some opinionated practices (AKA guidelines). More importantly, understand the "why". Then, when you know the reason for the guidelines, you can break the rules.

Most of these rules link to questions/mistakes I or we have seen in the discord channel or the issues in the bloc github site.

## Rules / Guidelines
So here are some "rules" / opinionated-practices / guidelines:

* [one bloc per feature](one-bloc-per-feature)
* [blocProvider placed as low in the widget tree as possible.](blocProvider-placed-as-low-as-possible)
* [don't send events to bloc in widget builds because they may run once or twice or unexpectedly. Send events on UI-triggered interactions.](dont-send-events-in-widget-builds)
* [don't use BlocConsumer unless BlocProvider and BlocListener won't work.](avoid-blocconsumer)
* [use Streams in bloc, even if the the underlying API uses a fetching pattern.](use-streams)
* [Avoid mixing StatefulWidgets and bloc because of unexpected behavior.](avoid-mixing-stateful-widgets)
* [use RepositoryProvider; bloc communicates via  RepositoryProvider to get/set data](use-repository-provider)
* [bloc never directly calls data layer API (e.g. database)](no-direct-API-calls)
* [BlocBuilders should be as low as possible.](blocbuilders-as-low-as-possible)
* [[context.read only within onPressed or onChanged callback to notify a bloc/cubit]]

## Gotchas
* [[Navigation runs multiple times in BlocListener]]



## Flexible

Felix Angelov [wrote](https://discord.com/channels/649708778631200778/916686467147915296/923261567380897834) on the Discord channel:
> The trick is most of the items you listed (especially those related to architectural decisions) are just recommendations. There isn't one "right" way when it comes to structuring your application architecture imo. <br>
> My goal with the documentation was to educate developers on the tool and provide them the information to make their own informed decisions when it comes to building applications. <br>
> I definitely agree there's lots of room for improvement but I don't think we'd want to tell developers they have to do things a certain way in many cases.
