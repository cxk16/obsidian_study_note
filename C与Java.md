
| | C | Java |
|---|---|---|
| 编译产物 | 直接编译成机器码 | 编译成字节码（`.class`） |
| 运行 | OS 直接跑机器码 | 跑在 JVM 上 |
| 可移植性 | 换平台要重新编译 | "一次编写，到处运行" |

- **JDK ⊃ JRE ⊃ JVM**：JDK=开发工具+JRE；JRE=运行环境=JVM+类库；JVM=执行字节码的核心。
- 入口方法必须写成：`public static void main(String[] args)`

---

## 二、语法差异

### 1. 数据类型
| 项 | C | Java |
|---|---|---|
| 基本类型 | char/short/int/long/float/double | byte, short, int, long, float, double, char, boolean（8 种） |
| `char` | 1 字节，本质整数 | 2 字节，Unicode，能存中文 |
| 布尔 | 用 int（0/1） | 独立 boolean，只有 true/false |
| 无符号 | `unsigned int` 等 | 没有 unsigned |
| 指针 | 有 | 没有 |
| 全局变量 | 有 | 没有（用 static） |

- 字面量：整数默认 int（要 long 加 `L`）；小数默认 double（要 float 加 `f`）。
- 默认值（仅成员变量）：int→0、boolean→false、引用→null；局部变量**必须自己初始化**。

### 2. 字符串（C 没有真正的字符串类型）
- `String` 是对象，**不可变**；改字符串其实是造了个新的。
- ⭐ `==` 比地址；`equals()` 比内容 → **比内容必须用 `equals`**（对应 C 的 `strcmp`）。
- 常用方法：`length()`、`charAt()`、`substring()`、`indexOf()`、`equals()`、`split()`、`replace()`、`toUpperCase()`。
- 大量拼接用 `StringBuilder`（快），别用 `+` 拼几千次。

### 3. 数组
| | C | Java |
|---|---|---|
| 声明 | `int a[5];` | `int[] a = new int[5];` |
| 长度 | 自己记 | `a.length` |
| 越界 | 未定义行为 | 抛异常 |
| 本质 | 连续内存 | 对象（在堆上） |

- 增强 for（for-each）：`for (int x : arr) {...}`

### 4. 运算符 & 流程控制
- 条件必须是 boolean：`if (1)` 编译报错。
- 多一个 `>>>`（无符号右移）。
- `switch` 可接 String、枚举。
- 没有 goto，但有带标签的 break/continue。

### 5. 方法 & 参数传递
- 一切方法必须写在类里。
- 方法重载（overload）：同名不同参数。
- 可变参数：`void f(int... nums)`。
- ⭐ **只有值传递**：传基本类型传值的副本；传对象传"引用地址的副本"（改内容能看见，改指向看不见）。


## 三、C 完全没有的核心

### 1. 面向对象（OOP）—— 头号新增
| 概念 | 一句话 |
|---|---|
| 类 / 对象 | 类=模板，对象=按模板造的实例 |
| 构造方法 | 造对象时自动调用，名字=类名，无返回值 |
| this | 指代"当前对象" |
| 封装 | private/public/protected/默认 |
| 继承 | `class B extends A`，用 super 调父类 |
| 重写(@Override) | 子类改写父类方法 |
| 多态 | 父类引用指向子类对象 |
| 抽象类/接口 | `abstract class` / `interface` |
| static | 属于"类"而非"对象" |

### 2. 异常处理
- `try { ... } catch (Exception e) { ... } finally { ... }`
- `throw` 抛异常；`throws` 声明可能抛。
- 检查型异常必须处理或声明。
- 对比 C：C 靠返回错误码/errno，Java 靠异常对象。

### 3. 内存管理
- 没有指针，只有引用。
- `new` 在堆上分配；GC 自动回收（不用 free）。

### 4. 常用类库
| 类 | 干什么 | C 里对应 |
|---|---|---|
| Scanner | 键盘输入 | scanf |
| Math | 数学函数 | math.h |
| String / StringBuilder | 字符串 | string.h |
| 集合 List/Set/Map | 动态数组/集合/字典 | C 得手写 |
| 包装类 Integer 等 | 基本类型的对象版 | — |
| Random | 随机数 | rand |
| 日期类 | 时间处理 | time.h |

### 5. 现代 Java 加分项（先知道，用到再深入）
泛型 `<T>`、枚举 `enum`、注解 `@`、Lambda `(x)->{}`、Stream。

1. **语法**：C 会的 Java 基本都会，改的只是外壳（数组用 `.length`、条件要 boolean、字符串用 `equals`）。
2. **丢掉**：指针、手工 malloc/free、全局变量。
3. **新增**：面向对象（最重）、异常、集合、GC。
