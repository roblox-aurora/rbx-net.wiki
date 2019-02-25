Similar to [Enums](https://github.com/roblox-aurora/rbx-net/wiki/Using-Enums), you will run into `Cannot convert mixed or non-array tables: keys must be strings` if you try sending a custom object through `rbx-net`. 

# Serializing a class
Say we have this class, called `Person`. 

```ts
class Person {
    private name: string;
    private age: number;
    constructor(name: string, age: number) {
        this.name = name;
        this.age = age;
    }

    public getName(): string {
        return this.name;
    }

    public getAge(): number {
        return this.age;
    }
}
```

and we have a person called John Doe, who is 25.
```ts
const johnDoe = new Person("John Doe", 25);
```

Now, say you want to send this person via `rbx-net`. How do you do it?

## The Serialize Method
Making a serialize method is quite simple.
You take the values you want to send over the network, and return them as an object literal.

So for our person, that would look like:
```ts
interface ISerializedPerson {
    name: string;
    age: number;
}
```

Then we can use this, with our `Person` class as such:
```ts
class Person {
    private name: string;
    private age: number;
    constructor(name: string, age: number) {
        this.name = name;
        this.age = age;
    }

    public getName(): string {
        return this.name;
    }

    public getAge(): number {
        return this.age;
    }

    public serialize(): ISerializedPerson {
        return {
            name: this.name,
            age: this.age,
        };
    }
}

const johnDoe = new Person("John Doe", 25);
```

and then you can do the following to get a value which you can then send via `rbx-net`
```ts
const serializedJohnDoe = johnDoe.serialize();
addPerson.SendToServer(serializedJohnDoe);
```

## The Deserialize method
Deserialization is also pretty straightforward. Just do the reverse, but instead of being a method, it's a static method.

```ts
class Person {
    private name: string;
    private age: number;
    constructor(name: string, age: number) {
        this.name = name;
        this.age = age;
    }

    public getName(): string {
        return this.name;
    }

    public getAge(): number {
        return this.age;
    }

    public serialize(): ISerializedPerson {
        return {
            name: this.name,
            age: this.age,
        };
    }

    public static deserialize(person: ISerializedPerson): Person {
        return new Person(person.name, person.age);
    }
}
```

Then:
```ts
addPerson.Callback = (player: Player, person: ISerializedPerson) {
    const johnDoeFromPlayer = Person.deserialize(person);
    print(johnDoeFromPlayer.getName(), "is", johnDoeFromPlayer.getAge(), "years old");
}
```

Easy as that.