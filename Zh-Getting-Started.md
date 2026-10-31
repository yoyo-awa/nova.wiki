# 快速开始

本页带你安装 Nova 并运行第一个程序。

## 环境要求

- **JDK 21+**（OpenJDK 或任意兼容的 JDK）

检查版本：

```bash
java -version
```

## 安装

### 方式一：从源码构建

```bash
git clone https://github.com/yoyo/nova.git
cd nova
./gradlew installDist
```

构建产物在 `build/install/nova/` 下，包含 `bin/` 启动脚本和 `lib/` 下的所有依赖。

### 方式二：单文件 JAR

如果只想要一个可执行的 JAR：

```bash
./gradlew shadowJar
```

产物是 `build/libs/nova.jar`。

## 第一个程序

创建文件 `hello.nv`：

```nova
println("Hello, Nova!");
var x = 10;
var y = 3;
println("x + y = " + String.of(x + y));
```

### 用启动脚本运行

```bash
./build/install/nova/bin/nova hello.nv
```

### 或用 JAR 运行

```bash
java -jar build/libs/nova.jar hello.nv
```

输出：

```
Hello, Nova!
x + y = 13
```

## 传入命令行参数

创建 `args.nv`：

```nova
var args = getArgs();
println("参数个数: " + String.of(Array.size(args)));
for (var i = 0; i < Array.size(args); i = i + 1) {
    println("  " + Array.at(args, i));
}
```

运行：

```bash
./build/install/nova/bin/nova args.nv hello world
```

输出：

```
参数个数: 2
  hello
  world
```

## 第一个 GUI

创建 `gui.nv`：

```nova
GUI.create("Hello NovaGUI", 400, 300, func(gui) {
    gui.add(gui.Label("请输入你的名字:"));

    var input = gui.TextField("名字...");
    gui.add(input);

    var result = gui.Label("");
    gui.add(result);

    var btn = gui.Button("打招呼");
    btn.addEvent(func() {
        result.text = "你好，" + input.text + "！";
    });
    gui.add(btn);

    var exit = gui.Button("退出");
    exit.addEvent(func() { gui.close(); });
    gui.add(exit);
});
```

运行：

```bash
./build/install/nova/bin/nova gui.nv
```

弹出一个窗口。输入名字，点 **打招呼**，标签会更新。

## 第一次读写文件

创建 `file.nv`：

```nova
File.open("out.txt", "w", func(f) {
    f.writeLine("Hello");
    f.writeLine("Nova");
});

File.open("out.txt", "r", func(f) {
    println(f.read());
});
```

运行：

```bash
./build/install/nova/bin/nova file.nv
```

输出：

```
Hello
Nova
```

## 下一步

- [[Zh-Syntax]] — 完整语法参考
- [[Zh-Standard-Library]] — 标准库参考
- [[Zh-Examples]] — 更多示例程序
- [[Zh-FAQ]] — 常见问题