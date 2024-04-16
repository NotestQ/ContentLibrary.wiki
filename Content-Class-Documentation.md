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

Your content value is how much `score` towards the quota your content will give if your content has a maximum `seenAmount` and for how many frames it was filmed, to a maximum of 100~ frames. Make it something reasonable as it _doesn't_ seem to be scaled depending on your quota/day.  

## Serializer and Deserializer
What they serve for _exactly_ is unknown to me as of yet. Likely just extra data you want to maintain in the process of serialization and deserialization.  

# Content Polling
Every `VideoCamera` `Update()` it will `TickPoll()` the content poller to raycast `2 * 20` times, from top left to the bottom right of the `VideoCamera`, every time the maximum y position of `20` is reached it will reset back to 0. Aditionally, every .15 seconds it will call CompletePoll() to bring the current y position to 20, raycasting it `x * 20` times and then will reset the y position

Each time it hits a `GameObject` with a `ContentProvider`, it will add its `seenAmount` by one and insert it into a dictionary. The dictionary contains the `ContentProvider` as a key and its `seenAmount` as the value  

Finally, once it is done polling, it will divide the `seenAmount` by `400` (i.e. 20*20), normalizing it on a range of `0-1` and then will add it to a `ContentEventFrame` list  
The list is then pushed to the content buffer every .15 seconds,

## Content Event ID Mapper
The Content Event ID Mapper is just a big hardcoded switch case statement, in which the `ushort ID` it is called by will return a matching Content Event of same ID. If it is unable to do so, it will throw throw an exception: "Unknown content event id: {id}"  

## Content Event Frame
To Document  

## Content Buffer
To Document  

## Score
Your quota is in fact, ironically, not a big number like `views` it is instead a small number called `score`. Not that it should be surprising.  
Every .15 seconds all content in a list that holds all the content that was seen each frame gets pushed to the `ContentBuffer`
Each content of the same type that is filmed in the same `contentStreak` will get combined, . **Misinfo, to be redone**  
   
Your content's `score` is calculated by how much camera coverage it got times its content value times how many frames it was filmed for, the frames are normalized from 100~ and beyond being the maximum on a range of 0-1.  
Specifically, the calculation is: `percentageToScreenToFactorCurve.Evaluate(seenAmount * contentEventValue) * streakCurve.Evaluate(contentCount)`

## Views
The `score` to `view` conversion works as the following:  
`GetScoreToViews(score, day)` is called, `day` is converted into `run`, in which each 3 days will constitute one more `run`  
`GetScoreToViewsFromRun(score, run)` is called, and it multiplies the `score` with the `run` being evaluated by an `AnimationCurve`  

## Likes
Likes are simply how many views ~~the clip~~ got you with the displayed message ~~being the best content filmed in the clip~~. **Misinfo, to be redone** 

## Content Evaluator
To Document  
~~Once the CD is uploaded to the TV, it will call the Content Evaluator to add to its own buffer,~~ **Misinfo? To be redone**   