## Custom Function
In case you need to implement a function of your own to process the variables you assigned, it can be done in the following way

```rs
fn custom_function(_args: &[String]) -> FuncResult {
    Ok(String::from("Test"))
}
```

the argument `args: &[String]` is a list of all the variables processed as arguments

The default function returns a `FuncResult`, where its `Ok` value is a `String` and its `Error` value is of type [`FunctionError`](https://github.com/SergioRibera/srtemplate/blob/main/crates/srtemplate/src/template/function.rs#L6) which allows you to throw an error in case the parameters are wrong or if you fail to complete some process.

```rs
fn custom_function(_args: &[String]) -> FuncResult {
    if args.len() < 2 {
        return Err(FunctionError::ArgumentsIncomplete(args.len(), 2));
    }

    Ok(String::from("Test"))
}
```

## Builtin Validations
Don't worry if you think you have to write a lot of code on your own, the library provides default validation functions, here are some of the functions it offers

- Validate that it has a minimum of arguments
  ```rs
  // Function
  args_min_len(args: &[String], expected: usize) -> ValidationResult

  // usage
  fn custom_function(args: &[String]) -> FuncResult {
    args_min_len(args, 2)?; // If it does not, it will automatically throw an error

    Ok(String::from("Test"))
  }
  ```

- Valid if it has a maximum number of arguments
  ```rs
  // Function
  args_max_len(args: &[String], expected: usize) -> ValidationResult

  // usage
  fn custom_function(args: &[String]) -> FuncResult {
    args_max_len(args, 2)?; // If it does not, it will automatically throw an error

    Ok(String::from("Test"))
  }
  ```

- Validates that the argument is of a specific type
  ```rs
  // Function
  arg_type<T: FromStr>(arg: String) -> ValidationResult

  // usage
  fn custom_function(args: &[String]) -> FuncResult {
    arg_type::<i32>(args[0])?; // If it does not, it will automatically throw an error

    Ok(String::from("Test"))
  }
  ```

## Builtin Functions
At the moment there is only one function that allows you to convert arguments as an array into typed data, handling parse errors and size length

> [!NOTE]
> Available with the feature `default` or `typed_args`

```rs
to_typed_args<T: FromArgs>(args: &[String]) -> Result<T, FunctionError>
```

And they are used as follows
```rs
  // usage
  fn custom_function(args: &[String]) -> FuncResult {
    let (_a, _b) = to_typed_args::<(String, u8)>(args)?; // If it does not, it will automatically throw an error

    Ok(String::from("Test"))
  }
```