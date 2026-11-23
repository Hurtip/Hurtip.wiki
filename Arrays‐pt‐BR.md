# Arrays

Arrays são coleções ordenadas de valores. Eles permitem armazenar e manipular vários elementos utilizando uma única variável.

A Hurtip permite criar arrays contendo valores como números, strings, booleanos e outros arrays.

## Criando Arrays

Arrays são criados utilizando colchetes `[]`, com os elementos separados por vírgulas.

```hurtip
create numbers = [10, 20, 30]
create names = ["Alice", "Bob", "Charlie"]
create values = [10, "Hurtip", true]
```

Também é possível criar um array vazio.

```hurtip
create items = []
```

## Acessando Elementos

Cada elemento de um array possui um índice. A indexação começa em `0`.

```hurtip
create numbers = [10, 20, 30]

view(numbers[0])
view(numbers[1])
view(numbers[2])
```

Saída:

```text
10
20
30
```

## Modificando Elementos

É possível modificar um elemento existente atribuindo um novo valor ao seu índice.

```hurtip
create numbers = [10, 20, 30]

numbers[0] = 100

view(numbers)
```

Saída:

```text
[100, 20, 30]
```

## Adicionando Elementos

O método `push()` adiciona um elemento ao final do array.

```hurtip
create numbers = [10, 20, 30]

numbers.push(40)

view(numbers)
```

Saída:

```text
[10, 20, 30, 40]
```

## Comprimento do Array

A propriedade `length` retorna a quantidade de elementos de um array.

```hurtip
create numbers = [10, 20, 30]

view(numbers.length)
```

Saída:

```text
3
```

## Arrays Aninhados

Arrays podem conter outros arrays, permitindo organizar dados em múltiplos níveis.

```hurtip
create matrix = [
    [1, 2],
    [3, 4]
]

view(matrix[0][0])
view(matrix[1][1])
```

Saída:

```text
1
4
```

## Passando Arrays para Funções

Arrays podem ser passados como argumentos de funções.

```hurtip
function showNumbers(numbers) {
    view(numbers)
}

create values = [10, 20, 30]

showNumbers(values)
```

Uma função pode receber vários arrays e retornar um novo array.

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

Saída:

```text
[10, 40]
```

## Retornando Arrays de Funções

Funções podem retornar arrays, permitindo que coleções sejam criadas e reutilizadas em outras partes de um programa.

```hurtip
function createNumbers() {
    create values = [10, 20, 30]
    return values
}

create result = createNumbers()

view(result)
```

## Modificação de Arrays

Na implementação atual, arrays utilizam semântica de referência. Ao passar um array para uma função, ela pode modificar o mesmo objeto.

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

Saída:

```text
[10, 20, 30, 40]
[10, 20, 30, 40]
```

## Documentação Relacionada

- [[Sintaxe da Linguagem](https://github.com/joao01020/Hurtip/wiki/Sintaxe-da-Linguagem)](Sintaxe-da-Linguagem)
- [[Funções](https://github.com/joao01020/Hurtip/wiki/Funcoes)](Funcoes)
- [[Módulos e Importações](https://github.com/joao01020/Hurtip/wiki/Modulos-e-Importacoes)](Modulos-e-Importacoes)

---

**Idioma:** [[English](https://github.com/joao01020/Hurtip/wiki/Arrays)](Arrays) | Português (Brasil)