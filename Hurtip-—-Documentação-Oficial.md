<h1><span>Hurtip</span></h1><p><strong><span>A programming language built around simplicity, clarity and versatility.</span></strong></p><p><span>Hurtip is an experimental programming language designed to make programming more intuitive, expressive and accessible.</span></p><p><span>Built with C++, Hurtip provides a clean and approachable syntax while developing the foundations for a flexible and extensible programming language.</span></p><p><span>The project is driven by the idea that programming should be easier to understand without sacrificing the ability to build powerful software.</span></p><div><hr></div><h2><span>Overview</span></h2><p><span>Hurtip is an independent programming language project developed from the ground up.</span></p><p><span>Its architecture consists of a lexer, parser, abstract syntax tree (AST) and interpreter, forming the foundation of its execution model.</span></p><p><span>The language currently supports variables, expressions, operators, control flow, functions, modules and native library imports.</span></p><h3><span>Core Principles</span></h3><ul><li><p><strong><span>Simplicity:</span></strong><span> A syntax that is intuitive and easy to understand.</span></p></li><li><p><strong><span>Clarity:</span></strong><span> Code should be readable, expressive and consistent.</span></p></li><li><p><strong><span>Versatility:</span></strong><span> A foundation capable of supporting different programming applications.</span></p></li><li><p><strong><span>Extensibility:</span></strong><span> An architecture designed to evolve over time.</span></p></li><li><p><strong><span>Accessibility:</span></strong><span> Making programming more approachable for beginners and experienced developers alike.</span></p></li></ul><div><hr></div><h2><span>Language Features</span></h2><p><span>Hurtip currently supports:</span></p><ul><li><p><span>Custom lexer and parser.</span></p></li><li><p><span>Abstract Syntax Tree (AST).</span></p></li><li><p><span>Tree-walking interpreter.</span></p></li><li><p><span>Variable declarations using </span><code><span>create</span></code><span>.</span></p></li><li><p><span>String, numeric and boolean values.</span></p></li><li><p><span>Arithmetic, comparison and logical operators.</span></p></li><li><p><span>Short-circuit logical evaluation.</span></p></li><li><p><span>Conditional statements using </span><code><span>if</span></code><span> and </span><code><span>else</span></code><span>.</span></p></li><li><p><code><span>while</span></code><span> loops.</span></p></li><li><p><code><span>break</span></code><span> and </span><code><span>continue</span></code><span> statements.</span></p></li><li><p><span>Functions, parameters and return values.</span></p></li><li><p><span>Recursive function calls.</span></p></li><li><p><span>Block scopes.</span></p></li><li><p><span>Source file loading using </span><code><span>load</span></code><span>.</span></p></li><li><p><span>Module aliases using </span><code><span>as</span></code><span>.</span></p></li><li><p><span>Relative module paths.</span></p></li><li><p><span>Module caching and circular dependency detection.</span></p></li><li><p><span>Native library imports using </span><code><span>import</span></code><span>.</span></p></li><li><p><span>Native mathematical library.</span></p></li><li><p><span>Argument and type validation for native functions.</span></p></li><li><p><span>Automated lexer and parser tests.</span></p></li></ul><h3><span>Standard Library</span></h3><p><span>Hurtip provides a native library registration system through </span><code><span>registerStandardLibraries()</span></code><span>.</span></p><p><span>The current mathematical library includes:</span></p><pre><code><span>import math

view(math.sum(10, 20))</span></code></pre><h3><span>Source File Loading</span></h3><p><span>The </span><code><span>load</span></code><span> statement allows loading other Hurtip source files.</span></p><p><span>It supports aliases, relative paths, caching and circular dependency detection.</span></p><h3><span>Native Library Imports</span></h3><p><span>The </span><code><span>import</span></code><span> statement provides access to native libraries registered in the interpreter.</span></p><p><span>Native imports are distinct from </span><code><span>load</span></code><span>, which loads external </span><code><span>.hurtip</span></code><span> source files.</span></p><div><hr></div><h2><span>Architecture</span></h2><p><span>Hurtip is implemented in C++17 and organized into independent components.</span></p><p><span>The execution pipeline follows this structure:</span></p>
Component | Responsibility
-- | --
Lexer | Converts source code into tokens.
Parser | Analyzes tokens and builds the AST.
AST | Represents the program structure.
Interpreter | Executes the parsed program.
Standard Libraries | Provide native language functionality.
Tests | Validate lexer and parser behavior.

