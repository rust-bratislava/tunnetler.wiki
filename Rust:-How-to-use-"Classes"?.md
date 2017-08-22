This article may be usefull if you are trying to learn Rust and you came from `Java`, `Python`, `C#`, `PHP` background. (Not only) These languages are heavily using `class` as a fundamental type for code organizing.

## Rust has `struct ` instead of `class`

Lets say you want to create `struct` (Rust's class-like object) for your coordinate object for example. You can declare `struct` as follows:

```
struct CoordinateStruct {
    x: f32,
    y: f32,
}
```
So if you would later in code create an instance of our CoordinateStruct, you can set its data upon creation and later use it as  you would classes in other languages:

```
let coordinates = CoordinateStruct{x: 10.21, y:4.82};

println!("This is my x: {}", coordinates.x);
println!("This is my y: {}", coordinates.y);
```

Seems familiar... so where is the real difference between `struct` and traditional `class`?

## No inheritance allowed

You cant really inherit struct properties and methods from another structs a you would using traditional classes. But do not worry. Rust have found more fancy way how to share struct properties using `Traits`. You can see `Trait` for example from PHP. `Trait` is in general just declared set of properties, which you can reuse and implement among multiple `structs`. 

## Rust's decoupling data from behaviour philosophy

It seems wierd at first, but lets say, you want your struct to actually do something (for example) ... To be continued
