# Functions

Functions allow you to organize code into reusable blocks of instructions. They make programs easier to structure, maintain and understand.

In Hurtip, functions are declared using the `function` keyword.

## Function Declaration

To declare a function, use the `function` keyword followed by its name, parameters and body.

```hurtip
function greet() {
    view("Hello, Hurtip!")
}

greet()
```

## Parameters

Functions can receive values through parameters. These values can be used inside the function body.

```hurtip
function greet(name) {
    view("Hello, " + name)
}

greet("Hurtip")
```

Functions can also receive multiple parameters.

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

## Return Values

The `return` keyword allows a function to return a value to the code that called it.

```hurtip
function multiply(a, b) {
    return a * b
}

create result = multiply(5, 4)

view(result)
```

Output:

```text
20
```

A function can also return an array.

```hurtip
function createNumbers() {
    create numbers = [10, 20, 30]
    return numbers
}

create result = createNumbers()

view(result)
```

## Passing Arrays to Functions

Arrays can be passed as function arguments.

```hurtip
function showNumbers(numbers) {
    view(numbers)
}

create values = [10, 20, 30]

showNumbers(values)
```

A function can receive multiple arrays and use their elements to create a new array.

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

## Recursion

A recursive function is a function that calls itself.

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

## Scope

Functions execute within their own local scope. Variables declared inside a function belong to that function's scope.

```hurtip
function calculate() {
    create result = 10 + 20
    view(result)
}

calculate()
```

## Related Documentation

- [[Language Syntax](https://github.com/joao01020/Hurtip/wiki/Language-Syntax)](Language-Syntax)
- [[Arrays](https://github.com/joao01020/Hurtip/wiki/Arrays)](Arrays)
- [[Modules and Imports](https://github.com/joao01020/Hurtip/wiki/Modules-and-Imports)](Modules-and-Imports)

---

**Language:** English | [[Português (Brasil)](https://github.com/joao01020/Hurtip/wiki/Funcoes)](Funcoes)