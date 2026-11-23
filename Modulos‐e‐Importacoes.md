<h1><span>Módulos e Importações</span></h1><p><span>A Hurtip oferece dois mecanismos para trabalhar com código externo: </span><code><span>load</span></code><span> e </span><code><span>import</span></code><span>.</span></p><p><span>Embora ambos permitam utilizar funcionalidades definidas em outros lugares, eles possuem finalidades diferentes.</span></p><ul><li><p><code><span>load</span></code><span> carrega arquivos de código-fonte escritos em Hurtip.</span></p></li><li><p><code><span>import</span></code><span> importa bibliotecas nativas registradas no interpretador.</span></p></li></ul><h2><span>Carregando Módulos Hurtip</span></h2><p><span>A instrução </span><code><span>load</span></code><span> permite que um programa carregue e execute outro arquivo de código-fonte Hurtip.</span></p><pre><code><span>load "modules/greeting.hurtip"</span></code></pre><p><span>Isso permite organizar programas em arquivos separados e reutilizar funcionalidades em diferentes partes de um projeto.</span></p><h3><span>Exemplo</span></h3><p><span>Considere a seguinte estrutura de arquivos:</span></p><pre><code><span>project/
├── main.hurtip
└── modules/
    └── greeting.hurtip</span></code></pre><p><span>O módulo </span><code><span>greeting.hurtip</span></code><span>:</span></p><pre><code><span>function greet() {
    view("Hello from a Hurtip module!")
}</span></code></pre><p><span>O arquivo </span><code><span>main.hurtip</span></code><span>:</span></p><pre><code><span>load "modules/greeting.hurtip"

greet()</span></code></pre><p><span>Quando </span><code><span>main.hurtip</span></code><span> é executado, a Hurtip carrega o módulo especificado e disponibiliza suas funções para o programa.</span></p><h2><span>Importando Bibliotecas Nativas</span></h2><p><span>A instrução </span><code><span>import</span></code><span> permite que um programa acesse bibliotecas nativas registradas no interpretador da Hurtip.</span></p><p><span>Bibliotecas nativas oferecem funcionalidades implementadas fora dos arquivos de código-fonte Hurtip.</span></p><pre><code><span>import "math"</span></code></pre><p><span>Após importar uma biblioteca, suas funções podem ser acessadas por meio de seu namespace.</span></p><h3><span>Exemplo: Biblioteca Math</span></h3><p><span>Atualmente, a Hurtip possui uma biblioteca matemática nativa inicial chamada </span><code><span>math</span></code><span>.</span></p><pre><code><span>import "math"

create result = math.sum(10, 20)

view(result)</span></code></pre><p><span>Saída:</span></p><pre><code><span>30</span></code></pre><p><span>A função </span><code><span>math.sum()</span></code><span> recebe dois argumentos numéricos e retorna a soma deles.</span></p><h2><span>Aliases de Importação</span></h2><p><span>Bibliotecas nativas podem ser importadas utilizando um alias com a palavra-chave </span><code><span>as</span></code><span>.</span></p><pre><code><span>import "math" as mathematics

create result = mathematics.sum(10, 20)

view(result)</span></code></pre><p><span>O alias fornece um namespace alternativo para acessar a biblioteca importada.</span></p><h2><span>Organização de Namespaces</span></h2><p><span>As funções de bibliotecas nativas são acessadas por meio de seus respectivos namespaces.</span></p><p><span>Por exemplo:</span></p><pre><code><span>import "math"

create result = math.sum(10, 20)</span></code></pre><p><span>Essa organização mantém as funcionalidades das bibliotecas agrupadas e ajuda a evitar conflitos de nomes.</span></p><h2><span>Diferença entre </span><code><span>load</span></code><span> e </span><code><span>import</span></code></h2>
Característica | load | import
-- | -- | --
Finalidade | Carregar módulos Hurtip | Importar bibliotecas nativas
Origem | Arquivos .hurtip | Bibliotecas nativas registradas
Sintaxe | load "file.hurtip" | import "library"
Aliases | Namespace do módulo | Alias com as
Execução | Carrega e executa código-fonte | Registra acesso às funcionalidades nativas

