# Biblioteca String

A Hurtip possui uma biblioteca nativa chamada `string`, desenvolvida para oferecer operações de manipulação, consulta e conversão de textos.

A biblioteca reúne funcionalidades que permitem trabalhar com strings diretamente nos programas Hurtip, sem precisar implementar essas operações manualmente.

## Importando a Biblioteca

Para utilizar as funcionalidades da biblioteca, importe-a com a instrução `import`:

```hurtip
import "string"
```

As funções ficam disponíveis por meio do namespace `string`.

## Funções Disponíveis

### 1. `string.length()`

Retorna o tamanho de uma string.

**Sintaxe:**

```hurtip
string.length(text)
```

**Exemplo:**

```hurtip
import "string"

create text = "Hurtip"
create size = string.length(text)

view(size)
```

Saída:

```text
6
```

### 2. `string.charAt()`

Obtém o caractere localizado em uma posição específica da string.

**Sintaxe:**

```hurtip
string.charAt(text, index)
```

**Exemplo:**

```hurtip
import "string"

create text = "Hurtip"

view(string.charAt(text, 0))
```

Saída:

```text
H
```

### 3. `string.slice()`

Extrai uma parte de uma string utilizando posições inicial e final.

**Sintaxe:**

```hurtip
string.slice(text, start, end)
```

O índice final é inclusivo.

**Exemplo:**

```hurtip
import "string"

create text = "Hurtip"

view(string.slice(text, 0, 2))
```

Saída:

```text
Hur
```

### 4. `string.indexOf()`

Localiza a primeira ocorrência de um texto dentro de outra string.

**Sintaxe:**

```hurtip
string.indexOf(text, search)
```

**Exemplo:**

```hurtip
import "string"

create text = "Hello Hurtip"

view(string.indexOf(text, "Hurtip"))
```

### 5. `string.lastIndexOf()`

Localiza a última ocorrência de um texto dentro de outra string.

**Sintaxe:**

```hurtip
string.lastIndexOf(text, search)
```

**Exemplo:**

```hurtip
import "string"

create text = "one two one"

view(string.lastIndexOf(text, "one"))
```

### 6. `string.includes()`

Verifica se uma string contém determinado texto.

**Sintaxe:**

```hurtip
string.includes(text, search)
```

**Exemplo:**

```hurtip
import "string"

create text = "Hello Hurtip"

view(string.includes(text, "Hurtip"))
```

### 7. `string.startsWith()`

Verifica se uma string começa com determinado texto.

**Sintaxe:**

```hurtip
string.startsWith(text, prefix)
```

**Exemplo:**

```hurtip
import "string"

create text = "Hello Hurtip"

view(string.startsWith(text, "Hello"))
```

### 8. `string.reverse()`

Inverte a ordem dos elementos de uma string.

**Sintaxe:**

```hurtip
string.reverse(text)
```

**Exemplo:**

```hurtip
import "string"

create text = "Hurtip"

view(string.reverse(text))
```

Saída:

```text
pitruH
```

### 9. `string.isNumeric()`

Verifica se o conteúdo de uma string representa um valor numérico.

**Sintaxe:**

```hurtip
string.isNumeric(text)
```

**Exemplo:**

```hurtip
import "string"

create value = "12345"

view(string.isNumeric(value))
```

### 10. `string.toNumber()`

Converte uma string que representa um valor numérico em um valor numérico.

**Sintaxe:**

```hurtip
string.toNumber(text)
```

**Exemplo:**

```hurtip
import "string"

create value = "123.45"
create number = string.toNumber(value)

view(number)
```

## Exemplo Completo

O exemplo abaixo demonstra o uso de diferentes funcionalidades da biblioteca em um único programa.

```hurtip
import "string"

create text = "Hello Hurtip"

view(string.length(text))
view(string.includes(text, "Hurtip"))
view(string.startsWith(text, "Hello"))
view(string.reverse(text))
view(string.indexOf(text, "Hurtip"))
```

## Observações Técnicas

A implementação atual utiliza operações baseadas em bytes para funções de tamanho e acesso posicional.

Isso significa que caracteres Unicode, como letras acentuadas e emojis, podem ocupar mais de um byte. Portanto, os índices e tamanhos não devem ser interpretados necessariamente como quantidade de caracteres visíveis.

As funções `length`, `charAt`, `slice` e `reverse` devem ser utilizadas considerando essa característica.

## Documentação Relacionada

- [[Módulos e Importações](https://github.com/joao01020/Hurtip/wiki/Modulos%E2%80%90e%E2%80%90Importacoes)](https://github.com/joao01020/Hurtip/wiki/Modulos%E2%80%90e%E2%80%90Importacoes)
- [[Sintaxe da Linguagem](https://github.com/joao01020/Hurtip/wiki/Sintaxe-da-Linguagem)](https://github.com/joao01020/Hurtip/wiki/Sintaxe-da-Linguagem)
- [[Variáveis e Tipos de Dados](https://github.com/joao01020/Hurtip/wiki/Variaveis-e-Tipos-de-Dados)](https://github.com/joao01020/Hurtip/wiki/Variaveis-e-Tipos-de-Dados)
- [[Funções](https://github.com/joao01020/Hurtip/wiki/Funcoes)](https://github.com/joao01020/Hurtip/wiki/Funcoes)

---

**Idioma:** [[English](https://github.com/joao01020/Hurtip/wiki/String-Library)](https://github.com/joao01020/Hurtip/wiki/String-Library) | Português (Brasil)