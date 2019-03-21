Events are useful for messages you want to send to either a player or the server, that expects no response. This could be things like the player's inventory updating, the player unlocking an achievement and so forth.

# Overview
rbx-net has two main event classes:

* **ServerEvent** (`NetServerEvent`)
  - This class handles events from the server.
* **ClientEvent** (`NetClientEvent`)
  - This class handles events from the client. (the player)

There are also other secondary event classes: 
* `ServerThrottledEvent`, `ServerThrottledFunction` which are covered in [Throttling](https://github.com/roblox-aurora/rbx-net/wiki/Throttling) 
* `GlobalEvent` and `GlobalServerEvent` which are covered in [Global Events](https://github.com/roblox-aurora/rbx-net/wiki/Global-Events)


## ServerEvent
### Creating a ServerEvent
You can create a server event with the following
#### Procedural
```ts
const yourEventName = Net.CreateEvent("YourEventName");
```
#### Object-Oriented
```ts
const yourEventName = new Net.ServerEvent("YourEventName");
```
#### Asynchronously
```ts
Net.GetServerEventAsync("YourEventName").then(event => {
    // ... Do stuff with 'event'
});
```

### Hooking up the server to listen
Now that we've created a server event, we want to be able to listen out for any messages sent by the client. (player)

That can be achieved with the `Connect` method.

```ts
const yourEventName = Net.CreateEvent("YourEventName");
yourEventName.Connect((player: Player, ...args: Array<unknown>) => {
    // ... handle messages received here
});
```

### Sending events to the client (player)
```ts
// assuming we're still using yourEventName as the Event

// This would send "Hello, World!" to the "YourEventName" remote.
yourEventName.SendToPlayer(game.Players.Player1, "Hello, World!");

// You can also send to all players
yourEventName.SendToAllPlayers("Hello, World!");

// or send to specific players
yourEventName.SendToPlayers([game.Players.Player1, game.Players.Player3], "Hello, World!");
```

## ClientEvent
_An event must first be created on the server using `ServerEvent`, or it will error. If you don't want it to error, use the asynchronous method of getting the event._

### Getting a ClientEvent
You can create a client event with the following
#### Asynchronously (Recommended)
```ts
const yourEventName = Net.WaitForClientEventAsync("YourEventName").then(event => {
    // ... connect to the event here, fire the event, etc.
});
```
#### Object-Oriented
_This will error if the event does not exist on the server!_
```ts
const yourEventName = new Net.ClientEvent("YourEventName");
```


### Hooking up the client to listen
Just like the server event, we can also connect on the client to listen to any messages sent by the server.
That can be achieved with the `Connect` method.

```ts
Net.WaitForClientEventAsync("YourEventName").then(event => {
    event.Connect((...args: Array<unknown>) => {
        // ... do things with the recieved events.
    });
});
```

### Sending events to the server
```ts
// assuming we're still using yourEventName as the Event

// This would send "Hello, World!" to the "YourEventName" remote, to the server.
yourEventName.SendToServer("Hello, World!");
```