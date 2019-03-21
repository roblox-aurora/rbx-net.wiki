Events are useful for messages you want to send to either a player or the server, that expects no response. This could be things like the player's inventory updating, the player unlocking an achievement and so forth.

# Overview
rbx-net has two main event classes:

* **ServerEvent**
  - This class handles events from the server.
* **ClientEvent**
  - This class handles events from the client. (the player)

There are also two other secondary event classes: `ServerThrottledEvent` and `ServerThrottledFunction` which are covered in [Throttling](https://github.com/roblox-aurora/rbx-net/wiki/Throttling).