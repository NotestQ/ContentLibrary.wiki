# Main
These are the main things the script does, very likely what you're here for such as automatic ID assignment, syncing and handling  

## AssignEvent
Your `ContentEvent`s should have an empty, void constructor, that is needed both for this library and the base game. No method will be called on the constructed `ContentEvent`, be it by the base game or by the library.  
At your plugin's awake, you _need_ to assign each of your `ContentEvent`s through the library, otherwise they won't be registered and thus will not be able to use the library's ID management.  
Example:  
```csharp
private void Awake()
{
    ContentHandler.AssignEvent(new MyContentEvent());
}
```

## GetEventID
On your `ContentEvent`'s `GetID()` method you need to return `GetEventID(NameOfYourContentEvent)`, which will handle getting your event's automatically assigned ID for you.  
Example:  
```csharp
public override ushort GetID()
{
    return ContentHandler.GetEventID(nameof(MyContentEvent));
}
```

## GetPlayerWithCamera
Returns a `Photon.Realtime.Player` if a player holding a camera is found, useful if you want to poll and replicate `ContentProvider`s yourself.
Example:  
```csharp
private static void HandleEvent(string eventType)
{
    var player = ContentHandler.GetPlayerWithCamera();
    if (player == null) return;

    var componentInParent = new MyContentProvider(eventType);
    // "400" is the screen coverage, a number that gets divided by 400 making it go from a range of 0-1 and dictates how much a provider is on the screen
    ContentPolling.contentProviders.Add(componentInParent, 400);

    if (player.IsLocal) return;

    CSteamID steamID;
    bool idSuccess = SteamAvatarHandler.TryGetSteamIDForPlayer(player, out steamID);
    if (idSuccess == false) return;

    MyceliumNetwork.RPCTarget(modId, methodName, steamID, reliable, eventType)
}

[CustomRPC]
private static void RPCHandleEvent(string eventType)
{
    var componentInParent = new MyContentProvider(eventType);
    ContentPolling.contentProviders.Add(componentInParent, 400);
}
```

## ManualPoll
Polls to the `ContentPolling.contentEvents` list manually making it easier to add the same event multiple times.
Exists because the amount of content events in the list [matters](https://github.com/NotestQ/ContentLibrary/wiki/Content-Class-Documentation#streaks-and-pushframe), with at least 100 (representing 100 frames) to get the [full score](https://github.com/NotestQ/ContentLibrary/wiki/Content-Class-Documentation#score).

Examples:

```csharp
private void Method()
{
    ContentProvider MyContentProvider = new MyContentProvider()
    ContentHandler.ManualPoll(MyContentProvider, 1f, 1);
}
``` 
or
```csharp
private void Method()
{
    ContentProvider MyContentProvider = new MyContentProvider()
    ContentHandler.ManualPoll(MyContentProvider, 400, 1);
}
```

# Extras
These are extras, helpers if you ever need them or don't want to write your own  

## AssignProvider
Some if not all extra features need your provider to be assigned, making your `ContentProvider`s need an empty constructor, something that the base game doesn't need. No method will be called on the constructed `ContentProvider`  
At your plugin's awake, you need to assign each of your `ContentProvider`s through the library if you wish to use the extra features.    
Example:  
```csharp
private void Awake()
{
    ContentHandler.AssignProvider(new MyContentProvider());
}
```

## PollAndReplicateProvider
Polls a provider and replicates it with the given parameters to the player holding the camera for you. Makes heavy usage of the `Activator` and writes your arguments to a buffer so it can go through the RPC. _This CAN be done better if you do it yourself_ as you'd know exactly what arguments you want to pass to your provider!  

```csharp
private void HandleEvent(string eventType)
{
    // "400" is the screen coverage, a number that gets divided by 400 making it go from a range of 0-1 and dictates how much a provider is on the screen
    // "100" represents how many times we want to poll the provider, 100 for maximum score in the frame count department
    ContentHandler.PollAndReplicateProvider(new MyContentProvider(), 400, 100, eventType);
}
```

## GetContentProviderFromName
Returns a `ContentProvider` from their class name.  
Example:  

```csharp
private void PollProvider(string contentProviderName)
{
    ContentProvider contentProvider = ContentHandler.GetContentProviderFromName(contentProviderName);
    var componentInParent = (ContentProvider)Activator.CreateInstance(contentProvider.GetType());
    ContentPolling.contentProviders.Add(componentInParent, 1);
}
```