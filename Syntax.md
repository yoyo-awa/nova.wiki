# Syntax

This page covers the syntax of the Nova language. For the standard library, see [[Standard-Library]].

## Variables

Declare a variable with `var`:

```nova
var x = 10;
var name = "Nova";
var flag = true;
var nothing = null;
var list = [1, 2, 3];
```

Variables are dynamically typed. The type is inferred from the value.

## Constants

Declare a constant with `const var`:

```nova
const var PI = 3.14159;
const var MAX_SIZE = 100;
const var APP_NAME = "Nova";
```

A constant can only be assigned once. Trying to reassign it throws an error:

```nova
PI = 3.14;   // Runtime error: Cannot assign to constant 'PI'
```

Constants follow the same scoping rules as `var`.
## Arithmetic

```nova
var a = 10;
var b = 3;

a + b     // 13
a - b     // 7
a * b     // 30
a / b     // 3   (integer division)
a % b     // 1
10.0 / 3  // 3.333...
```

## Comparison and Logic

```nova
10 > 3       // true
10 < 3       // false
10 == 10     // true
10 != 10     // false
10 >= 10     // true
10 <= 9      // false
true and false   // false
true or false    // true
not true         // false
```

## Conditionals

```nova
if (x > 5) {
    // ...
} else if (x > 0) {
    // ...
} else {
    // ...
}
```

## Loops

```nova
// while
var i = 0;
while (i < 5) {
    i = i + 1;
}

// for
for (var j = 0; j < 5; j = j + 1) {
    // ...
}

// break / continue
for (var k = 0; k < 10; k = k + 1) {
    if (k == 3) { continue; }
    if (k == 7) { break; }
}
```
## For-Each

Iterate over any expression that supports indexing with `$`:

```nova
// Automatic length — stops at out-of-bounds or null
for n = nums[$] {
    println(String.of(n));
}

// Explicit length — runs exactly `size` times
for n = nums[$], Array.size(nums) {
    println(String.of(n));
}
```

`$` starts at `0` and increments by `1` on each iteration.

**Automatic vs explicit length:**

| Mode | Syntax | Stops when |
|---|---|---|
| Automatic | `for n = list[$]` | Index out of bounds, or value is `null` |
| Explicit | `for n = list[$], size` | After `size` iterations |

With explicit length, `null` elements are treated as regular values:

```nova
var arr = [1, null, 3];
for x = arr[$], Array.size(arr) {
    println(String.of(x));   // 1, null, 3
}
```

You can iterate over any object that provides a `get(i)` method:

```nova
class Range {
    private var start = 0;
    public func Range(start) {
        this.start = start;
    }
    public func get(i) {
        return this.start + i;
    }
}

var r = Range(5);
for x = r.get($), 3 {
    println(String.of(x));   // 5, 6, 7
}
```

## Functions

```nova
func add(a, b) {
    return a + b;
}

add(3, 4)   // 7
```

Anonymous functions:

```nova
var double = func(x) { return x * 2; };
double(5)   // 10
```

## Closures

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

c1()   // 1
c1()   // 2
c2()   // 1
```

## Namespaces

```nova
namespace Math2 {
    var PI = 3.14159;

    func square(n) {
        return n * n;
    }

    namespace Inner {
        func hello() {
            // ...
        }
    }
}

Math2.PI          // 3.14159
Math2.square(5)   // 25
Math2.Inner.hello()
```

## Arrays

```nova
var arr = [1, 2, 3, 4, 5];

arr[0]        // 1
arr[0] = 100  // assign
```

## Maps

```nova
var m = Map.of("name":"Nova", "age":3);

m["name"]         // "Nova"
m["city"] = "Shanghai"
```

## Pairs

```nova
var p = ("name":"Nova");

p.key     // "name"
p.value   // "Nova"
```

## Classes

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
}

var p = Point(3, 4);
p.length()   // 5
```

- Fields are declared with `var` inside the class body.
- Access modifiers: `public` and `private` (default is `private`).
- Constructor: a function with the same name as the class.
- Use `this` to access the current instance.

## Inheritance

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

var d = Dog("Rex");
d.getName()   // "Rex"
d.speak()     // "Woof!"
```

- `Parent -> Child` means "Child inherits from Parent".
- Only the direct parent needs to be written. Chains are resolved at runtime.
- Use `super(...)` to call the parent constructor.
- Use `super.method()` to call a parent method.

## Exception Handling

```nova
try {
    // ...
} catch (e) {
    e.getMessage()   // error message
    e.getType()      // error type
}
```

## String Interpolation

Use `{{...}}` inside a string:

```nova
var name = "Nova";
var age = 3;

"Hello, {{name}}!"             // "Hello, Nova!"
"{{name}} is {{age}} years old."
"1 + 2 = {{1 + 2}}"            // "1 + 2 = 3"
"Array: {{[1, 2, 3]}}"         // "Array: [1, 2, 3]"
```

Any expression can appear inside `{{...}}`, including nested `{{...}}`.
## Method Calls

Call a built-in function as a method on a value. The value becomes the first argument.

```nova
var s = "  hello  ";
s.strip().upper()          // equivalent to String.upper(String.strip(s))

var arr = [3, 1, 2];
arr.push(4)                // equivalent to Array.push(arr, 4)
arr.sort()                 // equivalent to Array.sort(arr)

var m = Map.of("a":1);
m.has("a")                 // equivalent to Map.has(m, "a")
```

Method calls can be chained:

```nova
"  nova  ".strip().upper().repeat(2)   // "NOVANOVA"
```

**Supported types:** `String`, `Array`, `Map`.

**Not supported:** `Int` and `Double`. Use `Math.xxx()` instead:

```nova
Math.sqrt(42)    // ✅
42.sqrt()        // ❌ runtime error
```

## Pipelines

The `|>` operator passes the left-hand value as the **first argument** of the right-hand call:

```nova
var s = "  hello  " |> String.strip |> String.upper;
// "HELLO"

func sub(a, b) { return a - b; }

10 |> sub(3, $)    // sub(3, 10)  → -7
10 |> sub($, 3)    // sub(10, 3)  → 7
```

- If the right-hand side is a **function name**, the left value is passed as the first argument.
- If the right-hand side is a **call** and contains `$`, `$` is replaced with the left value.
- If the right-hand side is a **call** without `$`, the left value is passed as the first argument.

## Command-line Arguments

```nova
var args = getArgs();
Array.size(args)          // number of arguments
Array.at(args, 0)         // first argument
```

## GUI Syntax

```nova
GUI.create("Title", width, height, func(gui) {
    // components
});
```

Components:

```nova
var label = gui.Label("text");
var button = gui.Button("text");
var input = gui.TextField("placeholder");

gui.add(label);
gui.add(button);
gui.add(input);

button.addEvent(func() {
    // callback
});

gui.close();
```

## File Syntax

```nova
File.open("path", "mode", func(f) {
    // f.read() / f.read() / f.readLine() / f.readLines()
    // f.write(text) / f.writeLine(text)
});
```

- Mode `"r"` — read
- Mode `"w"` — write (overwrite)
- Mode `"a"` — append

The file is closed automatically when the callback returns.