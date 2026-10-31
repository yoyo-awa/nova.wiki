# 标准库

本页介绍 Nova 的标准库。

## Console

输出与输入。

```nova
Console.Out.println(x)    // 输出一行到 stdout
Console.Out.print(x)      // 输出，不换行
Console.Error.println(x)  // 输出一行到 stderr
Console.Error.print(x)    // 输出到 stderr，不换行

Console.In.readLine()     // 读一行（返回 String 或 null）
Console.In.read()         // 读一个字符

Console.clear()           // 清屏
```

顶层别名：

```nova
println(x)    // 等同于 Console.Out.println(x)
clear()       // 等同于 Console.clear()
```

## Math

### 常量

```nova
Math.PI    // 3.141592653589793（Double）
Math.E     // 2.718281828459045（Double）
```

### 高精度常量

`Math.getPi(n)` 和 `Math.getE(n)` 返回 `BigDecimal`，保留 `n` 位小数（0–200）。

```nova
Math.getPi(10)    // 3.1415926536
Math.getE(10)     // 2.7182818285
```

### 数学函数

```nova
Math.abs(x)           // 绝对值
Math.sqrt(x)          // 平方根
Math.pow(x, y)        // x 的 y 次方
Math.floor(x)         // 向下取整
Math.ceil(x)          // 向上取整
Math.round(x)         // 四舍五入
Math.min(a, b)        // 最小值
Math.max(a, b)        // 最大值
Math.toNum(x)         // 把 String / Boolean 转成数字
```

### Math.Random

```nova
Math.Random.int(min, max)     // [min, max) 的随机整数
Math.Random.float()           // [0.0, 1.0) 的随机 Double
Math.Random.bool()            // 随机 Boolean
Math.Random.choice(arr)       // 从数组随机选一个元素
Math.Random.shuffle(arr)      // 原地打乱数组
Math.Random.string(len)       // 长度为 len 的随机字符串（a-z A-Z 0-9）
Math.Random.string(len, chars) // 用自定义字符集的随机字符串
```

示例：

```nova
Math.Random.int(1, 100)          // 例如 42
Math.Random.choice([1, 2, 3])    // 例如 2
Math.Random.string(10)           // 例如 "aB3kL9mN2p"
Math.Random.string(8, "0123456789abcdef")
```

## String

```nova
String.of(x)                // 任意值转 String
String.upper(s)             // 转大写
String.lower(s)             // 转小写
String.strip(s)             // 去掉首尾空白
String.size(s)              // 长度
String.contains(s, sub)     // s 是否包含 sub
String.replace(s, a, b)     // 把 a 全部替换为 b
String.start(s, prefix)     // s 是否以 prefix 开头
String.end(s, suffix)       // s 是否以 suffix 结尾
String.slice(s, a, b)       // 子串 [a, b)
String.at(s, i)             // 下标 i 的字符
String.reverse(s)           // 反转字符串
String.repeat(s, n)         // 重复 s n 次
String.isEmpty(s)           // s 是否为空
```

示例：

```nova
String.upper("abc")            // "ABC"
String.strip("  hi  ")         // "hi"
String.contains("hello", "ell") // true
String.slice("hello", 1, 4)    // "ell"
String.reverse("abc")          // "cba"
```

## Array

```nova
Array.size(arr)             // 元素个数
Array.push(arr, x, ...)     // 追加一个或多个元素
Array.pop(arr)              // 移除并返回最后一个元素
Array.get(arr, i)           // 下标 i 的元素
Array.set(arr, i, x)        // 设置下标 i 的元素
Array.at(arr, i)            // 同 get
Array.reverse(arr)          // 原地反转
Array.slice(arr, a, b)      // 新数组，元素 [a, b)
Array.contains(arr, x)      // arr 是否包含 x
Array.indexOf(arr, x)       // x 首次出现的下标，找不到返回 -1
Array.join(arr, sep)        // 用分隔符连接元素
Array.isEmpty(arr)          // arr 是否为空
Array.sort(arr)             // 原地排序（数字或字符串）
Array.clear(arr)            // 清空
```

示例：

```nova
var a = [3, 1, 2];
Array.sort(a);                // [1, 2, 3]
Array.join(a, ", ")           // "1, 2, 3"
Array.contains(a, 2)          // true
```

