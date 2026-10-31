# Standard Library

This page covers the standard library of Nova.

## Console

Output and input.

```nova
Console.Out.println(x)    // print a line to stdout
Console.Out.print(x)      // print without newline
Console.Error.println(x)  // print a line to stderr
Console.Error.print(x)    // print to stderr without newline

Console.In.readLine()     // read a line (returns String or null)
Console.In.read()         // read one character

Console.clear()           // clear the screen
```

Top-level aliases:

```nova
println(x)    // same as Console.Out.println(x)
clear()       // same as Console.clear()
```

## Math

### Constants

```nova
Math.PI    // 3.141592653589793 (Double)
Math.E     // 2.718281828459045 (Double)
```

### High-precision constants

`Math.getPi(n)` and `Math.getE(n)` return a `BigDecimal` with `n` decimal places (0–200).

```nova
Math.getPi(10)    // 3.1415926536
Math.getE(10)     // 2.7182818285
```

### Math functions

```nova
Math.abs(x)           // absolute value
Math.sqrt(x)          // square root
Math.pow(x, y)        // x to the power y
Math.floor(x)         // round down
Math.ceil(x)          // round up
Math.round(x)         // round to nearest integer
Math.min(a, b)        // minimum
Math.max(a, b)        // maximum
Math.toNum(x)         // convert String / Boolean to number
```

### Math.Random

```nova
Math.Random.int(min, max)     // random integer in [min, max)
Math.Random.float()           // random Double in [0.0, 1.0)
Math.Random.bool()            // random Boolean
Math.Random.choice(arr)       // random element from an array
Math.Random.shuffle(arr)      // shuffle an array in place
Math.Random.string(len)       // random string of length len (a-z A-Z 0-9)
Math.Random.string(len, chars) // random string using a custom charset
```

Example:

```nova
Math.Random.int(1, 100)          // e.g. 42
Math.Random.choice([1, 2, 3])    // e.g. 2
Math.Random.string(10)           // e.g. "aB3kL9mN2p"
Math.Random.string(8, "0123456789abcdef")
```

## String

```nova
String.of(x)                // convert any value to String
String.upper(s)             // uppercase
String.lower(s)             // lowercase
String.strip(s)             // trim leading/trailing whitespace
String.size(s)              // length
String.contains(s, sub)     // whether s contains sub
String.replace(s, a, b)     // replace all occurrences of a with b
String.start(s, prefix)     // whether s starts with prefix
String.end(s, suffix)       // whether s ends with suffix
String.slice(s, a, b)       // substring [a, b)
String.at(s, i)             // character at index i
String.reverse(s)           // reversed string
String.repeat(s, n)         // repeat s n times
String.isEmpty(s)           // whether s is empty
```

Example:

```nova
String.upper("abc")            // "ABC"
String.strip("  hi  ")         // "hi"
String.contains("hello", "ell") // true
String.slice("hello", 1, 4)    // "ell"
String.reverse("abc")          // "cba"
```

## Array

```nova
Array.size(arr)             // number of elements
Array.push(arr, x, ...)     // append one or more elements
Array.pop(arr)              // remove and return the last element
Array.get(arr, i)           // element at index i
Array.set(arr, i, x)        // set element at index i
Array.at(arr, i)            // same as get
Array.reverse(arr)          // reverse in place
Array.slice(arr, a, b)      // new array with elements [a, b)
Array.contains(arr, x)      // whether arr contains x
Array.indexOf(arr, x)       // first index of x, or -1
Array.join(arr, sep)        // join elements with a separator
Array.isEmpty(arr)          // whether arr is empty
Array.sort(arr)             // sort in place (numbers or strings)
Array.clear(arr)            // remove all elements
```

Example:

```nova
var a = [3, 1, 2];
Array.sort(a);                // [1, 2, 3]
Array.join(a, ", ")           // "1, 2, 3"
Array.contains(a, 2)          // true
```

