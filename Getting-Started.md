# Getting Started

This page walks you through installing Nova and running your first program.

## Requirements

- **JDK 21+** (OpenJDK or any compatible JDK)

To check your version:

```bash
java -version
```

## Installation

### Option 1: Build from source

```bash
git clone https://github.com/yoyo-awa/nova.git
cd nova
./gradlew installDist
```

This produces a distribution under `build/install/nova/` with a `bin/` launcher and all dependencies in `lib/`.

### Option 2: Single JAR

If you only want a single runnable JAR:

```bash
./gradlew shadowJar
```

The output is `build/libs/nova.jar`.

## Your First Program

Create a file named `hello.nv`:

```nova
println("Hello, Nova!");
var x = 10;
var y = 3;
println("x + y = " + String.of(x + y));
```

### Run with the launcher

```bash
./build/install/nova/bin/nova hello.nv
```

### Or run with the JAR

```bash
java -jar build/libs/nova.jar hello.nv
```

Output:

```
Hello, Nova!
x + y = 13
```

## Passing Arguments

Create `args.nv`:

```nova
var args = getArgs();
println("Count: " + String.of(Array.size(args)));
for (var i = 0; i < Array.size(args); i = i + 1) {
    println("  " + Array.at(args, i));
}
```

Run:

```bash
./build/install/nova/bin/nova args.nv hello world
```

Output:

```
Count: 2
  hello
  world
```

## Your First GUI

Create `gui.nv`:

```nova
GUI.create("Hello NovaGUI", 400, 300, func(gui) {
    gui.add(gui.Label("Enter your name:"));

    var input = gui.TextField("name...");
    gui.add(input);

    var result = gui.Label("");
    gui.add(result);

    var btn = gui.Button("Greet");
    btn.addEvent(func() {
        result.text = "Hello, " + input.text + "!";
    });
    gui.add(btn);

    var exit = gui.Button("Exit");
    exit.addEvent(func() { gui.close(); });
    gui.add(exit);
});
```

Run:

```bash
./build/install/nova/bin/nova gui.nv
```

A window opens. Type a name, click **Greet**, and the label updates.

## Your First File I/O

Create `file.nv`:

```nova
File.open("out.txt", "w", func(f) {
    f.writeLine("Hello");
    f.writeLine("Nova");
});

File.open("out.txt", "r", func(f) {
    println(f.read());
});
```

Run:

```bash
./build/install/nova/bin/nova file.nv
```

Output:

```
Hello
Nova
```

## Next Steps

- [[Syntax]] — full syntax reference
- [[Standard-Library]] — standard library reference
- [[Examples]] — more example programs
- [[FAQ]] — frequently asked questions