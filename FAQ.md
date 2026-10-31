# FAQ

Frequently asked questions about Nova.

## What is Nova?

Nova is a small, dynamic programming language written in Kotlin, running on the JVM. It is designed as a learning project to explore how programming languages are built — from lexing and parsing to interpretation.

## Is Nova production-ready?

No. Nova is a personal learning project. It is not recommended for production use. It lacks many features found in mature languages, such as a module system, generics, concurrency, and a rich ecosystem.

## What features does Nova support?

- Variables (`var`), functions (`func`), namespaces (`namespace`)
- Constants (`const var`)
- For-each iteration (`for n = list[$]`)
- Classes, inheritance, access modifiers (`private` / `public`), `super`
- Closures, anonymous functions, recursion
- Arrays, Maps, Pairs
- Exception handling (`try` / `catch`)
- String interpolation (`{{...}}`)
- Pipelines (`|>`)
- Console colors (`Colors`, `colorize`)
- GUI (based on Swing)
- File I/O (callback style)
- Command-line arguments (`getArgs()`)

See [[Syntax]] for details.

## How do I install Nova?

You need **JDK 21+**. Then:

```bash
git clone https://github.com/yoyo/nova.git
cd nova
./gradlew installDist
```

See [[Getting-Started]] for more.

## How do I run a Nova program?

With the launcher:

```bash
./build/install/nova/bin/nova hello.nv
```

Or with the single JAR:

```bash
java -jar build/libs/nova.jar hello.nv
```

## How do I build the single JAR?

```bash
./gradlew shadowJar
```

The output is `build/libs/nova.jar`.

## How do I pass arguments to a Nova program?

```bash
./build/install/nova/bin/nova script.nv hello world
```

Inside the program:

```nova
var args = getArgs();
Array.at(args, 0)   // "hello"
Array.at(args, 1)   // "world"
```

## Does Nova support `import`?

No. Nova does not have a module system. All code must be in a single file.

## Does Nova support generics?

No. Nova is dynamically typed, so generics are not needed.

## Does Nova support concurrency?

No. Nova does not have threads, async/await, or coroutines.

## Why is there no `new` keyword?

Nova uses `var` to declare variables:

```nova
var x = 10;
```

Objects are created by calling the class directly:

```nova
var p = Point(3, 4);
```

## Why does `class Animal -> Dog` only write one parent?

Because the inheritance chain is resolved at runtime. `Dog` inherits from `Animal`. If you later define `class Dog -> Puppy`, `Puppy` inherits from `Dog`, which inherits from `Animal` — all automatically.

## What is `{{...}}` in a string?

String interpolation:

```nova
var name = "Nova";
println("Hello, {{name}}!");   // "Hello, Nova!"
```

Any expression can go inside `{{...}}`.

## What is `|>`?

The pipeline operator. It passes the left-hand value to the right-hand side:

```nova
"  hello  " |> String.strip |> String.upper
// "HELLO"
```

See [[Syntax]] for details.

## Can I use Nova in production?

No. Nova is a learning project. Use a mature language for production.

## How can I contribute?

Nova is a personal project. If you find a bug or want to suggest a feature, open an issue on the [GitHub repository](https://github.com/yoyo/nova).

## What license is Nova under?

MIT. See the `LICENSE` file in the repository.