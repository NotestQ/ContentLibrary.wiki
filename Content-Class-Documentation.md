# Content Provider
Content Provides don't need an empty constructor, but for all intents and purposes of this library they are needed if extra features are wanted. They will never have any of their methods called.  

When a Content Provider's `GetContent` is called the arguments passed to it are:  
A `ContentEventFrame List` you must add a new `ContentEventFrame` containing `ContentEvent`, `seenAmount`, `camera` and `time`  
The `seenAmount` which represents the amount of coverage the `ContentProvider` got by the camera, 0 being the lowest and 1 the highest  
The `camera` used to poll the `ContentProvider`  
And the `time` in the _video_ the content was polled  

As far as I'm aware, only the player holding the camera can or needs to poll `ContentProviders`, which will be serialized, sent to other players and then deserialized.  

# Content Event
Every Content Event needs an empty constructor that will be called by the Content Event ID Mapper. They will never have any of their methods called when done so.  

Content Event's IDs are `ushort`s, IDs `1000 ~ 1040` are used by the base game, IDs `0 ~ 999` are skipped (or reserved?) for an unknown reason to me, thus I suggest leaving IDs `0 ~ 1999` free for the base game  
A content event's ID needs to be prefixed to the Content Event ID Mapper, otherwise once the CD is uploaded, an error modal will be shown.  

Your content value is how much `score` towards the quota your content will give if your content has a maximum `seenAmount`. Make it something reasonable as it _doesn't_ seem to be scaled depending on your quota/day. **Does not cover the calculation of score fully as it is not only camera coverage, to be redone**  

## Score
Your quota is in fact, ironically, not a big number like `views` it is instead a small number called `score`. Not that it should be surprising.  
Each content that is filmed ~~_in the same clip_~~ will get combined, ~~the best one will display the comment~~. **Misinfo, to be redone**   
Your content's `score` is calculated by how much camera coverage it got times its content value. **Does not cover the calculation of score fully as it is not only camera coverage, to be redone**  

## Views
The `score` to `view` conversion works as the following:  
`GetScoreToViews(score, day)` is called, `day` is converted into `run`, in which each 3 days will constitute one more `run`  
`GetScoreToViewsFromRun(score, run)` is called, and it multiplies the `score` with the `run` being evaluated by an `AnimationCurve`  

## Likes
Likes are simply how many views ~~the clip~~ got you with the displayed message ~~being the best content filmed in the clip~~. **Misinfo, to be redone**   

## Serializer and Deserializer
What they serve for _exactly_ is unknown to me as of yet. Likely just extra data you want to maintain in the process of serialization and deserialization.  

# Content Polling
Every `VideoCamera` Update() it will tick the content poller to raycast `20 * 20` times, from top left to the bottom right of the `VideoCamera` **Does not cover polling fully and accuratelly, to be redone.**  

Each time it hits a `GameObject` with a `ContentProvider`, it will add its `seenAmount` by one and insert it into a dictionary. The dictionary contains the `ContentProvider` as a key and its `seenAmount` as the value  

Finally, once it is done polling, it will divide the `seenAmount` by `400` (i.e. 20*20), normalizing it on a range of `0-1`  

## Content Event ID Mapper
The Content Event ID Mapper is just a big hardcoded switch case statement, in which the `ushort ID` it is called by will return a matching Content Event of same ID. If it is unable to do so, it will throw throw an exception: "Unknown content event id: {id}"  

## Content Event Frame
To Document  

## Content Buffer
To Document  

## Content Evaluator
To Document  
~~Once the CD is uploaded to the TV, it will call the Content Evaluator to add to its own buffer,~~ **Misinfo? To be redone**   