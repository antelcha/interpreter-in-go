# Monkey Interpreter

I built this Monkey interpreter in Go following Thorsten Ball's "Writing An Interpreter In Go". I wanted to understand how programming languages actually work, and it has a bunch of cool stuff. Lexer, parser, evaluator, the whole pipeline. It reads source code, turns it into tokens, builds an AST, and then evaluates it. Nothing fancy, just the fundamentals.

The language supports integers, booleans, strings, arrays, and hashes. You can write functions and they're first-class, so you can pass them around, return them, assign them to variables. Closures work too, which was interesting to implement. There's a REPL so you can type code and see it execute immediately. 
## Running the REPL

To run the Monkey interpreter REPL, just use:

```
go run main.go
```

Then type Monkey code and hit Enter to see the result. Press `Ctrl+C` to exit.

The interpreter provides several built-in functions, including `len`, `first`, `last`, `rest`, `push`, and `puts`. Comprehensive error handling is implemented: type mismatches, undefined variables, and similar issues are detected and reported appropriately. Variable bindings are supported through `let` statements, conditional execution is available using `if` and `else` clauses, and functions can return values.

I built the lexer to convert characters into tokens, wrote the parser to construct the AST using recursive descent and operator precedence parsing, and implemented the evaluator to walk the tree and execute code. I handled variable scoping and closures through nested environments. For hash keys, I implemented FNV hashing.

Here's what the language looks like:

```monkey
let add = fn(x, y) { x + y; };
add(5, 10);
```

```
15
```

```monkey
let numbers = [1, 2, 3, 4];
numbers[0];
```

```
1
```

```monkey
let person = {"name": "Monkey", "age": 100};
person["name"];
```

```
Monkey
```

```monkey
let counter = fn() {
    let count = 0;
    return fn() {
        count = count + 1;
        return count;
    };
};

let c = counter();
c();
c();
```

```
1
2
```

The code is straightforward Go, structs for AST nodes, interfaces for the object system, maps for environments and hash tables. It was a fun project to work on and I learned a lot building it.