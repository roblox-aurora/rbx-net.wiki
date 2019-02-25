When you're passing `enum` values through your remotes, you will notice that you run into the following error:

`Cannot convert mixed or non-array tables: keys must be strings`

This is because enums get transpiled like this:
```ts
enum MyEnum {
    ValueA,
    ValueB,
}

const exampleValue = MyEnum.ValueA;
```

to

```lua
MyEnum = {}
MyEnum.ValueA = 1
MyEnum[1] = "ValueA"
MyEnum.ValueB = 2
MyEnum[2] = "ValueB"

local exampleValue = MyEnum.ValueA
```

# Resolving the Mixed table issue
Fixing this problem is easy, all that's required is to put `const` in front of the enum.

What this does, is instead of transpiling an enum, it will instead transpile the values.

For example, with our example above:
```ts
const enum MyEnum {
    ValueA,
    ValueB,
}

const exampleValue = MyEnum.ValueA;
```

will transpile to
```lua
local exampleValue = 1
```

---

## Friendly Values
If you want the values of your enum to be more friendly for debugging, you can assign them to strings:
```ts
const enum MyEnum {
    ValueA = "ValueA",
    ValueB = "ValueB",
}

const exampleValue = MyEnum.ValueA;
```

will transpile to
```lua
local exampleValue = "ValueA"
```