# Getting Started

Welcome to Hurtip!

This guide will help you get started with the Hurtip programming language, from setting up the development environment to running your first program.

## Requirements

Before building Hurtip, make sure you have the following tools installed:

- A C++17-compatible compiler, such as GCC or G++.
- CMake.
- Git.
- A terminal.

## Getting the Source Code

Clone the official Hurtip repository:

```bash
git clone https://github.com/joao01020/Hurtip.git
```

Enter the project directory:

```bash
cd Hurtip
```

## Building Hurtip

Configure the project using CMake:

```bash
cmake -S . -B build
```

Build the project:

```bash
cmake --build build -j$(nproc)
```

After a successful build, the executable will be available in the `build` directory.

## Running Your First Program

Create a file named `hello.hurtip`:

```hurtip
view("Hello, Hurtip!")
```

Run the program:

```bash
./build/hurtip hello.hurtip
```

Expected output:

```text
Hello, Hurtip!
```

## Running an Example

The repository includes example programs that demonstrate Hurtip features.

For example:

```bash
./build/hurtip examples/main.hurtip
```

## Running Tests

Hurtip uses CTest for automated testing.

Run the test suite with:

```bash
ctest --test-dir build --output-on-failure
```

## Using the Development Script

The repository also provides a `dev.sh` helper script.

Build the project:

```bash
./dev.sh build
```

Run the tests:

```bash
./dev.sh test
```

Execute a Hurtip program:

```bash
./dev.sh run examples/main.hurtip
```

## Next Steps

After setting up Hurtip, explore the language documentation:

- [[Language Syntax](https://github.com/joao01020/Hurtip/wiki/Language-Syntax)](Language-Syntax)
- [[Functions](https://github.com/joao01020/Hurtip/wiki/Functions)](Functions)
- [[Arrays](https://github.com/joao01020/Hurtip/wiki/Arrays)](Arrays)
- [[Modules and Imports](https://github.com/joao01020/Hurtip/wiki/Modules-and-Imports)](Modules-and-Imports)

---

**Language:** English | [[Português (Brasil)](https://github.com/joao01020/Hurtip/wiki/Primeiros-Passos)](Primeiros-Passos)