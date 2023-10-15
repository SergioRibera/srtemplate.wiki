## Variable Syntax
The syntax of this template library is very simple, but it has some things to take into account

Once the variable is declared with the `add_variable` method, it will be available for rendering, the syntax for this is:
```
{{ variable_name }}
```
Not supported
```
{{ variable

or

{}
```
> [!WARNING]
> This template system does not currently support text containing `{ }` without being part of the variable rendering

## Function Syntax
On the functions side, at the moment they only support working with declared variables, the advantage they have is that they can be included recursively

Example:
```
{{ function(arg1, arg2, arg3) }}
```

Supports n arguments, and these are processed at rendering time, after parsing.

As mentioned above, it is possible to nest functions recursively, achieving behavior like this
```
{{ function(trim(arg1, arg2, arg3), add_u8(one, mul_u8(two, three))) }}
```