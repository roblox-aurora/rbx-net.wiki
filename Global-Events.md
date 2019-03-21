_Global Events are the rbx-net adaptation of [MessagingService](https://developer.roblox.com/api-reference/class/MessagingService)_

_Global Events are currently for Beta users only - see [the official post](https://devforum.roblox.com/t/messagingservice-beta-release/254462)_

_Global Events are only available in `1.0.0-alpha.2` or later currently - this can be installed using `npm install rbx-net@1.0.0-alpha.2`. It is not recommended to use the alpha version unless you're testing things._

# Global Events
Global events allow you to send messages between servers in the same game.

The basic usage for a Global Event in rbx-net is

```ts
const globalEvent = new Net.GlobalEvent("MyGlobalEvent");
globalEvent.SendToAllServers("Hello, World!");
```

Then on all servers, you can do:
```ts
const globalEvent = new Net.GlobalEvent("MyGlobalEvent"));
globalEvent.Connect(message => print(message));
```

On all servers, it should print out the message.


## Global Server Events
_Documentation for this coming soon&trade;_