<p><span>O interpretador utiliza um modelo de execução baseado em Tree-Walking.</span></p><div><hr></div><h2><span>Primeiros Passos</span></h2><p><span>A Hurtip está atualmente em desenvolvimento ativo.</span></p><p><span>Clone o repositório:</span></p><pre><code><span>git clone https://github.com/joao01020/Hurtip.git
cd Hurtip</span></code></pre><p><span>Compile o projeto utilizando CMake:</span></p><pre><code><span>cmake -S . -B build
cmake --build build</span></code></pre><p><span>Execute o interpretador com um arquivo-fonte </span><code><span>.hurtip</span></code><span>:</span></p><pre><code><span>./build/hurtip seu_arquivo.hurtip</span></code></pre><div><hr></div><h2><span>Estado do Desenvolvimento</span></h2><p><span>A Hurtip é uma linguagem de programação experimental em desenvolvimento ativo.</span></p><p><span>Sua implementação atual conta com interpretador funcional, Lexer, Parser, AST, estruturas de controle, funções, carregamento de arquivos-fonte e importação de bibliotecas nativas.</span></p><p><span>Algumas funcionalidades ainda estão em desenvolvimento, incluindo importação dinâmica de bibliotecas de terceiros, isolamento completo de variáveis entre módulos e captura de ambientes léxicos para closures.</span></p><p><span>O projeto continua evoluindo por meio de melhorias no interpretador, parser, bibliotecas padrão e infraestrutura de testes.</span></p><div><hr></div><h2><span>Roteiro de Desenvolvimento</span></h2><p><span>As prioridades de desenvolvimento incluem:</span></p><ul><li><p><span>Aprimoramento do interpretador e do parser.</span></p></li><li><p><span>Expansão da biblioteca padrão.</span></p></li><li><p><span>Evolução do sistema de módulos e importações.</span></p></li><li><p><span>Melhorias no tratamento de erros e mensagens de diagnóstico.</span></p></li><li><p><span>Expansão dos testes automatizados.</span></p></li><li><p><span>Desenvolvimento de uma documentação completa da linguagem.</span></p></li><li><p><span>Exploração de futuras capacidades de compilação e otimização.</span></p></li><li><p><span>Expansão da linguagem para novos domínios de programação.</span></p></li></ul><p><span>O roteiro de desenvolvimento poderá ser atualizado conforme a evolução do projeto.</span></p><div><hr></div><h2><span>Como Contribuir</span></h2><p><span>Contribuições, sugestões, relatos de problemas e discussões são bem-vindos.</span></p><p><span>Desenvolvedores interessados no projeto podem contribuir por meio de:</span></p><ul><li><p><span>Relato de erros e problemas.</span></p></li><li><p><span>Sugestões de melhorias para a linguagem.</span></p></li><li><p><span>Aprimoramento da documentação.</span></p></li><li><p><span>Criação e expansão de testes.</span></p></li><li><p><span>Contribuições para o interpretador e as bibliotecas padrão.</span></p></li></ul><p><span>Antes de enviar alterações, consulte as diretrizes de contribuição do projeto.</span></p><div><hr></div><h2><span>Licença</span></h2><p><span>A Hurtip é distribuída sob a licença MIT.</span></p><p><span>Essa licença permite que desenvolvedores utilizem, estudem, modifiquem, distribuam e comercializem o software, respeitando os termos estabelecidos pela licença.</span></p><p><span>Consulte o arquivo </span><a href="https://github.com/joao01020/Hurtip/blob/main/LICENSE"><span>LICENSE</span></a><span> para acessar o texto completo da licença.</span></p><div><hr></div><h2><span>Links</span></h2><ul><li><p><strong><span>Código-fonte:</span></strong><span> </span><a href="https://github.com/joao01020/Hurtip"><span>Repositório no GitHub</span></a></p></li><li><p><strong><span>Documentação:</span></strong><span> </span><a href="https://github.com/joao01020/Hurtip/wiki"><span>Wiki do GitHub</span></a></p></li><li><p><strong><span>Problemas e sugestões:</span></strong><span> </span><a href="https://github.com/joao01020/Hurtip/issues"><span>Reportar um erro ou sugerir uma funcionalidade</span></a></p></li><li><p><strong><span>Licença:</span></strong><span> </span><a href="https://github.com/joao01020/Hurtip/blob/main/LICENSE"><span>MIT License</span></a></p></li></ul><div><hr></div><p><strong><span>Hurtip — Simplicidade não é uma limitação. É um fundamento.</span></strong></p># Hurtip

