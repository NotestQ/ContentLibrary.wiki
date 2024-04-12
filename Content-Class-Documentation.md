# Content Provider
Content Provides don't need an empty constructor, but for all intents and purposes of this library they are needed if extra features are wanted. They will never have any of their methods called.

When a Content Provider's `GetContent` is called the arguments passed to it are:
A `ContentEventFrame List` you must add a new `ContentEventFrame` containing `ContentEvent`, `seenAmount`, `camera` and `time`
The "`seenTime`" which represents the amount of coverage the `ContentProvider` got by the camera, 0 being the lowest and 1 the highest
The `camera` used to poll the `ContentProvider`
And the `time` in the _video_ the content was polled

As far as I'm aware, only the player holding the camera can or needs to poll `ContentProviders`, which will be serialized, sent to other players and then deserialized.

# Content Event
Every Content Event needs an empty constructor that will be called by the Content Event ID Mapper. They will never have any of their methods called when done so.

Content Event's IDs are `ushort`s, IDs `1000 ~ 1040` are used by the base game, IDs `0 ~ 999` are skipped (or reserved?) for an unknown reason to me, thus I suggest leaving IDs `0 ~ 1999` free for the base game
A content event's ID needs to be prefixed to the Content Event ID Mapper, otherwise once the CD is uploaded, an error modal will be shown.

It is unknown to me as of yet exactly how a content's value comes into play with `seenTime` and other variables. Make it something reasonable like 50f, or not and go all out with 1000f, feel free to experiment and remember to help document results!

## Serializer and Deserializer
What they serve for _exactly_ is unknown to me as of yet. Likely just extra data you want to maintain in the process of serialization and deserialization

## Likes
As of yet, it is not known to me exactly how likes are calculated.

## Views
As of yet, it is not known to me exactly how views are calculated.

# Content Polling
Every `VideoCamera` Update() it will tick the content poller to raycast `20 * 20` times, from top left to the bottom right of the `VideoCamera`  

Each time it hits a `GameObject` with a `ContentProvider`, it will add its `seenTime` by one and insert it into a dictionary. The dictionary contains the `ContentProvider` as a key and its `seenTime` as the value  

Finally, once it is done polling, it will divide the `seenTime` by `400` (i.e. 20*20), normalizing it on a range of `0-1`

## Content Event Frame
To Document

## Score
As of yet, it is not known to me exactly how score is calculated.

## Content Buffer
To Document

## Content Evaluator
To Document
Once the CD is uploaded to the TV, it will call the Content Evaluator to add to its own buffer,

## Content Event ID Mapper
The Content Event ID Mapper is just a big hardcoded switch case statement, in which the `ushort ID` it is called by will return a matching Content Event of same ID. If it is unable to do so, it will throw throw an exception: "Unknown content event id: {id}"
