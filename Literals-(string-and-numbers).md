Below are comparative tables highlighting **valid** and **invalid** examples for string literals, number literals, and function calls. Use these examples as a quick reference for constructing templates correctly.

---

### **String Literals**

| **Example**                    | **Validity** | **Explanation**                                                                 |
|--------------------------------|--------------|---------------------------------------------------------------------------------|
| `"Hello, World!"`              | ✅ Valid     | Properly enclosed in double quotes.                                            |
| `"This is a \"quoted\" text"`  | ✅ Valid     | Escaped double quotes using `\`.                                               |
| `"Unterminated string`         | ❌ Invalid   | Missing closing quote (`"`).                                                   |
| `"Invalid escape sequence: \z"`| ❌ Invalid   | `\z` is not a valid escape sequence.                                           |

---

### **Number Literals**

| **Example**       | **Validity** | **Explanation**                                                                 |
|-------------------|--------------|---------------------------------------------------------------------------------|
| `123`             | ✅ Valid     | A valid integer.                                                               |
| `45.67`           | ✅ Valid     | A valid float.                                                                 |
| `10..5`           | ❌ Invalid   | Contains multiple decimal points.                                              |
| `3.14e2`          | ❌ Invalid   | Exponential notation is not supported.                                         |
| `12abc`           | ❌ Invalid   | Contains invalid characters (`abc`).                                           |

---

### **Function Calls**

| **Example**                                | **Validity** | **Explanation**                                                                 |
|-------------------------------------------|--------------|---------------------------------------------------------------------------------|
| `{{ greet("Alice") }}`                     | ✅ Valid     | Function with one string argument.                                             |
| `{{ add(10, 20) }}`                        | ✅ Valid     | Function with two integer arguments.                                           |
| `{{ calculate("Circle", 10, 3.14) }}`      | ✅ Valid     | Function with mixed arguments: string, integer, and float.                     |
| `{{ nested_function("data", func(123)) }}` | ✅ Valid     | Nested function calls are supported.                                           |
| `{{ missing_closing("arg" }}`              | ❌ Invalid   | Missing closing parenthesis `)`.                                               |
| `{{ "string_literal" }}`                   | ❌ Invalid   | A literal cannot exist alone without being part of a function.                 |