**A programming language built around simplicity, clarity and versatility.**

Hurtip is an experimental programming language designed to make programming more intuitive, expressive and accessible.

Built with C++, Hurtip provides a clean and approachable syntax while developing the foundations for a flexible and extensible programming language.

The project is driven by the idea that programming should be easier to understand without sacrificing the ability to build powerful software.

---

## Overview

Hurtip is an independent programming language project developed from the ground up.

Its architecture consists of a lexer, parser, abstract syntax tree (AST) and interpreter, forming the foundation of its execution model.

The language currently supports variables, expressions, operators, control flow, functions, modules and native library imports.

### Core Principles

- **Simplicity:** A syntax that is intuitive and easy to understand.
- **Clarity:** Code should be readable, expressive and consistent.
- **Versatility:** A foundation capable of supporting different programming applications.
- **Extensibility:** An architecture designed to evolve over time.
- **Accessibility:** Making programming more approachable for beginners and experienced developers alike.

---

## Language Features

Hurtip currently supports:

- Custom lexer and parser.
- Abstract Syntax Tree (AST).
- Tree-walking interpreter.
- Variable declarations using `create`.
- String, numeric and boolean values.
- Arithmetic, comparison and logical operators.
- Short-circuit logical evaluation.
- Conditional statements using `if` and `else`.
- `while` loops.
- `break` and `continue` statements.
- Functions, parameters and return values.
- Recursive function calls.
- Block scopes.
- Source file loading using `load`.
- Module aliases using `as`.
- Relative module paths.
- Module caching and circular dependency detection.
- Native library imports using `import`.
- Native mathematical library.
- Argument and type validation for native functions.
- Automated lexer and parser tests.

### Standard Library

Hurtip provides a native library registration system through `registerStandardLibraries()`.

The current mathematical library includes:

```hurtip
import math

view(math.sum(10, 20))
```

### Source File Loading

The `load` statement allows loading other Hurtip source files.

It supports aliases, relative paths, caching and circular dependency detection.

### Native Library Imports

The `import` statement provides access to native libraries registered in the interpreter.

Native imports are distinct from `load`, which loads external `.hurtip` source files.

---

## Architecture

Hurtip is implemented in C++17 and organized into independent components.

The execution pipeline follows this structure:

| Component | Responsibility |
|---|---|
| Lexer | Converts source code into tokens. |
| Parser | Analyzes tokens and builds the AST. |
| AST | Represents the program structure. |
| Interpreter | Executes the parsed program. |
| Standard Libraries | Provide native language functionality. |
| Tests | Validate lexer and parser behavior. |

The interpreter uses a tree-walking execution model.

---

## Getting Started

Hurtip is currently under active development.

Clone the repository:

```bash
git clone https://github.com/joao01020/Hurtip.git
cd Hurtip
```

Build the project using CMake:

```bash
cmake -S . -B build
cmake --build build
```

Run the interpreter with a `.hurtip` source file:

```bash
./build/hurtip your_file.hurtip
```

---

## Development Status

Hurtip is an experimental programming language under active development.

Its current implementation includes a functional interpreter, lexer, parser, AST, control flow, functions, source file loading and native library imports.

Some capabilities are still under development, including dynamic third-party library imports, complete module variable isolation and lexical environment capture for closures.

The project continues to evolve through improvements to its interpreter, parser, standard libraries and testing infrastructure.

---

## Project Roadmap

Development priorities include:

- Improving the interpreter and parser.
- Expanding the standard library.
- Evolving the module and import system.
- Improving error handling and diagnostics.
- Expanding automated testing.
- Developing comprehensive language documentation.
- Exploring future compilation and optimization capabilities.
- Expanding the language into new programming domains.

The roadmap is subject to change as the project evolves.

---

## Contributing

Contributions, suggestions, bug reports and discussions are welcome.

