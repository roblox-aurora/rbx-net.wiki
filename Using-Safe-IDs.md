One of the drawbacks of using an Id-based system is that you can run into an issue of accidentally having typos when getting an event/function or creating it.

It's a simple fix with typescript, you can create a `remoteids.ts` file with the following:
```ts
const enum RemoteId {
	GetPlayerInventory = "GetPlayerInventory",
	OnPlayerInventoryUpdated = "OnPlayerInventoryUpdated",
}
export default RemoteId;
```

Then you can retrieve or create the remotes like such:
```ts
// creation
const getPlayerInventory = Net.CreateFunction(RemoteId.GetPlayerInventory);
```
```ts
// retrieval
const getPlayerInventory = await Net.WaitForClientFunctionAsync(RemoteId.GetPlayerInventory);
```

Using a `const enum` is preferable over a regular enum, as it straight compiles to whatever the value is. So the two above examples will become

```lua
local getPlayerInventory = Net.CreateFunction("GetPlayerInventory");
```
```lua
local getPlayerInventory = TS.await(Net.WaitForClientFunctionAsync("GetPlayerInventory"));
```

Using this trick, you can also obfuscate the remote names by setting the value of each RemoteId to something obscure, like an Id. This way you can still trace it back to the internal id, but when compiled it will appear as a different id.

# Obfuscating the Id
I recommend doing https://www.guidgenerator.com/ - grabing GUIDs for each remote. 
```ts
const enum RemoteId {
	GetPlayerInventory = "1e87d27f-3660-495e-a880-a2a4c87361a4",
	OnPlayerInventoryUpdated = "164c9ba6-df3c-43db-b90d-6038bb192fa1",
}
export default RemoteId;
```

On the typescript side, you will still identify it via `RemoteId.RemoteName`, however when in Lua it will show the generated id.

E.g. `RemoteId.GetPlayerInventory` will become `"1e87d27f-3660-495e-a880-a2a4c87361a4"`

A possible thing you could do with this, is generate these ids at compile time so that each compile, the remote ids are unique. This has an upside of throwing off exploiters.