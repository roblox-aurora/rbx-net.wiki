Throttling
==========
Throttling is a new feature in RBX-NET. It allows you to limit the amount of requests your code accepts from clients in a timeframe (set to 60 seconds by default)

Throttling is handled by the server. There are two server classes that allow you to create functions or events that also have throttling enabled. `ServerThrottledEvent` and `ServerThrottledFunction`.

### ServerThrottledEvent
```ts
const numMaxRequests = 10; // 10 requests every 60 secs
const oop = new Net.ServerThrottledEvent("EventName", numMaxRequests);
const functional = Net.CreateThrottledEvent("EventName", numMaxRequests);
```

### ServerThrottledFunction
```ts
const numMaxRequests = 10; // 10 requests every 60 secs
const oop = new Net.ServerThrottledFunction("EventName", numMaxRequests);
const functional = Net.CreateThrottledFunction("EventName", numMaxRequests);
```

## Setting the seconds it handles the request limit for (default 60 seconds):
```ts
Net.SetConfiguration("ServerThrottleResetTimer", numSecs);
```
After the set amount of seconds, the throttle limit will be reset. You should not need to change this value, and setting it too low will make the server throttle ineffective.

## Setting the message the error displays when the limit is hit.
```ts
Net.SetConfiguration("ServerThrottleMessage", message);
```
Note: There are special "tags" that will be replaced with certain values in the message. They are:
- {player} - Will be replaced with the player's userId
- {remote} - Will be replaced with the name of the remote
- {limit} - Will be replaced with the max requests allowed

The default message is `Request limit exceeded ({limit}) by {player} via {remote}` - Which for example will show up as (with a limit of 5) - `Request limit exceeded (5) by 4308133 via ExampleRemote`