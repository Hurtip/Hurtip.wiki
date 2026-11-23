# Hurtip Examples

This page contains practical examples of the Hurtip programming language. Each example demonstrates a feature of the language using complete code snippets.

All examples are intended to help developers understand Hurtip through practical usage.

## 1. Hello World

The simplest Hurtip program prints a message using the `view()` function.

```hurtip
view("Hello, Hurtip!")
```

Output:

```text
Hello, Hurtip!
```

## 2. Variables and Data Types

Variables are declared using the `create` keyword.

```hurtip
create name = "Hurtip"
create version = 0.1
create active = true

view(name)
view(version)
view(active)
```

Output:

```text
Hurtip
0.1
true
```

## 3. Arithmetic Operations

Hurtip supports basic arithmetic operations.

```hurtip
create a = 10
create b = 5

create sum = a + b
create subtraction = a - b
create multiplication = a * b
create division = a / b

view(sum)
view(subtraction)
view(multiplication)
view(division)
```

Output:

```text
15
5
50
2
```

## 4. Conditional Statements

Use `if` and `else` to execute code depending on a condition.

```hurtip
create age = 20

if (age >= 18) {
    view("Adult")
} else {
    view("Minor")
}
```

Output:

```text
Adult
```

## 5. While Loops

The `while` statement repeats a block of code while its condition is true.

```hurtip
create count = 0

while (count < 5) {
    view(count)
    count = count + 1
}
```

Output:

```text
0
1
2
3
4
```

## 6. Break and Continue

`break` terminates a loop, while `continue` skips the current iteration.

### Break

```hurtip
create count = 0

while (count < 10) {
    if (count == 5) {
        break
    }

    view(count)
    count = count + 1
}
```

Output:

```text
0
1
2
3
4
```

### Continue

```hurtip
create count = 0

while (count < 5) {
    count = count + 1

    if (count == 3) {
        continue
    }

    view(count)
}
```

Output:

```text
1
2
4
5
```

## 7. Functions

Functions allow code to be organized into reusable blocks.

```hurtip
function greet(name) {
    view("Hello, " + name)
}

greet("Hurtip")
```

Output:

```text
Hello, Hurtip
```

## 8. Functions with Return Values

Functions can return values using the `return` keyword.

```hurtip
function sum(a, b) {
    return a + b
}

create result = sum(10, 20)

view(result)
```

Output:

```text
30
```

## 9. Recursive Functions

A recursive function calls itself to perform repeated operations.

```hurtip
function countdown(number) {
    if (number <= 0) {
        return
    }

    view(number)
    countdown(number - 1)
}

countdown(5)
```

Output:

```text
5
4
3
2
1
```

## 10. Arrays

Arrays allow multiple values to be stored in a single variable.

```hurtip
create numbers = [10, 20, 30]

view(numbers)
view(numbers[0])
view(numbers[1])
view(numbers[2])
```

Output:

```text
[10, 20, 30]
10
20
30
```

## 11. Modifying Arrays

Array elements can be modified through their indexes.

```hurtip
create numbers = [10, 20, 30]

numbers[0] = 100

view(numbers)
```

Output:

```text
[100, 20, 30]
```

## 12. Adding Array Elements

The `push()` method adds a new element to the end of an array.

```hurtip
create numbers = [10, 20, 30]

numbers.push(40)

view(numbers)
```

Output:

```text
[10, 20, 30, 40]
```

## 13. Arrays and Functions

Functions can receive arrays as arguments and return new arrays.

```hurtip
function combine(first, second) {
    create result = []

    result.push(first[0])
    result.push(second[0])

    return result
}

create numbersA = [10, 20, 30]
create numbersB = [40, 50, 60]

create combined = combine(numbersA, numbersB)

view(combined)
```

Output:

```text
[10, 40]
```

## 14. Array Mutation Through Functions

Arrays use reference-based behavior in the current implementation. A function can modify the original array passed to it.

```hurtip
function modify(numbers) {
    numbers.push(40)
    return numbers
}

create values = [10, 20, 30]

create result = modify(values)

view(result)
view(values)
```

Output:

```text
[10, 20, 30, 40]
[10, 20, 30, 40]
```

## 15. Mathematical Library

Hurtip provides an initial native mathematical library named `math`.

```hurtip
import "math"

create result = math.sum(10, 20)

view(result)
```

Output:

```text
30
```

## 16. Import Aliases

Native libraries can be imported using aliases with the `as` keyword.

```hurtip
import "math" as mathematics

create result = mathematics.sum(10, 20)

view(result)
```

Output:

```text
30
```

## 17. Loading Modules

The `load` statement allows programs to load external Hurtip source files.

Project structure:

```text
project/
├── main.hurtip
└── modules/
    └── greeting.hurtip
```

The `modules/greeting.hurtip` file:

```hurtip
function greet() {
    view("Hello from a Hurtip module!")
}
```

The `main.hurtip` file:

```hurtip
load "modules/greeting.hurtip"

greet()
```

Output:

```text
Hello from a Hurtip module!
```

## 18. Complex Number Operations

Arrays and functions can be combined to implement mathematical operations such as complex