## Map

```nova
Map.of(k1:v1, k2:v2, ...)   // 用 Pair 参数创建 Map
Map.size(m)                 // 键值对个数
Map.get(m, key)             // key 对应的值，不存在返回 null
Map.set(m, key, value)      // 设置 key 的值
Map.has(m, key)             // key 是否存在
Map.remove(m, key)          // 删除 key
Map.keys(m)                 // 所有键的数组
Map.values(m)               // 所有值的数组
Map.isEmpty(m)              // m 是否为空
Map.clear(m)                // 清空
```

示例：

```nova
var m = Map.of("name":"Nova", "age":3);
Map.get(m, "name")          // "Nova"
Map.has(m, "age")           // true
Map.keys(m)                 // ["name", "age"]
```

## File

`File.open(path, mode, callback)` 打开文件，把文件句柄传给回调，回调返回时自动关闭文件。

```nova
File.open("路径", "模式", func(f) {
    // 使用 f
});
```

模式：

| 模式 | 说明 |
|---|---|
| `"r"` | 读 |
| `"w"` | 写（覆盖） |
| `"a"` | 追加 |

文件句柄方法：

```nova
f.read()         // 读整个文件，返回 String
f.readLine()     // 读一行（返回 String 或 null）
f.readLines()    // 读所有行，返回数组
f.write(text)    // 写文本
f.writeLine(text) // 写文本并换行
```

示例：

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

ANSI 颜色常量和样式常量。

前景色：

```nova
Colors.BLACK / RED / GREEN / YELLOW / BLUE / MAGENTA / CYAN / WHITE
```

高亮前景色：

```nova
Colors.BRIGHT_BLACK / BRIGHT_RED / BRIGHT_GREEN / BRIGHT_YELLOW
Colors.BRIGHT_BLUE / BRIGHT_MAGENTA / BRIGHT_CYAN / BRIGHT_WHITE
```

背景色：

```nova
Colors.BG_BLACK / BG_RED / BG_GREEN / BG_YELLOW
Colors.BG_BLUE / BG_MAGENTA / BG_CYAN / BG_WHITE
```

样式：

```nova
Colors.BOLD / DIM / ITALIC / UNDERLINE / BLINK / REVERSE / STRIKETHROUGH
Colors.RESET
```

顶层函数：

```nova
colorize(text, ...colors)   // 给 text 包上 ANSI 码
```

示例：

```nova
println(colorize("[ERROR]", Colors.RED, Colors.BOLD) + " file not found");
println(colorize("[OK]", Colors.GREEN) + " done");
```

## GUI

### 创建窗口

```nova
GUI.create(title, width, height, func(gui) {
    // 添加组件
});
```

`GUI.create` 会阻塞，直到窗口关闭。

### 组件

```nova
var label = gui.Label("文本");
var button = gui.Button("文本");
var input = gui.TextField("提示");
```

### 添加组件

```nova
gui.add(label);
gui.add(button);
gui.add(input);
```

### 按钮事件

```nova
button.addEvent(func() {
    // 回调
});
```

### 读写组件状态

```nova
label.text                    // 读 label 文本
label.text = "新文本"          // 设置 label 文本

button.text                   // 读 button 文本
button.text = "新文本"         // 设置 button 文本

input.text                    // 读 input 文本
input.text = "新文本"          // 设置 input 文本
input.clear()                 // 清空 input
```

### 关闭窗口

```nova
gui.close();
```

### 完整示例

```nova
GUI.create("计数器", 300, 200, func(gui) {
    var count = 0;
    var display = gui.Label("计数: 0");
    gui.add(display);

    var inc = gui.Button("+1");
    inc.addEvent(func() {
        count = count + 1;
        display.text = "计数: " + String.of(count);
    });
    gui.add(inc);

    var exit = gui.Button("退出");
    exit.addEvent(func() { gui.close(); });
    gui.add(exit);
});
```

## 命令行参数

```nova
getArgs()    // 返回命令行参数数组
```

示例：

```nova
var args = getArgs();
println("参数个数: " + String.of(Array.size(args)));
for (var i = 0; i < Array.size(args); i = i + 1) {
    println("  " + Array.at(args, i));
}
```

运行：

```bash
nova script.nv hello world
```