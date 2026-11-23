# Primeiros Passos

Bem-vindo à Hurtip!

Este guia ajudará você a começar a utilizar a linguagem de programação Hurtip, desde a configuração do ambiente de desenvolvimento até a execução do seu primeiro programa.

## Requisitos

Antes de compilar a Hurtip, certifique-se de ter as seguintes ferramentas instaladas:

- Um compilador compatível com C++17, como GCC ou G++.
- CMake.
- Git.
- Um terminal.

## Obtendo o Código-Fonte

Clone o repositório oficial da Hurtip:

```bash id="9c3skh"
git clone https://github.com/joao01020/Hurtip.git
```

Entre no diretório do projeto:

```bash id="df3lsp"
cd Hurtip
```

## Compilando a Hurtip

Configure o projeto utilizando CMake:

```bash id="s9p8wt"
cmake -S . -B build
```

Compile o projeto:

```bash id="xv5d1k"
cmake --build build -j$(nproc)
```

Após uma compilação bem-sucedida, o executável estará disponível no diretório `build`.

## Executando Seu Primeiro Programa

Crie um arquivo chamado `hello.hurtip`:

```hurtip id="b9v4uk"
view("Hello, Hurtip!")
```

Execute o programa:

```bash id="cq4txe"
./build/hurtip hello.hurtip
```

Saída esperada:

```text id="t5vy5c"
Hello, Hurtip!
```

## Executando um Exemplo

O repositório contém programas de exemplo que demonstram os recursos da Hurtip.

Por exemplo:

```bash id="5e0cr3"
./build/hurtip examples/main.hurtip
```

## Executando os Testes

A Hurtip utiliza CTest para executar testes automatizados.

Execute a suíte de testes com:

```bash id="m5z3wn"
ctest --test-dir build --output-on-failure
```

## Utilizando o Script de Desenvolvimento

O repositório também disponibiliza um script auxiliar chamado `dev.sh`.

Compile o projeto:

```bash id="8y4hzt"
./dev.sh build
```

Execute os testes:

```bash id="n2vzkw"
./dev.sh test
```

Execute um programa Hurtip:

```bash id="x4j6qp"
./dev.sh run examples/main.hurtip
```

## Próximos Passos

Após configurar a Hurtip, explore a documentação da linguagem:

- [[Sintaxe da Linguagem](https://github.com/joao01020/Hurtip/wiki/Sintaxe-da-Linguagem)](Sintaxe-da-Linguagem)
- [[Funções](https://github.com/joao01020/Hurtip/wiki/Funcoes)](Funcoes)
- [[Arrays](https://github.com/joao01020/Hurtip/wiki/Arrays-pt-BR)](Arrays-pt-BR)
- [[Módulos e Importações](https://github.com/joao01020/Hurtip/wiki/Modulos-e-Importacoes)](Modulos-e-Importacoes)

---

**Idioma:** [[English](https://github.com/joao01020/Hurtip/wiki/Getting-Started)](Getting-Started) | Português (Brasil)