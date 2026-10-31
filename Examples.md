# Examples

A collection of Nova programs to help you get familiar with the language. For full syntax, see [[Syntax]]. For the standard library, see [[Standard-Library]].

## Hello World

```nova
println("Hello, Nova!");
```

## Arithmetic and Variables

```nova
var x = 10;
var y = 3;

println("x + y = " + String.of(x + y));    // 13
println("x - y = " + String.of(x - y));    // 7
println("x * y = " + String.of(x * y));    // 30
println("x / y = " + String.of(x / y));    // 3
println("x % y = " + String.of(x % y));    // 1
println("10.0 / 3 = " + String.of(10.0 / 3)); // 3.333...
```

## FizzBuzz

```nova
for (var i = 1; i <= 30; i = i + 1) {
    if (i % 15 == 0) {
        println("FizzBuzz");
    } else if (i % 3 == 0) {
        println("Fizz");
    } else if (i % 5 == 0) {
        println("Buzz");
    } else {
        println(String.of(i));
    }
}
```

## Factorial (Recursion)

```nova
func factorial(n) {
    if (n <= 1) {
        return 1;
    }
    return n * factorial(n - 1);
}

println(String.of(factorial(5)));    // 120
println(String.of(factorial(10)));   // 3628800
```

## Fibonacci (Recursion)

```nova
func fib(n) {
    if (n < 2) {
        return n;
    }
    return fib(n - 1) + fib(n - 2);
}

for (var i = 0; i <= 10; i = i + 1) {
    println("fib(" + String.of(i) + ") = " + String.of(fib(i)));
}
```

## Counter (Closure)

```nova
func makeCounter() {
    var count = 0;
    return func() {
        count = count + 1;
        return count;
    };
}

var c1 = makeCounter();
var c2 = makeCounter();

println(String.of(c1()));   // 1
println(String.of(c1()));   // 2
println(String.of(c1()));   // 3
println(String.of(c2()));   // 1
```

## Adder Factory (Closure)

```nova
func makeAdder(n) {
    return func(x) {
        return x + n;
    };
}

var add5 = makeAdder(5);
var add10 = makeAdder(10);

println(String.of(add5(3)));    // 8
println(String.of(add10(3)));   // 13
```

## Bubble Sort

```nova
func bubbleSort(a) {
    var n = Array.size(a);
    for (var i = 0; i < n - 1; i = i + 1) {
        for (var j = 0; j < n - 1 - i; j = j + 1) {
            if (a[j] > a[j + 1]) {
                var tmp = a[j];
                a[j] = a[j + 1];
                a[j + 1] = tmp;
            }
        }
    }
    return a;
}

var arr = [64, 34, 25, 12, 22, 11, 90];
println("Before: " + String.of(arr));
bubbleSort(arr);
println("After:  " + String.of(arr));
```

## Prime Sieve

```nova
func isPrime(n) {
    if (n < 2) { return false; }
    var d = 2;
    while (d * d <= n) {
        if (n % d == 0) { return false; }
        d = d + 1;
    }
    return true;
}

var primes = [];
for (var i = 2; i <= 50; i = i + 1) {
    if (isPrime(i)) {
        Array.push(primes, i);
    }
}
println(Array.join(primes, ", "));
// 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47
```

## Word Frequency (Map)

```nova
var text = "the quick brown fox jumps over the lazy dog the fox";
var words = String.split(text, " ");
var counts = Map.of();

for (var i = 0; i < Array.size(words); i = i + 1) {
    var w = Array.at(words, i);
    if (Map.has(counts, w)) {
        Map.set(counts, w, Map.get(counts, w) + 1);
    } else {
        Map.set(counts, w, 1);
    }
}

var keys = Map.keys(counts);
for (var i = 0; i < Array.size(keys); i = i + 1) {
    var k = Array.at(keys, i);
    println(k + ": " + String.of(Map.get(counts, k)));
}
```

## Read and Write Files

```nova
File.open("notes.txt", "w", func(f) {
    f.writeLine("First line");
    f.writeLine("Second line");
    f.writeLine("Third line");
});

File.open("notes.txt", "r", func(f) {
    var line = f.readLine();
    while (line != null) {
        println("> " + line);
        line = f.readLine();
    }
});
```

## Colored Logging

