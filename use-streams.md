## The Practice
Use Streams. Don't use Fetch patterns.
AKA: use Streams in bloc, even if the the underlying API uses a fetching pattern.

## Rationale
Streams have a subscription model where the bloc gets notified. The bloc doesn't have to constantly poll the data provider to see if there are updates.

In a [todo list app](https://github.com/felangel/bloc/blob/593693be6021e35ec1df5cc59cb9381a206f5e84/docs/fluttertodostutorial.md#stream-vs-fetch), this might be true:

> [a] limitation [of fetch] is that `loadTodos` is a one-time delivery of data. `loadToDos` is not a Stream. The app must ask for updates. 
<br> This is okay if an app is for a single-user, on a single device, and not connected to the cloud. However, many modern apps allow
> - one user signed in on multiple devices at once
> - multiple users adding to the same data repository (like a group todo-list)

Note: The "fetch" vs "stream" terminology is not universal. For example, Firebase calls fetching [getting data once](https://firebase.google.com/docs/firestore/query-data/get-data) and calls subscribing [listen for realtime-updates](https://firebase.google.com/docs/firestore/query-data/listen).

## Examples

See https://github.com/felangel/bloc/blob/593693be6021e35ec1df5cc59cb9381a206f5e84/docs/fluttertodostutorial.md#stream-vs-fetch

You might also compare the older [fetch version of the tutorial](https://github.com/felangel/bloc/blob/0bc44425e4e97956260258e889c8635a7e37f16d/docs/fluttertodostutorial.md) to the updated [stream version](https://github.com/felangel/bloc/blob/593693be6021e35ec1df5cc59cb9381a206f5e84/docs/fluttertodostutorial.md#stream-vs-fetch)

## Advantages
* Streams/subscriptions are increasingly supported by database providers
* When Google [introduced the bloc pattern in 2018](https://youtu.be/RS36gBEp8OI?t=1095), it talked about sinks and streams-to-the-UI as an essential component to making your UI reactive.
  * <img src="https://koenig-media.raywenderlich.com/uploads/2020/08/04-BLoC-diagram-1.png" alt="Bloc Diagram, Sinks and Streams" width="400"/>
  * flutter_bloc doesn't force you to use sinks as the incoming data, but doing so gives the advantages listed here.
* Streams help keep things "in sync" across multiple devices/users/instances.
* People familiar with streams find them easier to debug. Less special cases to write custom logic for.
* Async might be snappier for the UI/feel of your application
* Simpler logic

> Tip! Even if your datastore API doesn't have streams/subscriptions, you can convert a fetch to a stream. See https://dart.dev/articles/libraries/creating-streams#creating-a-stream-from-scratch.

> Tip! Sometimes streams are the only reasonable answer. For example, google docs can be opened by multiple people and each person sees the live-typing of other people. This can only be reasonably done by using streams. Anything where people need to be notified of changes to state by other users will need streams at some level.

## Disadvantages
* If you are already using a fetch model, converting to stream might be time consuming.
* It is overkill if your data updates infrequently and there isn't a big issue if the data is stale. E.g. for blog posts that don't change often. One reload on app restart is probably(???) fine.
* The fetch model is more common and was maybe dominant prior to the mid-2010s. Basically, everyone learned "sync" programming first. And "async" is something they learned later. Async can also be harder to debug. Fewer programmers know it, and it is easier to do poorly and by accident.

### Mixed
* If done poorly, streams may be more expensive if you are charged per call/ per update. But fetch can also be more expensively if done poorly. For example: see the [firebase video](https://firebase.google.com/docs/firestore/pricing) on pricing.

## Votes
@chonghorizons recommends this about 70% of the time. If you app has any user-to-user interactions streams are 100% recommended. But, if the model is only interacted with by one person in the app, a stream model will work, but a fetch model is okay. Be aware that even apps that have a single user *might* have the same user on multiple devices or browser screens. If you want all instances to be in sync, use streams.

## Related
Streams work well with Repositories. See [[use-respository-provider]]