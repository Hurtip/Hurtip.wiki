# Arrays

Arrays are ordered collections of values. They allow you to store and manipulate multiple elements using a single variable.

Hurtip supports arrays containing values such as numbers, strings, booleans and other arrays.

## Creating Arrays

Arrays are created using square brackets `[]`, with elements separated by commas.

```hurtip
create numbers = [10, 20, 30]
create names = ["Alice", "Bob", "Charlie"]
create values = [10, "Hurtip", true]
```

An empty array can also be created.

```hurtip
create items = []
```

## Accessing Elements

Each array element has an index. Indexing starts at `0`.

```hurtip
create numbers = [10, 20, 30]

view(numbers[0])
view(numbers[1])
view(numbers[2])
```

Output:

```text
10
20
30
```

## Modifying Elements

You can modify an existing element by assigning a new value to its index.

```hurtip
create numbers = [10, 20, 30]

numbers[0] = 100

view(numbers)
```

Output:

```text
[100, 20, 30]
```

## Adding Elements

The `push()` method adds an element to the end of an array.

```hurtip
create numbers = [10, 20, 30]

numbers.push(40)

view(numbers)
```

Output:

```text
[10, 20, 30, 40]
```

## Array Length

The `length` property returns the number of elements in an array.

```hurtip
create numbers = [10, 20, 30]

view(numbers.length)
```

Output:

```text
3
```

## Nested Arrays

Arrays can contain other arrays, allowing you to organize data into multiple levels.

```hurtip
create matrix = [
    [1, 2],
    [3, 4]
]

view(matrix[0][0])
view(matrix[1][1])
```

Output:

```text
1
4
```

## Passing Arrays to Functions

Arrays can be passed as arguments to functions.

```hurtip
function showNumbers(numbers) {
    view(numbers)
}

create values = [10, 20, 30]

showNumbers(values)
```

A function can receive multiple arrays and return a new array.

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

## Returning Arrays from Functions

Functions can return arrays, allowing collections to be created and reused in other parts of a program.

```hurtip
function createNumbers() {
    create values = [10, 20, 30]
    return values
}

create result = createNumbers()

view(result)
```

## Array Mutation

Arrays are reference-based in the current implementation. Passing an array to a function allows the function to modify the same array object.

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

## Related Documentation

- [[Language Syntax](https://github.com/joao01020/Hurtip/wiki/Language-Syntax)](Language-Syntax)
- [[Functions](https://github.com/joao01020/Hurtip/wiki/Functions)](Functions)
- [[Modules and Imports](https://github.com/joao01020/Hurtip/wiki/Modules-and-Imports)](Modules-and-Imports)

---

**Language:** English | [[Português (Brasil)](https://github.com/joao01020/Hurtip/wiki/Arrays-pt-BR)](Arrays-pt-BR)