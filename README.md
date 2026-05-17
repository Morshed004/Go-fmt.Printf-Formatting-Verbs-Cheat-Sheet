# Go `fmt.Printf` Formatting Verbs Cheat Sheet

### The Essentials
* **`%s`** → **Strings**: Use for standard text or slice of bytes (`[]byte`).
* **`%d`** → **Integers**: Use for base-10 numbers (`int`, `int64`, etc.).
* **`%v`** → **Default Value**: Universal fallback. Best for quick printing.
* **`%+v`** → **Struct Debugging**: Prints structs with **field names included**.

### Advanced Debugging
* **`%#v`** → **Go Syntax Style**: Shows package names, type names, and values exactly how you write them in source code.
* **`%T`** → **Data Type**: Prints the *type* of the variable instead of its value (e.g., `string`, `int`, `float64`).
* **`%p`** → **Pointers**: Prints the raw memory address in hexadecimal (e.g., `0xc0000a6090`).

### Numbers & Logic
* **`%f`** → **Floats**: Use for decimals. Control precision with a dot (e.g., `%.2f` rounds to 2 decimal places).
* **`%t`** → **Booleans**: Prints logical `true` or `false`.
* **`%b`** → **Binary**: Converts base-10 integers to base-2 binary strings.
* **`%x`** → **Hexadecimal**: Converts values to base-16 lowercase hex representation. Use `%X` for uppercase.

### Special Layouts
* **`%q`** → **Quoted String**: Automatically wraps strings in raw double-quotes and escapes hidden newlines (`\n`) or tabs (`\t`).

---

### Visual Reference Table


| Verb | Target Type | Example Input | `fmt.Printf` Output |
| :--- | :--- | :--- | :--- |
| **`%s`** | `string` / `[]byte` | `"Golang"` | `Golang` |
| **`%d`** | `int` / `int64` etc. | `42` | `42` |
| **`%v`** | Any type | `User{"Sam", 18}` | `{Sam 18}` |
| **`%+v`**| `struct` | `User{"Sam", 18}` | `{Name:Sam Age:18}` |
| **`%#v`**| Any type | `User{"Sam", 18}` | `main.User{Name:"Sam", Age:18}` |
| **`%T`** | Any type | `true` | `bool` |
| **`%.2f`**| `float32` / `float64` | `1.2345` | `1.23` |
| **`%t`** | `bool` | `false` | `false` |
| **`%q`** | `string` | `Hello` | `"Hello"` |
| **`%b`** | `int` | `4` | `100` |
| **`%p`** | Pointer address | `&myVar` | `0xc0000a6090` |

---

### Executable Example Code

```go
package main

import "fmt"

type User struct {
	Name string
	Age  int
}

func main() {
	u := User{Name: "Alex", Age: 28}

	// 1. Strings & Ints
	fmt.Printf("User: %s \| Age: %d\n", u.Name, u.Age)
	// Output: User: Alex \| Age: 28

	// 2. Default vs Struct Field Debugging
	fmt.Printf("Default: %v\n", u)   // Output: Default: {Alex 28}
	fmt.Printf("Detailed: %+v\n", u) // Output: Detailed: {Name:Alex Age:28}

	// 3. Complete Go Source Code Representation
	fmt.Printf("Syntax: %#v\n", u)
	// Output: Syntax: main.User{Name:"Alex", Age:28}

	// 4. Checking Hidden Types
	fmt.Printf("Type: %T\n", u) // Output: Type: main.User

	// 5. Decimals with Precision Limits
	fmt.Printf("Pi: %.3f\n", 3.14159) // Output: Pi: 3.142
}
```
