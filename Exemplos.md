# Exemplos da Hurtip

Esta página reúne exemplos práticos da linguagem de programação Hurtip. Cada exemplo demonstra um recurso da linguagem por meio de trechos completos de código.

O objetivo é ajudar desenvolvedores a compreender a Hurtip por meio de aplicações práticas.

## 1. Hello World

O programa mais simples da Hurtip utiliza a função `view()` para exibir uma mensagem.

```hurtip
view("Hello, Hurtip!")
```

Saída:

```text
Hello, Hurtip!
```

## 2. Variáveis e Tipos de Dados

As variáveis são declaradas utilizando a palavra-chave `create`.

```hurtip
create name = "Hurtip"
create version = 0.1
create active = true

view(name)
view(version)
view(active)
```

Saída:

```text
Hurtip
0.1
true
```

## 3. Operações Aritméticas

A Hurtip oferece suporte às operações aritméticas básicas.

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

Saída:

```text
15
5
50
2
```

## 4. Estruturas Condicionais

Utilize `if` e `else` para executar códigos de acordo com uma condição.

```hurtip
create age = 20

if (age >= 18) {
    view("Adult")
} else {
    view("Minor")
}
```

Saída:

```text
Adult
```

## 5. Loops com While

A instrução `while` repete um bloco de código enquanto sua condição for verdadeira.

```hurtip
create count = 0

while (count < 5) {
    view(count)
    count = count + 1
}
```

Saída:

```text
0
1
2
3
4
```

## 6. Break e Continue

A instrução `break` encerra um loop, enquanto `continue` pula a iteração atual.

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

Saída:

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

Saída:

```text
1
2
4
5
```

## 7. Funções

As funções permitem organizar o código em blocos reutilizáveis.

```hurtip
function greet(name) {
    view("Hello, " + name)
}

greet("Hurtip")
```

Saída:

```text
Hello, Hurtip
```

## 8. Funções com Valores de Retorno

As funções podem retornar valores utilizando a palavra-chave `return`.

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

## 9. Funções Recursivas

Uma função recursiva chama a si mesma para realizar operações repetidas.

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

Saída:

```text
5
4
3
2
1
```

## 10. Arrays

Arrays permitem armazenar vários valores em uma única variável.

```hurtip
create numbers = [10, 20, 30]

view(numbers)
view(numbers[0])
view(numbers[1])
view(numbers[2])
```

Saída:

```text
[10, 20, 30]
10
20
30
```

## 11. Modificando Arrays

Os elementos de um array podem ser modificados por meio de seus índices.

```hurtip
create numbers = [10, 20, 30]

numbers[0] = 100

view(numbers)
```

Saída:

```text
[100, 20, 30]
```

## 12. Adicionando Elementos aos Arrays

O método `push()` adiciona um novo elemento ao final de um array.

```hurtip
create numbers = [10, 20, 30]

numbers.push(40)

view(numbers)
```

Saída:

```text
[10, 20, 30, 40]
```

## 13. Arrays e Funções

As funções podem receber arrays como argumentos e retornar novos arrays.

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

## 14. Modificação de Arrays por Funções

Na implementação atual, os arrays utilizam comportamento baseado em referência. Uma função pode modificar o array original recebido como argumento.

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

## 15. Biblioteca Matemática

A Hurtip possui uma biblioteca matemática nativa inicial chamada `math`.

```hurtip
import "math"

create result = math.sum(10, 20)

view(result)
```

Saída:

```text
30
```

## 16. Aliases de Importação

Bibliotecas nativas podem ser importadas utilizando aliases com a palavra-chave `as`.

```hurtip
import "math" as mathematics

create result = mathematics.sum(10, 20)

view(result)
```

Saída:

```text
30
```

## 17. Carregando Módulos

A instrução `load` permite que programas carreguem arquivos externos escritos em Hurtip.

Estrutura do projeto:

```text
project/
├── main.hurtip
└── modules/
    └── greeting.hurtip
```

O arquivo `modules/greeting.hurtip`:

```hurtip
function greet() {
    view("Hello from a Hurtip module!")
}
```

O arquivo `main.hurtip`:

```hurtip
load "modules/greeting.hurtip"

greet()
```

Saída:

```text
Hello from a Hurtip module!
```

## 18. Operações com Números Complexos

Arrays e funções podem ser combinados para implementar operações matemáticas, como multiplicação e divisão de números complexos.

Um número complexo é representado como um array contendo suas partes real e imaginária:

```hurtip
function mul(a, b) {
    return [
        a[0] * b[0] - a[1] * b[1],
        a[0] * b[1] + a[1] * b[0]
    ]
}

function inv(a) {
    create inv = 1 / sq2(a[0], a[1])
    return [a[0] * inv, -a[1] * inv]
}

function sq2(a, b) {
    return a * a + b * b
}

function div(a, b) {
    return mul(a, inv(b))
}

view(div([1, 2], [1, 1]))
```

Saída:

```text
[1.5, 0.5]
```

Esse exemplo demonstra como os recursos existentes da Hurtip podem ser combinados para construir operações matemáticas mais avançadas.

## Executando os Exemplos

Após compilar a Hurtip, execute um arquivo de código-fonte utilizando:

```bash
./build/hurtip examples/main.hurtip
```

Você também pode executar arquivos de exemplo individualmente, substituindo o caminho pelo arquivo `.hurtip` desejado.

## Contribuindo com Exemplos

Contribuições de novos exemplos são bem-vindas.

Ao enviar um exemplo, certifique-se de que ele:

- Utilize funcionalidades já implementadas na Hurtip.
- Contenha código legível e bem organizado.
- Inclua uma breve explicação do que demonstra.
- Tenha sido testado com o interpretador atual.

---

**Idioma:** [[English](https://github.com/joao01020/Hurtip/wiki/Examples)](Examples) | Português (Brasil)