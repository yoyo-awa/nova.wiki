# 常见问题

关于 Nova 的常见问题。

## Nova 是什么？

Nova 是一门用 Kotlin 编写、运行在 JVM 上的小型动态编程语言。它最初是一个学习项目，用来探索编程语言是如何构建的——从词法分析、语法分析到解释执行。

## Nova 能用于生产环境吗？

不能。Nova 是一个个人学习项目，不建议用于生产环境。它缺少成熟语言中的许多特性，比如模块系统、泛型、并发、丰富的生态。

## Nova 支持哪些特性？

- 变量（`var`）、函数（`func`）、命名空间（`namespace`）
- 常量（`const var`）
- 类、继承、访问修饰符（`private` / `public`）、`super`
- 闭包、匿名函数、递归
- 数组、Map、Pair
- For-each 迭代（`for n = list[$]`）
- 异常处理（`try` / `catch`）
- 字符串插值（`{{...}}`）
- 管道（`|>`）
- 控制台颜色（`Colors`、`colorize`）
- GUI（Swing）
- 文件 I/O（回调式）
- 命令行参数（`getArgs()`）

详见 [[Zh-Syntax]]。

## 怎么安装 Nova？

需要 **JDK 21+**。然后：

```bash
git clone https://github.com/yoyo/nova.git
cd nova
./gradlew installDist
```

详见 [[Zh-Getting-Started]]。

## 怎么运行 Nova 程序？

用启动脚本：

```bash
./build/install/nova/bin/nova hello.nv
```

或用单文件 JAR：

```bash
java -jar build/libs/nova.jar hello.nv
```

## 怎么打单文件 JAR？

```bash
./gradlew shadowJar
```

产物是 `build/libs/nova.jar`。

## 怎么给 Nova 程序传参数？

```bash
./build/install/nova/bin/nova script.nv hello world
```

程序里：

```nova
var args = getArgs();
Array.at(args, 0)   // "hello"
Array.at(args, 1)   // "world"
```

## Nova 支持 `import` 吗？

不支持。Nova 没有模块系统，所有代码必须在单个文件里。

## Nova 支持泛型吗？

不支持。Nova 是动态类型，不需要泛型。

## Nova 支持并发吗？

不支持。Nova 没有线程、async/await、协程。

## 为什么没有 `new` 关键字？

Nova 用 `var` 声明变量：

```nova
var x = 10;
```

创建对象时直接调用类：

```nova
var p = Point(3, 4);
```

## 为什么 `class Animal -> Dog` 只写一个父类？

因为继承链在运行时解析。`Dog` 继承 `Animal`。之后再写 `class Dog -> Puppy`，`Puppy` 继承 `Dog`，而 `Dog` 又继承 `Animal`——全自动。

## 字符串里的 `{{...}}` 是什么？

字符串插值：

```nova
var name = "Nova";
println("Hello, {{name}}!");   // "Hello, Nova!"
```

`{{...}}` 里可以放任意表达式。

## `|>` 是什么？

管道运算符。把左边的值传给右边：

```nova
"  hello  " |> String.strip |> String.upper
// "HELLO"
```

详见 [[Zh-Syntax]]。

## 能用于生产环境吗？

不能。Nova 是学习项目。生产环境请用成熟语言。

## 怎么贡献？

Nova 是个人项目。发现 bug 或想提建议，请在 [GitHub 仓库](https://github.com/yoyo/nova) 开 issue。

## Nova 用什么协议？

MIT。见仓库里的 `LICENSE` 文件。