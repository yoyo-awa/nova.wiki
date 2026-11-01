# 语法

本页介绍 Nova 语言的语法。标准库请见 [[Zh-Standard-Library]]。

## 变量

用 `var` 声明变量：

```nova
var x = 10;
var name = "Nova";
var flag = true;
var nothing = null;
var list = [1, 2, 3];
```

变量是动态类型，类型由值自动推断。

## 常量

用 `const var` 声明常量：

```nova
const var PI = 3.14159;
const var MAX_SIZE = 100;
const var APP_NAME = "Nova";
```

常量只能赋值一次。再次赋值会报错：

```nova
PI = 3.14;   // 运行时错误: Cannot assign to constant 'PI'
```

常量的作用域规则和 `var` 一样。

## 注释

```nova
// 单行注释

/*
 * 多行注释
 */
```

## 算术运算

```nova
var a = 10;
var b = 3;

a + b     // 13
a - b     // 7
a * b     // 30
a / b     // 3   （整数除法）
a % b     // 1
10.0 / 3  // 3.333...
```

## 比较与逻辑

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

## 条件

```nova
if (x > 5) {
    // ...
} else if (x > 0) {
    // ...
} else {
    // ...
}
```

## 循环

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

遍历任何支持用 `$` 索引的表达式：

```nova
// 自动长度 —— 越界或 null 时停止
for n = nums[$] {
    println(String.of(n));
}

// 显式长度 —— 精确执行 size 次
for n = nums[$], Array.size(nums) {
    println(String.of(n));
}
```

`$` 从 `0` 开始，每次迭代 `+1`。

**自动 vs 显式长度：**

| 模式 | 语法 | 停止条件 |
|---|---|---|
| 自动 | `for n = list[$]` | 索引越界，或值为 `null` |
| 显式 | `for n = list[$], size` | 执行 `size` 次后 |

显式长度下，`null` 元素被当作普通值：

```nova
var arr = [1, null, 3];
for x = arr[$], Array.size(arr) {
    println(String.of(x));   // 1, null, 3
}
```

可以遍历任何提供 `get(i)` 方法的对象：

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

## 函数

```nova
func add(a, b) {
    return a + b;
}

add(3, 4)   // 7
```

匿名函数：

```nova
var double = func(x) { return x * 2; };
double(5)   // 10
```

## 闭包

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

## 命名空间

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

## 数组

```nova
var arr = [1, 2, 3, 4, 5];

arr[0]        // 1
arr[0] = 100  // 赋值
```

## 字典

```nova
var m = Map.of("name":"Nova", "age":3);

m["name"]         // "Nova"
m["city"] = "Shanghai"
```

## 键值对

```nova
var p = ("name":"Nova");

p.key     // "name"
p.value   // "Nova"
```

## 类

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

- 字段在类体内用 `var` 声明。
- 访问修饰符：`public` 和 `private`（默认 `private`）。
- 构造：与类同名的函数。
- 用 `this` 访问当前实例。

## 继承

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

- `Parent -> Child` 表示"Child 继承 Parent"。
- 只需写直接父类，继承链在运行时自动解析。
- `super(...)` 调用父类构造。
- `super.method()` 调用父类方法。

## 异常处理

```nova
try {
    // ...
} catch (e) {
    e.getMessage()   // 错误信息
    e.getType()      // 错误类型
}
```

## 字符串插值

在字符串里用 `{{...}}`：

```nova
var name = "Nova";
var age = 3;

"Hello, {{name}}!"             // "Hello, Nova!"
"{{name}} is {{age}} years old."
"1 + 2 = {{1 + 2}}"            // "1 + 2 = 3"
"Array: {{[1, 2, 3]}}"         // "Array: [1, 2, 3]"
```

`{{...}}` 里可以放任意表达式，包括嵌套的 `{{...}}`。

## 方法调用

把内置函数当作“值的方法”来调用。值作为第一个参数。

```nova
var s = "  hello  ";
s.strip().upper()          // 等价于 String.upper(String.strip(s))

var arr = [3, 1, 2];
arr.push(4)                // 等价于 Array.push(arr, 4)
arr.sort()                 // 等价于 Array.sort(arr)

var m = Map.of("a":1);
m.has("a")                 // 等价于 Map.has(m, "a")
```

方法调用可以链式：

```nova
"  nova  ".strip().upper().repeat(2)   // "NOVANOVA"
```

**支持的类型：** `String`、`Array`、`Map`。

**不支持：** `Int` 和 `Double`。用 `Math.xxx()` 代替：

```nova
Math.sqrt(42)    // ✅
42.sqrt()        // ❌ 运行时错误
```

## 管道

`|>` 把左边的值作为右边的 **第一个参数**：

```nova
var s = "  hello  " |> String.strip |> String.upper;
// "HELLO"

func sub(a, b) { return a - b; }

10 |> sub(3, $)    // sub(3, 10)  → -7
10 |> sub($, 3)    // sub(10, 3)  → 7
```

- 右边是**函数名**时，左边的值作为第一个参数。
- 右边是**调用**且含 `$` 时，`$` 替换为左边的值。
- 右边是**调用**且不含 `$` 时，左边的值作为第一个参数。

## 命令行参数

```nova
var args = getArgs();
Array.size(args)          // 参数个数
Array.at(args, 0)         // 第一个参数
```

## GUI 语法

```nova
GUI.create("标题", 宽, 高, func(gui) {
    // 组件
});
```

组件：

```nova
var label = gui.Label("文本");
var button = gui.Button("文本");
var input = gui.TextField("提示");

gui.add(label);
gui.add(button);
gui.add(input);

button.addEvent(func() {
    // 回调
});

gui.close();
```

## 文件语法

```nova
File.open("路径", "模式", func(f) {
    // f.read() / f.readLine() / f.readLines()
    // f.write(文本) / f.writeLine(文本)
});
```

- 模式 `"r"` — 读
- 模式 `"w"` — 写（覆盖）
- 模式 `"a"` — 追加

回调返回后自动关闭文件。