```nova
func logInfo(msg) {
    println(colorize("[INFO]", Colors.CYAN, Colors.BOLD) + " " + msg);
}

func logWarn(msg) {
    println(colorize("[WARN]", Colors.YELLOW, Colors.BOLD) + " " + msg);
}

func logError(msg) {
    println(colorize("[ERROR]", Colors.RED, Colors.BOLD) + " " + msg);
}

logInfo("Starting");
logWarn("Disk usage high");
logError("Connection failed");
```

## Pipeline Example

```nova
var result = "  hello, world  "
    |> String.strip
    |> String.replace("world", "Nova")
    |> String.upper;

println(result);   // HELLO, NOVA
```

## Exception Handling

```nova
func safeDivide(a, b) {
    try {
        return String.of(a / b);
    } catch (e) {
        return "Error: " + e.getMessage();
    }
}

println(safeDivide(10, 2));   // 5
println(safeDivide(10, 0));   // Error: Division by zero
```

## GUI Counter

```nova
GUI.create("Counter", 300, 200, func(gui) {
    var count = 0;

    var display = gui.Label("Count: 0");
    gui.add(display);

    var inc = gui.Button("+1");
    inc.addEvent(func() {
        count = count + 1;
        display.text = "Count: " + String.of(count);
    });
    gui.add(inc);

    var dec = gui.Button("-1");
    dec.addEvent(func() {
        count = count - 1;
        display.text = "Count: " + String.of(count);
    });
    gui.add(dec);

    var reset = gui.Button("Reset");
    reset.addEvent(func() {
        count = 0;
        display.text = "Count: 0";
    });
    gui.add(reset);

    var exit = gui.Button("Exit");
    exit.addEvent(func() { gui.close(); });
    gui.add(exit);
});
```

## GUI Greeting

```nova
GUI.create("Greeting", 400, 300, func(gui) {
    gui.add(gui.Label("Enter your name:"));

    var input = gui.TextField("name...");
    gui.add(input);

    var result = gui.Label("");
    gui.add(result);

    var btn = gui.Button("Greet");
    btn.addEvent(func() {
        if (String.isEmpty(input.text)) {
            result.text = "Please enter a name";
        } else {
            result.text = "Hello, " + input.text + "!";
        }
    });
    gui.add(btn);

    var exit = gui.Button("Exit");
    exit.addEvent(func() { gui.close(); });
    gui.add(exit);
});
```

## Random Dice Roller

```nova
println("Rolling 10 dice:");

var counts = Map.of();
for (var i = 1; i <= 6; i = i + 1) {
    Map.set(counts, i, 0);
}

for (var i = 0; i < 10; i = i + 1) {
    var roll = Math.Random.int(1, 7);
    println("Roll " + String.of(i + 1) + ": " + String.of(roll));
    Map.set(counts, roll, Map.get(counts, roll) + 1);
}

println("");
println("Distribution:");
for (var i = 1; i <= 6; i = i + 1) {
    println("  " + String.of(i) + ": " + String.of(Map.get(counts, i)));
}
```

## Simple Class Example

```nova
class Point {
    private var x = 0;
    private var y = 0;

    public func Point(x, y) {
        this.x = x;
        this.y = y;
    }

    public func length() {
        return Math.sqrt(this.x * this.x + this.y * this.y);
    }

    public func moveTo(x, y) {
        this.x = x;
        this.y = y;
    }
}

var p = Point(3, 4);
println("length = " + String.of(p.length()));   // 5

p.moveTo(6, 8);
println("length = " + String.of(p.length()));   // 10
```

## Inheritance Example

```nova
class Animal {
    private var name = "";
    public func Animal(name) {
        this.name = name;
    }
    public func getName() {
        return this.name;
    }
    public func speak() {
        return "...";
    }
}

class Animal -> Dog {
    public func Dog(name) {
        super(name);
    }
    public func speak() {
        return "Woof!";
    }
}

class Animal -> Cat {
    public func Cat(name) {
        super(name);
    }
    public func speak() {
        return "Meow!";
    }
}

var animals = [Dog("Rex"), Cat("Tom")];
for (var i = 0; i < Array.size(animals); i = i + 1) {
    var a = Array.at(animals, i);
    println(a.getName() + " says " + a.speak());
}
```

## Command-line Arguments

```nova
var args = getArgs();
if (Array.isEmpty(args)) {
    println("Usage: nova script.nv <name>");
} else {
    println("Hello, " + Array.at(args, 0) + "!");
}
```

Run:

```bash
nova greet.nv Alice
```

Output:

```text
Hello, Alice!
```