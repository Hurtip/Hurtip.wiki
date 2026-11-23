<h1><span>Modules and Imports</span></h1><p><span>Hurtip provides two mechanisms for working with external code: </span><code><span>load</span></code><span> and </span><code><span>import</span></code><span>.</span></p><p><span>Although both allow programs to use functionality defined elsewhere, they serve different purposes.</span></p><ul><li><p><code><span>load</span></code><span> loads source files written in Hurtip.</span></p></li><li><p><code><span>import</span></code><span> imports native libraries registered in the interpreter.</span></p></li></ul><h2><span>Loading Hurtip Modules</span></h2><p><span>The </span><code><span>load</span></code><span> statement allows a program to load and execute another Hurtip source file.</span></p><pre><code><span>load "modules/greeting.hurtip"</span></code></pre><p><span>This allows programs to organize code into separate files and reuse functionality across different parts of a project.</span></p><h3><span>Example</span></h3><p><span>Suppose the project contains the following files:</span></p><pre><code><span>project/
├── main.hurtip
└── modules/
    └── greeting.hurtip</span></code></pre><p><span>The </span><code><span>greeting.hurtip</span></code><span> module:</span></p><pre><code><span>function greet() {
    view("Hello from a Hurtip module!")
}</span></code></pre><p><span>The </span><code><span>main.hurtip</span></code><span> file:</span></p><pre><code><span>load "modules/greeting.hurtip"

greet()</span></code></pre><p><span>When </span><code><span>main.hurtip</span></code><span> is executed, Hurtip loads the specified module and makes its functions available to the program.</span></p><h2><span>Importing Native Libraries</span></h2><p><span>The </span><code><span>import</span></code><span> statement allows a program to access native libraries registered in the Hurtip interpreter.</span></p><p><span>Native libraries provide functionality implemented outside Hurtip source files.</span></p><pre><code><span>import "math"</span></code></pre><p><span>After importing a library, its functions can be accessed through its namespace.</span></p><h3><span>Example: Math Library</span></h3><p><span>Hurtip currently includes an initial native mathematical library named </span><code><span>math</span></code><span>.</span></p><pre><code><span>import "math"

create result = math.sum(10, 20)

view(result)</span></code></pre><p><span>Output:</span></p><pre><code><span>30</span></code></pre><p><span>The </span><code><span>math.sum()</span></code><span> function receives two numeric arguments and returns their sum.</span></p><h2><span>Import Aliases</span></h2><p><span>Native libraries can be imported using an alias with the </span><code><span>as</span></code><span> keyword.</span></p><pre><code><span>import "math" as mathematics

create result = mathematics.sum(10, 20)

view(result)</span></code></pre><p><span>The alias provides an alternative namespace for accessing the imported library.</span></p><h2><span>Namespace Organization</span></h2><p><span>Native library functions are accessed through their respective namespaces.</span></p><p><span>For example:</span></p><pre><code><span>import "math"

create result = math.sum(10, 20)</span></code></pre><p><span>This keeps library functionality organized and helps avoid naming conflicts.</span></p><h2><span>Difference Between </span><code><span>load</span></code><span> and </span><code><span>import</span></code></h2>
Feature | load | import
-- | -- | --
Purpose | Load Hurtip source modules | Import native libraries
Source | .hurtip files | Registered native libraries
Syntax | load "file.hurtip" | import "library"
Aliases | Module namespace | as alias
Execution | Loads and executes source code | Registers access to native functionality

<h2><span>Error Handling</span></h2><p><span>Hurtip reports errors when a requested native library cannot be found or when an imported library function is unavailable.</span></p><p><span>For example, attempting to import an unknown library produces an error identifying the library name.</span></p><h2><span>Related Documentation</span></h2><ul><li><p><a href="Language-Syntax"><span>Language Syntax</span></a></p></li><li><p><a href="Functions"><span>Functions</span></a></p></li><li><p><a href="Arrays"><span>Arrays</span></a></p></li></ul><div><hr></div><p><strong><span>Language:</span></strong><span> English | </span><a href="Modulos-e-Importacoes"><span>Português (Brasil)</span></a></p># Modules and Imports

Hurtip provides two mechanisms for working with external code: `load` and `import`.

Although both allow programs to use functionality defined elsewhere, they serve different purposes.

- `load` loads source files written in Hurtip.
- `import` imports native libraries registered in the interpreter.

## Loading Hurtip Modules

The `load` statement allows a program to load and execute another Hurtip source file.

```hurtip
load "modules/greeting.hurtip"
```

This allows programs to organize code into separate files and reuse functionality across different parts of a project.

### Example

Suppose the project contains the following files:

```text
project/
├── main.hurtip
└── modules/
    └── greeting.hurtip
```

The `greeting.hurtip` module:

```hurtip
function greet() {
    view("Hello from a Hurtip module!")
}
```

The `main.hurtip` file:

```hurtip
load "modules/greeting.hurtip"

greet()
```

When `main.hurtip` is executed, Hurtip loads the specified module and makes its functions available to the program.

## Importing Native Libraries

The `import` statement allows a program to access native libraries registered in the Hurtip interpreter.

Native libraries provide functionality implemented outside Hurtip source files.

```hurtip
import "math"
```

After importing a library, its functions can be accessed through its namespace.

### Example: Math Library

Hurtip currently includes an initial native mathematical library named `math`.

```hurtip
import "math"

create result = math.sum(10, 20)

view(result)
```

Output:

```text
30
```

The `math.sum()` function receives two numeric arguments and returns their sum.

## Import Aliases

Native libraries can be imported using an alias with the `as` keyword.

```hurtip
import "math" as mathematics

create result = mathematics.sum(10, 20)

view(result)
```

The alias provides an alternative namespace for accessing the imported library.

## Namespace Organization

Native library functions are accessed through their respective namespaces.

For example:

```hurtip
import "math"

create result = math.sum(10, 20)
```

This keeps library functionality organized and helps avoid naming conflicts.

## Difference Between `load` and `import`

| Feature | `load` | `import` |
|---|---|---|
| Purpose | Load Hurtip source modules | Import native libraries |
| Source | `.hurtip` files | Registered native libraries |
| Syntax | `load "file.hurtip"` | `import "library"` |
| Aliases | Module namespace | `as` alias |
| Execution | Loads and executes source code | Registers access to native functionality |

## Error Handling

Hurtip reports errors when a requested native library cannot be found or when an imported library function is unavailable.

For example, attempting to import an unknown library produces an error identifying the library name.

## Related Documentation

- [[Language Syntax](https://github.com/joao01020/Hurtip/wiki/Language-Syntax)](Language-Syntax)
- [[Functions](https://github.com/joao01020/Hurtip/wiki/Functions)](Functions)
- [[Arrays](https://github.com/joao01020/Hurtip/wiki/Arrays)](Arrays)

---

**Language:** English | [[Português (Brasil)](https://github.com/joao01020/Hurtip/wiki/Modulos-e-Importacoes)](Modulos-e-Importacoes)