<h2><span>Tratamento de Erros</span></h2><p><span>A Hurtip informa erros quando uma biblioteca nativa solicitada não é encontrada ou quando uma função não está disponível na biblioteca importada.</span></p><p><span>Por exemplo, tentar importar uma biblioteca desconhecida produz um erro que identifica o nome da biblioteca.</span></p><h2><span>Documentação Relacionada</span></h2><ul><li><p><a href="Sintaxe-da-Linguagem"><span>Sintaxe da Linguagem</span></a></p></li><li><p><a href="Funcoes"><span>Funções</span></a></p></li><li><p><a href="Arrays-pt-BR"><span>Arrays</span></a></p></li></ul><div><hr></div><p><strong><span>Idioma:</span></strong><span> </span><a href="Modules-and-Imports"><span>English</span></a><span> | Português (Brasil)</span></p># Módulos e Importações

A Hurtip oferece dois mecanismos para trabalhar com código externo: `load` e `import`.

Embora ambos permitam utilizar funcionalidades definidas em outros lugares, eles possuem finalidades diferentes.

- `load` carrega arquivos de código-fonte escritos em Hurtip.
- `import` importa bibliotecas nativas registradas no interpretador.

## Carregando Módulos Hurtip

A instrução `load` permite que um programa carregue e execute outro arquivo de código-fonte Hurtip.

```hurtip id="x6cb2a"
load "modules/greeting.hurtip"
```

Isso permite organizar programas em arquivos separados e reutilizar funcionalidades em diferentes partes de um projeto.

### Exemplo

Considere a seguinte estrutura de arquivos:

```text id="7awp1r"
project/
├── main.hurtip
└── modules/
    └── greeting.hurtip
```

O módulo `greeting.hurtip`:

```hurtip id="u3o3dg"
function greet() {
    view("Hello from a Hurtip module!")
}
```

O arquivo `main.hurtip`:

```hurtip id="9f0hql"
load "modules/greeting.hurtip"

greet()
```

Quando `main.hurtip` é executado, a Hurtip carrega o módulo especificado e disponibiliza suas funções para o programa.

## Importando Bibliotecas Nativas

A instrução `import` permite que um programa acesse bibliotecas nativas registradas no interpretador da Hurtip.

Bibliotecas nativas oferecem funcionalidades implementadas fora dos arquivos de código-fonte Hurtip.

```hurtip id="qz5cc0"
import "math"
```

Após importar uma biblioteca, suas funções podem ser acessadas por meio de seu namespace.

### Exemplo: Biblioteca Math

Atualmente, a Hurtip possui uma biblioteca matemática nativa inicial chamada `math`.

```hurtip id="mby1ed"
import "math"

create result = math.sum(10, 20)

view(result)
```

Saída:

```text id="qmd8gl"
30
```

A função `math.sum()` recebe dois argumentos numéricos e retorna a soma deles.

## Aliases de Importação

Bibliotecas nativas podem ser importadas utilizando um alias com a palavra-chave `as`.

```hurtip id="1rb4c8"
import "math" as mathematics

create result = mathematics.sum(10, 20)

view(result)
```

O alias fornece um namespace alternativo para acessar a biblioteca importada.

## Organização de Namespaces

As funções de bibliotecas nativas são acessadas por meio de seus respectivos namespaces.

Por exemplo:

```hurtip id="lqqk5u"
import "math"

create result = math.sum(10, 20)
```

Essa organização mantém as funcionalidades das bibliotecas agrupadas e ajuda a evitar conflitos de nomes.

## Diferença entre `load` e `import`

| Característica | `load` | `import` |
|---|---|---|
| Finalidade | Carregar módulos Hurtip | Importar bibliotecas nativas |
| Origem | Arquivos `.hurtip` | Bibliotecas nativas registradas |
| Sintaxe | `load "file.hurtip"` | `import "library"` |
| Aliases | Namespace do módulo | Alias com `as` |
| Execução | Carrega e executa código-fonte | Registra acesso às funcionalidades nativas |

## Tratamento de Erros

A Hurtip informa erros quando uma biblioteca nativa solicitada não é encontrada ou quando uma função não está disponível na biblioteca importada.

Por exemplo, tentar importar uma biblioteca desconhecida produz um erro que identifica o nome da biblioteca.

## Documentação Relacionada

- [[Sintaxe da Linguagem](https://github.com/joao01020/Hurtip/wiki/Sintaxe-da-Linguagem)](Sintaxe-da-Linguagem)
- [[Funções](https://github.com/joao01020/Hurtip/wiki/Funcoes)](Funcoes)
- [[Arrays](https://github.com/joao01020/Hurtip/wiki/Arrays-pt-BR)](Arrays-pt-BR)

---

**Idioma:** [[English](https://github.com/joao01020/Hurtip/wiki/Modules-and-Imports)](Modules-and-Imports) | Português (Brasil)