## Map

```nova
Map.of(k1:v1, k2:v2, ...)   // create a Map from Pair arguments
Map.size(m)                 // number of entries
Map.get(m, key)             // value for key, or null
Map.set(m, key, value)      // set value for key
Map.has(m, key)             // whether key exists
Map.remove(m, key)          // remove key
Map.keys(m)                 // array of keys
Map.values(m)               // array of values
Map.isEmpty(m)              // whether m is empty
Map.clear(m)                // remove all entries
```

Example:

```nova
var m = Map.of("name":"Nova", "age":3);
Map.get(m, "name")          // "Nova"
Map.has(m, "age")           // true
Map.keys(m)                 // ["name", "age"]
```

## File

`File.open(path, mode, callback)` opens a file, passes a file handle to the callback, and closes the file automatically when the callback returns.

```nova
File.open("path", "mode", func(f) {
    // use f
});
```

Modes:

| Mode | Description |
|---|---|
| `"r"` | Read |
| `"w"` | Write (overwrite) |
| `"a"` | Append |

File handle methods:

```nova
f.read()         // read the entire file as a String
f.readLine()     // read one line (returns String or null)
f.readLines()    // read all lines as an array
f.write(text)    // write text
f.writeLine(text) // write text followed by a newline
```

Example:

```nova
File.open("out.txt", "w", func(f) {
    f.writeLine("Hello");
    f.writeLine("Nova");
});

File.open("out.txt", "r", func(f) {
    println(f.read());
});
```

## Colors

Named ANSI color constants and style constants.

Foreground:

```nova
Colors.BLACK / RED / GREEN / YELLOW / BLUE / MAGENTA / CYAN / WHITE
```

Bright foreground:

```nova
Colors.BRIGHT_BLACK / BRIGHT_RED / BRIGHT_GREEN / BRIGHT_YELLOW
Colors.BRIGHT_BLUE / BRIGHT_MAGENTA / BRIGHT_CYAN / BRIGHT_WHITE
```

Background:

```nova
Colors.BG_BLACK / BG_RED / BG_GREEN / BG_YELLOW
Colors.BG_BLUE / BG_MAGENTA / BG_CYAN / BG_WHITE
```

Styles:

```nova
Colors.BOLD / DIM / ITALIC / UNDERLINE / BLINK / REVERSE / STRIKETHROUGH
Colors.RESET
```

Top-level function:

```nova
colorize(text, ...colors)   // wrap text with ANSI codes
```

Example:

```nova
println(colorize("[ERROR]", Colors.RED, Colors.BOLD) + " file not found");
println(colorize("[OK]", Colors.GREEN) + " done");
```

## GUI

### Creating a window

```nova
GUI.create(title, width, height, func(gui) {
    // add components
});
```

`GUI.create` blocks until the window is closed.

### Components

```nova
var label = gui.Label("text");
var button = gui.Button("text");
var input = gui.TextField("placeholder");
```

### Adding components

```nova
gui.add(label);
gui.add(button);
gui.add(input);
```

### Button events

```nova
button.addEvent(func() {
    // callback
});
```

### Reading and writing component state

```nova
label.text                    // read label text
label.text = "new text"       // set label text

button.text                   // read button text
button.text = "new text"      // set button text

input.text                    // read input text
input.text = "new text"       // set input text
input.clear()                 // clear input
```

### Closing the window

```nova
gui.close();
```

### Full example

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

    var exit = gui.Button("Exit");
    exit.addEvent(func() { gui.close(); });
    gui.add(exit);
});
```

## Command-line arguments

```nova
getArgs()    // returns an array of command-line arguments
```

Example:

```nova
var args = getArgs();
println("Count: " + String.of(Array.size(args)));
for (var i = 0; i < Array.size(args); i = i + 1) {
    println("  " + Array.at(args, i));
}
```

Run with:

```bash
nova script.nv hello world
```