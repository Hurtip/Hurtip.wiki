# Language Syntax

Hurtip is designed around a simple, readable and intuitive syntax. Its syntax aims to make programs easy to understand while providing the flexibility needed to build more complex applications.

## Variable Declaration

Variables are declared using the `create` keyword.

```hurtip
create name = "Hurtip"
create age = 25
create active = true
```

## Data Types

Hurtip currently supports:

- **Numbers:** numeric values.
- **Strings:** text enclosed in quotation marks.
- **Booleans:** `true` and `false`.
- **Arrays:** ordered collections of values.

```hurtip
create number = 42
create message = "Hello, Hurtip!"
create enabled = true
create values = [10, 20, 30]
```

## Comments

Comments are used to explain code and are ignored during execution.

```hurtip
// This is a comment
create result = 10 + 20
```

## Operators

Hurtip supports arithmetic, relational and logical operators.

```hurtip
create sum = 10 + 20
create difference = 20 - 10
create product = 5 * 4
create quotient = 20 / 5

create isEqual = 10 == 10
create isGreater = 20 > 10
```

## Conditional Statements

Use `if` and `else` to control program execution.

```hurtip
create age = 20

if (age >= 18) {
    view("Adult")
} else {
    view("Minor")
}
```

## Loops

Hurtip supports `while` loops, including `break` and `continue`.

```hurtip
create count = 0

while (count < 5) {
    view(count)
    count = count + 1
}
```

## [Functions](https://github.com/joao01020/Hurtip/wiki/Functions)

Functions are declared using the `function` keyword.

```hurtip
function greet(name) {
    view("Hello, " + name)
}

greet("Hurtip")
```

See [Functions](Functions) for more details.

## [Arrays](https://github.com/joao01020/Hurtip/wiki/Arrays)

Arrays store ordered collections of values.

```hurtip
create numbers = [10, 20, 30]

view(numbers[0])

numbers.push(40)
view(numbers)
```

See [Arrays](Arrays) for more details.

## Related Documentation

- [[Functions](https://github.com/joao01020/Hurtip/wiki/Functions)](Functions)
- [[Arrays](https://github.com/joao01020/Hurtip/wiki/Arrays)](Arrays)
- [[Modules and Imports](https://github.com/joao01020/Hurtip/wiki/Modules-and-Imports)](Modules-and-Imports)

---

**Language:** English | [[Português (Brasil)](https://github.com/joao01020/Hurtip/wiki/Sintaxe-da-Linguagem)](Sintaxe-da-Linguagem)