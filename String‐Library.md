# String Library

Hurtip provides a native library called `string`, designed to offer text manipulation, search, and conversion operations.

The library brings together features that allow developers to work with strings directly in Hurtip programs without having to implement these operations manually.

## Importing the Library

To use the library's features, import it with the `import` statement:

```hurtip
import "string"
```

The functions are available through the `string` namespace.

## Available Functions

### 1. `string.length()`

Returns the length of a string.

**Syntax:**

```hurtip
string.length(text)
```

**Example:**

```hurtip
import "string"

create text = "Hurtip"
create size = string.length(text)

view(size)
```

Output:

```text
6
```

### 2. `string.charAt()`

Returns the character located at a specific position in a string.

**Syntax:**

```hurtip
string.charAt(text, index)
```

**Example:**

```hurtip
import "string"

create text = "Hurtip"

view(string.charAt(text, 0))
```

Output:

```text
H
```

### 3. `string.slice()`

Extracts part of a string using start and end positions.

**Syntax:**

```hurtip
string.slice(text, start, end)
```

The end index is inclusive.

**Example:**

```hurtip
import "string"

create text = "Hurtip"

view(string.slice(text, 0, 2))
```

Output:

```text
Hur
```

### 4. `string.indexOf()`

Finds the first occurrence of a text within another string.

**Syntax:**

```hurtip
string.indexOf(text, search)
```

**Example:**

```hurtip
import "string"

create text = "Hello Hurtip"

view(string.indexOf(text, "Hurtip"))
```

### 5. `string.lastIndexOf()`

Finds the last occurrence of a text within another string.

**Syntax:**

```hurtip
string.lastIndexOf(text, search)
```

**Example:**

```hurtip
import "string"

create text = "one two one"

view(string.lastIndexOf(text, "one"))
```

### 6. `string.includes()`

Checks whether a string contains a specified text.

**Syntax:**

```hurtip
string.includes(text, search)
```

**Example:**

```hurtip
import "string"

create text = "Hello Hurtip"

view(string.includes(text, "Hurtip"))
```

### 7. `string.startsWith()`

Checks whether a string starts with a specified text.

**Syntax:**

```hurtip
string.startsWith(text, prefix)
```

**Example:**

```hurtip
import "string"

create text = "Hello Hurtip"

view(string.startsWith(text, "Hello"))
```

### 8. `string.reverse()`

Reverses the order of the elements in a string.

**Syntax:**

```hurtip
string.reverse(text)
```

**Example:**

```hurtip
import "string"

create text = "Hurtip"

view(string.reverse(text))
```

Output:

```text
pitruH
```

### 9. `string.isNumeric()`

Checks whether a string represents a numeric value.

**Syntax:**

```hurtip
string.isNumeric(text)
```

**Example:**

```hurtip
import "string"

create value = "12345"

view(string.isNumeric(value))
```

### 10. `string.toNumber()`

Converts a string representing a numeric value into a number.

**Syntax:**

```hurtip
string.toNumber(text)
```

**Example:**

```hurtip
import "string"

create value = "123.45"
create number = string.toNumber(value)

view(number)
```

## Complete Example

The following example demonstrates several features of the library in a single program.

```hurtip
import "string"

create text = "Hello Hurtip"

view(string.length(text))
view(string.includes(text, "Hurtip"))
view(string.startsWith(text, "Hello"))
view(string.reverse(text))
view(string.indexOf(text, "Hurtip"))
```

## Technical Notes

The current implementation uses byte-based operations for string length and positional access.

This means that Unicode characters, such as accented letters and emojis, may occupy more than one byte. Therefore, indexes and lengths should not necessarily be interpreted as the number of visible characters.

The functions `length`, `charAt`, `slice`, and `reverse` should be used with this behavior in mind.

## Related Documentation

- [[Modules and Imports](https://github.com/joao01020/Hurtip/wiki/Modules-and-Imports)](https://github.com/joao01020/Hurtip/wiki/Modules-and-Imports)
- [[Language Syntax](https://github.com/joao01020/Hurtip/wiki/Language-Syntax)](https://github.com/joao01020/Hurtip/wiki/Language-Syntax)
- [[Variables and Data Types](https://github.com/joao01020/Hurtip/wiki/Variables-and-Data-Types)](https://github.com/joao01020/Hurtip/wiki/Variables-and-Data-Types)
- [[Functions](https://github.com/joao01020/Hurtip/wiki/Functions)](https://github.com/joao01020/Hurtip/wiki/Functions)

---

**Language:** English | [[Português (Brasil)](https://github.com/joao01020/Hurtip/wiki/Biblioteca-String)](https://github.com/joao01020/Hurtip/wiki/Biblioteca-String)