Developers interested in the project can contribute by:

- Reporting bugs.
- Suggesting language improvements.
- Improving documentation.
- Writing tests.
- Contributing to the interpreter and standard libraries.

Please review the project's contribution guidelines before submitting changes.

---

## License

Hurtip is distributed under the MIT License.

This license allows developers to use, study, modify, distribute and commercially use the software, subject to its terms.

See the [[LICENSE](https://github.com/joao01020/Hurtip/blob/main/LICENSE)](https://github.com/joao01020/Hurtip/blob/main/LICENSE) file for the complete license text.

---

## Links

- **Source Code:** [[GitHub Repository](https://github.com/joao01020/Hurtip)](https://github.com/joao01020/Hurtip)
- **Documentation:** [[GitHub Wiki](https://github.com/joao01020/Hurtip/wiki)](https://github.com/joao01020/Hurtip/wiki)
- **Issues:** [[Report a Bug or Suggest a Feature](https://github.com/joao01020/Hurtip/issues)](https://github.com/joao01020/Hurtip/issues)
- **License:** [[MIT License](https://github.com/joao01020/Hurtip/blob/main/LICENSE)](https://github.com/joao01020/Hurtip/blob/main/LICENSE)

---

**Hurtip — Simplicity is not a limitation. It's a foundation.**

---

# Hurtip

**Uma linguagem de programação construída em torno da simplicidade, clareza e versatilidade.**

Hurtip é uma linguagem de programação experimental desenvolvida para tornar a programação mais intuitiva, expressiva e acessível.

Construída em C++, a Hurtip oferece uma sintaxe limpa e fácil de compreender, enquanto desenvolve as bases para uma linguagem de programação flexível e extensível.

O projeto é guiado pela ideia de que programar deve ser mais fácil de compreender, sem abrir mão da capacidade de desenvolver softwares poderosos.

---

## Visão Geral

Hurtip é um projeto independente de linguagem de programação, desenvolvido do zero.

Sua arquitetura é composta por um analisador léxico (Lexer), analisador sintático (Parser), árvore sintática abstrata (AST) e interpretador, formando a base do seu modelo de execução.

Atualmente, a linguagem oferece suporte a variáveis, expressões, operadores, estruturas de controle, funções, módulos e importação de bibliotecas nativas.

### Princípios Fundamentais

- **Simplicidade:** Uma sintaxe intuitiva e fácil de compreender.
- **Clareza:** O código deve ser legível, expressivo e consistente.
- **Versatilidade:** Uma base capaz de atender a diferentes aplicações de programação.
- **Extensibilidade:** Uma arquitetura preparada para evoluir ao longo do tempo.
- **Acessibilidade:** Tornar a programação mais acessível tanto para iniciantes quanto para desenvolvedores experientes.

---

## Recursos da Linguagem

Atualmente, a Hurtip oferece suporte a:

- Analisador léxico (Lexer) próprio.
- Analisador sintático (Parser) próprio.
- Árvore Sintática Abstrata (AST).
- Interpretador baseado em execução direta da árvore sintática (Tree-Walking Interpreter).
- Declaração de variáveis utilizando `create`.
- Valores do tipo string, numérico e booleano.
- Operadores aritméticos, de comparação e lógicos.
- Avaliação lógica com curto-circuito.
- Estruturas condicionais utilizando `if` e `else`.
- Laços de repetição `while`.
- Instruções `break` e `continue`.
- Funções, parâmetros e valores de retorno.
- Chamadas recursivas de funções.
- Escopos de blocos.
- Carregamento de arquivos-fonte utilizando `load`.
- Aliases para módulos utilizando `as`.
- Caminhos relativos para módulos.
- Cache de módulos e detecção de dependências circulares.
- Importação de bibliotecas nativas utilizando `import`.
- Biblioteca matemática nativa.
- Validação de argumentos e tipos em funções nativas.
- Testes automatizados para o Lexer e Parser.

### Biblioteca Padrão

A Hurtip possui um sistema centralizado de registro de bibliotecas nativas por meio de `registerStandardLibraries()`.

A biblioteca matemática atualmente inclui:

```hurtip
import math

view(math.sum(10, 20))
```

### Carregamento de Arquivos-Fonte

A instrução `load` permite carregar outros arquivos-fonte da Hurtip.

O sistema oferece suporte a aliases, caminhos relativos, cache e detecção de dependências circulares.

### Importação de Bibliotecas Nativas

A instrução `import` permite acessar bibliotecas nativas registradas no interpretador.

A importação nativa é diferente de `load`, que carrega arquivos externos com a extensão `.hurtip`.

---

## Arquitetura

A Hurtip é implementada em C++17 e organizada em componentes independentes.

O fluxo de execução segue esta estrutura:

| Componente | Responsabilidade |
|---|---|
| Lexer | Converte o código-fonte em tokens. |
| Parser | Analisa os tokens e constrói a AST. |
| AST | Representa a estrutura do programa. |
| Interpreter | Executa o programa analisado. |
| Standard Libraries | Disponibilizam funcionalidades nativas da linguagem. |
| Tests | Validam o comportamento do Lexer e Parser. |

O interpretador utiliza um modelo de execução baseado em Tree-Walking.

---

## Primeiros Passos

A Hurtip está atualmente em desenvolvimento ativo.

Clone o repositório:

```bash
git clone https://github.com/joao01020/Hurtip.git
cd Hurtip
```

Compile o projeto utilizando CMake:

```bash
cmake -S . -B build
cmake --build build
```

Execute o interpretador com um arquivo-fonte `.hurtip`:

```bash
./build/hurtip seu_arquivo.hurtip
```

---

## Estado do Desenvolvimento

A Hurtip é uma linguagem de programação experimental em desenvolvimento ativo.

Sua implementação atual conta com interpretador funcional, Lexer, Parser, AST, estruturas de controle, funções, carregamento de arquivos-fonte e importação de bibliotecas nativas.

Algumas funcionalidades ainda estão em desenvolvimento, incluindo importação dinâmica de bibliotecas de terceiros, isolamento completo de variáveis entre módulos e captura de ambientes léxicos para closures.

O projeto continua evoluindo por meio de melhorias no interpretador, parser, bibliotecas padrão e infraestrutura de testes.

---

## Roteiro de Desenvolvimento

As prioridades de desenvolvimento incluem:

- Aprimoramento do interpretador e do parser.
- Expansão da biblioteca padrão.
- Evolução do sistema de módulos e importações.
- Melhorias no tratamento de erros e mensagens de diagnóstico.
- Expansão dos testes automatizados.
- Desenvolvimento de uma documentação completa da linguagem.
- Exploração de futuras capacidades de compilação e otimização.
- Expansão da linguagem para novos domínios de programação.

O roteiro de desenvolvimento poderá ser atualizado conforme a evolução do projeto.

---

## Como Contribuir

Contribuições, sugestões, relatos de problemas e discussões são bem-vindos.

Desenvolvedores interessados no projeto podem contribuir por meio de:

- Relato de erros e problemas.
- Sugestões de melhorias para a linguagem.
- Aprimoramento da documentação.
- Criação e expansão de testes.
- Contribuições para o interpretador e as bibliotecas padrão.

Antes de enviar alterações, consulte as diretrizes de contribuição do projeto.

---

## Licença

A Hurtip é distribuída sob a licença MIT.

Essa licença permite que desenvolvedores utilizem, estudem, modifiquem, distribuam e comercializem o software, respeitando os termos estabelecidos pela licença.

Consulte o arquivo [[LICENSE](https://github.com/joao01020/Hurtip/blob/main/LICENSE)](https://github.com/joao01020/Hurtip/blob/main/LICENSE) para acessar o texto completo da licença.

---

## Links

- **Código-fonte:** [[Repositório no GitHub](https://github.com/joao01020/Hurtip)](https://github.com/joao01020/Hurtip)
- **Documentação:** [[Wiki do GitHub](https://github.com/joao01020/Hurtip/wiki)](https://github.com/joao01020/Hurtip/wiki)
- **Problemas e sugestões:** [[Reportar um erro ou sugerir uma funcionalidade](https://github.com/joao01020/Hurtip/issues)](https://github.com/joao01020/Hurtip/issues)
- **Licença:** [[MIT License](https://github.com/joao01020/Hurtip/blob/main/LICENSE)](https://github.com/joao01020/Hurtip/blob/main/LICENSE)

---

**Hurtip — Simplicidade não é uma limitação. É um fundamento.**