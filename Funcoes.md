# Funções

As funções permitem organizar o código em blocos reutilizáveis de instruções. Elas tornam os programas mais organizados, fáceis de manter e compreender.

Na Hurtip, as funções são declaradas utilizando a palavra-chave `function`.

## Declaração de Funções

Para declarar uma função, utilize a palavra-chave `function`, seguida pelo nome, pelos parâmetros e pelo corpo da função.

```hurtip
function greet() {
    view("Hello, Hurtip!")
}

greet()
```

## Parâmetros

As funções podem receber valores por meio de parâmetros. Esses valores podem ser utilizados dentro do corpo da função.

```hurtip
function greet(name) {
    view("Hello, " + name)
}

greet("Hurtip")
```

Uma função também pode receber vários parâmetros.

```hurtip
function sum(a, b) {
    return a + b
}

create result = sum(10, 20)

view(result)
```

Saída:

```text
30
```

## Valores de Retorno

A palavra-chave `return` permite que uma função devolva um valor ao código que a chamou.

```hurtip
function multiply(a, b) {
    return a * b
}

create result = multiply(5, 4)

view(result)
```

Saída:

```text
20
```

Uma função também pode retornar um array.

```hurtip
function createNumbers() {
    create numbers = [10, 20, 30]
    return numbers
}

create result = createNumbers()

view(result)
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

Uma função pode receber dois arrays e utilizar seus elementos para criar um novo array.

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

## Recursividade

Uma função recursiva é aquela que chama a si mesma durante sua execução.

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

## Escopos

As funções possuem seu próprio escopo local. Variáveis declaradas dentro de uma função pertencem ao escopo dessa função.

```hurtip
function calculate() {
    create result = 10 + 20
    view(result)
}

calculate()
```

## Documentação Relacionada

- [[Sintaxe da Linguagem](https://github.com/joao01020/Hurtip/wiki/Sintaxe-da-Linguagem)](Sintaxe-da-Linguagem)
- [[Arrays](https://github.com/joao01020/Hurtip/wiki/Arrays-pt-BR)](Arrays-pt-BR)
- [[Módulos e Importações](https://github.com/joao01020/Hurtip/wiki/Modulos-e-Importacoes)](Modulos-e-Importacoes)

---

**Idioma:** [[English](https://github.com/joao01020/Hurtip/wiki/Functions)](Functions) | Português (Brasil)