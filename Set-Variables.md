To set variables is quite simple, first you must have a mutable instance of the main structure `SrTemplate`, then make use of the `add_variable` function.

## The `add_variable` function
This function requires two values, the first one is the name of the variable that will exist in the template, which we will replace in the template.
The second parameter is a reference to any data that implements the `ToString` trait, to see some data types that implement by default this trait you should consult this [resource](https://doc.rust-lang.org/std/string/trait.ToString.html)

here is an example of how you can add values
```rs
use srtemplate::SrTemplate;

fn main() {
    let mut ctx = SrTemplate::default(); // instance

    ctx.add_variable("var", &"World");
    ctx.add_variable("otherVar", &"Other");
    ctx.add_variable("number", &85u8);
    ctx.add_variable("float", &8.5f32);
}
```

## Custom Render type
If you want to implement your own renderable structure, you only have to implement the ToString trait
```rs

struct Point {
    x: f32,
    y: f32,
}

impl ToString for Point {
    fn to_string(&self) -> String {
        format!("(x: {}, y: {})", self.x, self.y)
    }
}
```

And ready, you can now use your structure as renderable data

```rs
use srtemplate::SrTemplate;

fn main() {
    let mut ctx = SrTemplate::default(); // instance

    let p = Point { x: 0.0, y: 5.0 };
    ctx.add_variable("point", &p);
}
```