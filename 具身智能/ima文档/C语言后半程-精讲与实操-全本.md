# C 语言后半程 · 精讲与实操（全本）

> 从「指针数组 / 数组指针 / 常量指针」到「C++ 开头」的完整一段。
> 三册可单独看，也可顺序读。配套代码见《配套代码合集.md》与 `code/` 目录。

## 本册目录

| 册 | 内容 | 建议用时 |
|---|---|---|
| 第一册 | 指针类型辨析、const 三种位置、二级指针、复杂声明、函数指针、动态内存 | 4–5 天 |
| 第二册 | 链表全解、双向/循环链表、栈、队列、堆、八种排序 | 10–14 天 |
| 第三册 | 文件操作、位运算、预处理器、结构体进阶、链接与存储期、C→C++ 过渡 | 6–8 天 |

**读法**：不要按页码顺序读，按"卡点"读。先跑 `01_pointer_types.c` 和 `02_func_ptr.c`，跑完指针这块基本没盲区。

---



---

## 第一册  指针的六副面孔 · 函数指针 · 动态内存
## 指针的六副面孔 · 函数指针 · 动态内存

> 定位：**详讲版**。每一节都按"为什么要它 → 怎么读 → 代码验证 → 你会怎么错"的顺序展开。
> 配套代码在 `/sandbox/workspace/C语言/code/`，每个文件都能单独编译运行。

---

## 阅读指南：这一册解决什么问题

学完基础语法之后，C 语言真正卡人的只有一件事：**指针的各种写法到底在说什么**。

```
int *p[10]        和   int (*p)[10]       差一对括号，意思完全不同
const int *p      和   int * const p      差一个位置，能改的东西不同
int *f(void)      和   int (*f)(void)     差一对括号，一个是函数一个是变量
```

这些写法在其他语言里根本不存在，所以没法靠类比理解，只能**建立一套机械的解读规则**。这一册就干这件事。

**读法建议**：不要通读，先做每节末尾的"验证代码"，跑出来再看解释。指针是必须动手才通的。

---

# 第 1 章 先想通一件事：指针有两个独立属性

指针变量身上挂着两样东西，混着看就永远糊涂：

| 属性 | 回答什么 | 例子 |
|---|---|---|
| **指针的类型** | 它指向什么？解引用一次能拿到几个字节？ | `int *` → 指向 int，`*p` 拿 4 字节 |
| **指针的值** | 它指向哪？（一个地址，一个数字） | `0x7ffd1234` |

```c
int   a = 10;
int  *p = &a;      // p 的类型是 int*，p 的值是 a 的地址
```

**关键推论**：`p + 1` 往前走的距离，由**类型**决定，不由值决定。

```c
int    *pi = (int *)0x1000;      pi + 1  →  0x1004   （走 4 字节）
char   *pc = (char *)0x1000;     pc + 1  →  0x1001   （走 1 字节）
double *pd = (double *)0x1000;   pd + 1  →  0x1008   （走 8 字节）
```

这一条是后面所有辨析的地基。**看不懂一个声明，就问自己"它一次走多远"。**

---

# 第 2 章 指针数组 vs 数组指针

## 2.1 先记住优先级

```
[]  的优先级  高于  *
```

所以 `int *p[10]` 先结合 `[10]`——它是**数组**。
要让它先结合 `*`，就必须加括号：`int (*p)[10]`——它是**指针**。

## 2.2 指针数组：`int *p[10]`

**读法**：p 是数组，有 10 个元素，每个元素是 `int *`。

```c
int a = 1, b = 2, c = 3;
int *p[3] = {&a, &b, &c};      // 3 个指针，指向 3 个 int

for (int i = 0; i < 3; i++)
    printf("%d ", *p[i]);       // 1 2 3
```

内存长这样（64 位下 24 字节）：

```
p[0] → a    p[1] → b    p[2] → c
[8字节]      [8字节]      [8字节]
```

**最典型的用途：字符串数组**

```c
const char *names[] = {"Alice", "Bob", "Carol"};
// names 是数组，元素是 const char*，每个指向一个字符串常量
printf("%s\n", names[1]);      // Bob
printf("%c\n", names[1][0]);   // B
```

对比一下另一种写法，差别很大：

```c
char names[][8] = {"Alice", "Bob", "Carol"};   // 二维数组，每行 8 字节，会拷贝内容
```

| 写法 | 存什么 | sizeof | 能否改内容 | 长度能否不同 |
|---|---|---|---|---|
| `const char *names[]` | 3 个指针（24 字节）+ 常量区字符串 | 24 | 不能（指向只读区） | 能 |
| `char names[][8]` | 3×8=24 字节的字符数组 | 24 | 能 | 不能 |

**判断标准**：字符串长度参差不齐、只读 → 用指针数组；需要就地修改 → 用二维数组。

## 2.3 数组指针：`int (*p)[10]`

**读法**：p 是指针，指向"含 10 个 int 的数组"。

```c
int arr[10] = {0};

int (*p)[10] = &arr;     // 注意是 &arr，不是 arr

printf("%zu\n", sizeof(*p));    // 40 —— 解引用得到整个数组
printf("%zu\n", sizeof(p));     // 8  —— 指针本身

(*p)[3] = 99;                   // 先解引用拿到数组，再取元素
printf("%d\n", arr[3]);         // 99
```

**`p + 1` 走多远？** 走 40 字节——因为指向的是一个完整的数组。

```c
printf("%p\n", (void *)p);
printf("%p\n", (void *)(p + 1));   // 相差 0x28 = 40
```

## 2.4 最实用场景：二维数组传参

```c
void print(int (*a)[4], int rows)      // 等价于 int a[][4]
{
    for (int i = 0; i < rows; i++)
        for (int j = 0; j < 4; j++)
            printf("%d ", a[i][j]);
}

int main(void)
{
    int m[3][4] = {{1,2,3,4},{5,6,7,8},{9,10,11,12}};
    print(m, 3);        // m 退化为指向"含 4 个 int 的数组"的指针
    return 0;
}
```

**为什么第二维不能省**？因为 `a[i]` 要算成 `*(a + i)`，编译器必须知道 `a + i` 一次跳多少字节。第一维是多少无所谓，**第二维决定步长**。

```c
void f(int a[][4], int rows);        // 正确
void f(int a[][], int rows);         // 错误：不知道步长
void f(int **a, int rows);           // 语法对，但语义错（a[i] 会当成指针解引用，崩溃）
```

最后这条最常见：**`int**` 不是二维数组**，它是"指向指针的指针"。

## 2.5 一个秒杀级例子

```c
int a[5] = {1, 2, 3, 4, 5};
int *p1 = (int *)(&a + 1);

printf("%d\n", *(a + 1));     // 2       a+1 走 4 字节
printf("%d\n", *(p1 - 1));    // 5       &a+1 走 20 字节，退 4 字节正好是 a[4]

printf("%zu %zu\n", sizeof(a), sizeof(&a));   // 20 和 8
// sizeof(a) = 20（整个数组）；sizeof(&a) = 8（一个指针）
```

**`&a` 的类型是 `int (*)[5]`**，不是 `int *`。这就是为什么要强转。

---

# 第 3 章 const 与指针的三种位置

## 3.1 一句话规则

> **const 离谁近，就锁谁。** 从右往左读，const 修饰它左边紧挨着的那个东西（如果没有左边，就是最左边）。

## 3.2 三种写法

```c
int x = 10, y = 20;

const int *p1 = &x;        // 指向常量的指针（pointer to const）
int * const p2 = &x;       // 常量指针（const pointer）
const int * const p3 = &x; // 指向常量的常指针
```

| 写法 | 别名 | `*p` 能改吗 | `p` 能改吗 | 一句话 |
|---|---|---|---|---|
| `const int *p` | 指向常量的指针 | 不能 | 能 | 内容只读，指针可移动 |
| `int * const p` | 常量指针 | 能 | 不能 | 指针锁死，内容可改 |
| `const int * const p` | 指向常量的常指针 | 不能 | 不能 | 全锁 |

**记忆口诀**：`const` 在 `*` **左边** = 锁内容；`const` 在 `*` **右边** = 锁指针。

```c
const int *p1 = &x;
// *p1 = 20;    // 编译错误：read-only
p1 = &y;        // OK

int * const p2 = &x;
*p2 = 20;       // OK
// p2 = &y;     // 编译错误：p2 是只读变量

const int * const p3 = &x;
// *p3 = 20;    // 错误
// p3 = &y;     // 错误

int const *p4 = &x;   // 和 const int *p1 完全等价（写法顺序无关）
```

## 3.3 const 不是"常量"，是"只读变量"

这是最容易误解的一点：

```c
const int N = 5;
int arr[N];        // × C 里错误（C++ 里合法）
switch (x) { case N: }   // × 错误：case 要整型常量表达式
```

**原因**：C 的 `const` 只在**编译期**阻止你赋值，它不产生"编译期常量"。要真正的常量请用：

```c
#define N 5            // 预处理替换，真常量
enum { N = 5 };        // 枚举常量，真常量
```

而 C++ 里 `const int N = 5;` 是编译期常量，可以直接做数组大小。这是 C 和 C++ 的一个真实差异。

**并且 const 是可以被绕过的**：

```c
const int a = 100;
int *p = (int *)&a;    // 强制去掉 const
*p = 200;              // 行为未定义：可能改掉，也可能崩溃（如果 a 在只读段）
```

这说明 `const` 是**给编译器和读代码的人看的约定**，不是硬件级的保护。

## 3.4 函数参数里的 const：接口契约

```c
size_t my_strlen(const char *s);       // 承诺：我不改你传进来的字符串
void print_matrix(const int (*m)[4], int rows);   // 承诺：只读
```

**好处有三个**：调用者放心、编译器能优化、能接受字符串常量（`my_strlen("abc")` 如果参数不是 const，某些编译器会警告）。

---

# 第 4 章 二级指针：什么时候真的需要它

## 4.1 一句话

**二级指针 = 存"指针变量地址"的变量**。它的存在只有一个理由：**你想修改调用者的那个指针**。

```c
int   a = 10;
int  *p = &a;
int **pp = &p;

**pp = 20;        // 两次解引用，改的是 a
printf("%d\n", a);  // 20
```

## 4.2 必须用二级指针的三个场景

### 场景一：在函数里让外面的指针指向新内存

```c
// 错误版本
void alloc_bad(int *p) {
    p = (int *)malloc(sizeof(int));   // 改的是形参副本
    *p = 100;
}
// 调用后外面的指针还是 NULL → 内存泄漏 + 崩溃

// 正确版本
void alloc_ok(int **p) {
    *p = (int *)malloc(sizeof(int));
    **p = 100;
}
int *q = NULL;
alloc_ok(&q);         // 传指针的地址
printf("%d\n", *q);   // 100
free(q);
```

### 场景二：修改指针数组里的元素

```c
void swap_ptr(const char **a, const char **b) {
    const char *t = *a;
    *a = *b;
    *b = t;
}
const char *names[] = {"A", "B"};
swap_ptr(&names[0], &names[1]);   // 现在 names 是 {"B", "A"}
```

### 场景三：链表的"头指针"可能被改

```c
void push_front(Node **head, int val);   // 头插，head 本身会变
void destroy(Node **head) {              // 销毁后置 NULL，防止悬垂
    /* ... */
    *head = NULL;
}
```

**判断方法**：如果一个函数可能需要"让调用者的指针指向别处"，就必须用二级指针。否则传一级指针足够（因为你可以改它指向的内容）。

## 4.3 三级指针？几乎不需要

```c
void f(int ***p);   // 只在"指针数组的指针"这类场景出现
```
看到三级以上，先怀疑设计有问题——通常说明应该用结构体把东西打包。

---

# 第 5 章 复杂声明解读法（右左法则）

## 5.1 规则

> 从**变量名**出发，**先向右**看（遇到 `()` 表示函数，`[]` 表示数组），**再向左**看（遇到 `*` 表示指针）。遇到括号就掉头，由内向外。

## 5.2 六个例子，逐个拆

**① `int *p[10]`**
从 p 出发 → 向右遇到 `[10]` → **p 是数组**，10 个元素 → 向左遇到 `*` → 元素是**指针** → 向左 `int`。

> **p 是数组，元素是 int 指针。**

**② `int (*p)[10]`**
从 p 出发 → 向右遇到 `)` → 掉头向左遇到 `*` → **p 是指针** → 出括号向右 `[10]` → 指向**数组** → `int`。

> **p 是指针，指向含 10 个 int 的数组。**

**③ `int *f(void)`**
从 f 出发 → 向右 `()` → **f 是函数** → 向左 `*` → 返回**指针** → `int`。

> **f 是函数，返回 int 指针。**（这就是"指针函数"）

**④ `int (*f)(void)`**
从 f 出发 → 向右 `)` → 向左 `*` → **f 是指针** → 向右 `()` → 指向**函数** → 返回 int。

> **f 是指针，指向"无参、返回 int"的函数。**（这就是"函数指针"）

**⑤ `char *(*f)(char *, int)`**
从 f → `)` → `*` → f 是指针 → `(char *, int)` → 指向函数，参数是 char* 和 int → 向左 `*` → 返回 char*。

> **f 是指针，指向"参数(char*, int)、返回 char*"的函数。**

**⑥ `int (*(*g)[10])(void)`**（能读懂这个就毕业了）
从 g → `)` → `*` → g 是指针 → `[10]` → 指向 10 元素数组 → `*` → 元素是指针 → `(void)` → 指向函数 → 返回 int。

> **g 是指针，指向"含 10 个函数指针的数组"，那些函数无参返回 int。**

## 5.3 用 typedef 把复杂度消灭

```c
typedef int (*Calc)(int, int);      // Calc 是一种"函数指针类型"

int add(int a, int b) { return a + b; }
Calc op = add;                       // 干净

Calc ops[4] = {add, sub, mul, divi}; // 函数指针数组，一眼看懂
```

**工程惯例**：只要指针声明超过两个符号，就用 typedef。评审时没人愿意读 `int (*(*f)(void))[10]`。

---

# 第 6 章 函数指针与指针函数

## 6.1 先分清这两个词

中文这两个词只差一个字，很多人背反了。**看最后一个字**：

| 术语 | 中心词 | 意思 | 声明 |
|---|---|---|---|
| **指针函数** | 函数 | 返回指针的**函数** | `int *f(void)` |
| **函数指针** | 指针 | 指向函数的**指针** | `int (*f)(void)` |

**口诀：名词在后。** "指针函数"重点是函数；"函数指针"重点是指针。

## 6.2 指针函数：返回值是指针

```c
// 正确：返回堆内存
int *make_array(int n) {
    int *p = (int *)malloc(n * sizeof(int));
    if (!p) return NULL;
    for (int i = 0; i < n; i++) p[i] = i;
    return p;              // 调用者负责 free
}

// 危险：返回局部数组
int *bad(void) {
    int a[10] = {0};
    return a;              // a 在函数返回时销毁，返回的是野指针
}

// 妥协：返回 static（不可重入，多线程会互相覆盖）
char *itoa_static(int v) {
    static char buf[32];
    snprintf(buf, sizeof buf, "%d", v);
    return buf;
}
```

**三个选项的取舍**：

| 方案 | 谁释放 | 线程安全 | 推荐度 |
|---|---|---|---|
| 返回 malloc 的内存 | 调用者 | 安全 | 项目里最常用 |
| 返回 static 缓冲 | 不用释放 | **不安全** | 只用于简单场景 |
| 调用者传入缓冲区 | 调用者 | 安全 | **最工程化** |

```c
// 最推荐的形态
void itoa_safe(int v, char *buf, size_t n) {
    snprintf(buf, n, "%d", v);
}
```

## 6.3 函数指针：指向函数的指针

```c
int add(int a, int b) { return a + b; }
int sub(int a, int b) { return a - b; }

int (*fp)(int, int) = add;      // 定义并初始化

printf("%d\n", fp(3, 4));       // 7     可以直接当函数名用
printf("%d\n", (*fp)(3, 4));    // 7     也可以显式解引用（等价）
fp = sub;                        // 可以换指向
printf("%d\n", fp(3, 4));       // -1
```

**为什么两种调用写法都行**：函数名本身就会退化为函数指针，`(*fp)` 解引用后又被转回函数指针，C 标准允许这种冗余。

## 6.4 函数指针数组：把 if-else 干掉

```c
int add(int a, int b) { return a + b; }
int sub(int a, int b) { return a - b; }
int mul(int a, int b) { return a * b; }

int (*ops[])(int, int) = {add, sub, mul};

int apply(int op, int a, int b) {
    if (op < 0 || op > 2) return 0;
    return ops[op](a, b);      // 一行替代 switch
}
```

**这就是"表驱动"**，也是后面 C++ 虚函数表的雏形。加一种运算只改数组，不改 `apply`。

## 6.5 回调函数：真正的用武之地

标准库的 `qsort` 是教科书案例：

```c
#include <stdlib.h>
#include <string.h>

int cmp_int(const void *a, const void *b) {
    int x = *(const int *)a;
    int y = *(const int *)b;
    return (x > y) - (x < y);      // 避免减法溢出，返回 -1/0/1
}

int cmp_str(const void *a, const void *b) {
    return strcmp(*(const char **)a, *(const char **)b);
}

int main(void) {
    int nums[] = {5, 2, 8, 1, 9};
    qsort(nums, 5, sizeof(int), cmp_int);

    const char *words[] = {"pear", "apple", "fig"};
    qsort(words, 3, sizeof(const char *), cmp_str);
    return 0;
}
```

**`qsort` 的设计思想值得学**：它不知道你的数据类型，所以把"比较"这件事交给你（函数指针），只负责排序逻辑。**这就是依赖倒置在 C 里的样子。**

写自己的通用排序器，也是这个套路：

```c
void my_sort(void *base, size_t n, size_t size,
             int (*cmp)(const void *, const void *)) {
    char *p = (char *)base;
    char tmp[64];                       // 假设元素不超过 64 字节
    for (size_t i = 0; i < n - 1; i++)
        for (size_t j = 0; j < n - 1 - i; j++)
            if (cmp(p + j * size, p + (j + 1) * size) > 0) {
                memcpy(tmp, p + j * size, size);
                memcpy(p + j * size, p + (j + 1) * size, size);
                memcpy(p + (j + 1) * size, tmp, size);
            }
}
```

## 6.6 返回函数指针的函数

```c
int add(int a, int b) { return a + b; }
int sub(int a, int b) { return a - b; }

// 写法一：直接写（难读）
int (*get_op(int i))(int, int) {
    return i == 0 ? add : sub;
}

// 写法二：用 typedef（推荐）
typedef int (*BinOp)(int, int);
BinOp get_op2(int i) { return i == 0 ? add : sub; }

int main(void) {
    printf("%d\n", get_op(0)(3, 4));    // 7
    return 0;
}
```

---

# 第 7 章 动态内存分配（深入）

## 7.1 复习四个函数

| 函数 | 原型 | 关键点 |
|---|---|---|
| `malloc` | `void *malloc(size_t n)` | n 字节，**不清零**，失败返回 NULL |
| `calloc` | `void *calloc(size_t cnt, size_t n)` | cnt×n 字节，**清零** |
| `realloc` | `void *realloc(void *p, size_t n)` | 调整大小，**返回值可能变** |
| `free` | `void free(void *p)` | 只解绑，**不修改指针值** |

## 7.2 三件必须做的事

```c
int *p = (int *)malloc(n * sizeof(int));
if (p == NULL) {                 // ① 必须判空
    perror("malloc");
    return -1;
}
memset(p, 0, n * sizeof(int));   // ② malloc 不清零
/* ... 使用 ... */
free(p);
p = NULL;                        // ③ 防悬垂
```

**`malloc(n * sizeof(int))` 的写法要养成习惯**：不要写 `malloc(40)`。原因有两个：可读性，以及**换平台（int 4→8 字节）时不至于错**。

## 7.3 realloc 的陷阱

```c
p = realloc(p, 100);      // × 危险：如果失败，p 被覆盖成 NULL，原内存泄漏
```

正确写法：

```c
int *q = (int *)realloc(p, 100);
if (q == NULL) {
    free(p);              // 原内存还在，先释放再退出
    return -1;
}
p = q;
```

**realloc 的三个行为**：

1. 原地扩展（后面空间够）→ 返回原指针
2. 搬到新位置 → 返回新指针，**旧内容自动拷贝过去，旧空间自动释放**
3. 失败 → 返回 NULL，**原指针仍然有效**

**所以"返回值可能不同"是唯一的记忆点**：永远用临时变量接收。

## 7.4 常见错误清单（每条都有真实事故）

| # | 错误 | 后果 | 正确做法 |
|---|---|---|---|
| 1 | `malloc(sizeof(ptr))` | 只申请 8 字节 | `sizeof(*ptr)` |
| 2 | 不判空 | 段错误 | `if (!p) {...}` |
| 3 | 忘了 free | 内存泄漏 | 配平 |
| 4 | free 后继续用 | 悬垂指针 | 立刻置 NULL |
| 5 | 重复 free | 崩溃 | 置 NULL 后 free(NULL) 安全 |
| 6 | free 栈地址 | 崩溃 | 只 free malloc 来的 |
| 7 | 越界写 | 踩坏堆管理结构 | 循环用 `<n` |
| 8 | `malloc(0)` | 不返回 NULL | 判 `n<=0` |
| 9 | 字符串忘算 `'\0'` | 少 1 字节 | `strlen(s)+1` |
| 10 | 结构体里指针成员没分配 | 写入非法地址 | 逐个成员分配 |

**第 5 条补充**：`free(NULL)` 是**合法且安全**的（什么都不做）。所以"释放后置 NULL"这个习惯能让重复释放变得无害。

## 7.5 柔性数组：结构体的变长尾巴

```c
struct packet {
    int len;
    char data[];        // 柔性数组成员，必须是最后一个，不占 sizeof
};

struct packet *mk(int n) {
    struct packet *p = malloc(sizeof(struct packet) + n);
    if (!p) return NULL;
    p->len = n;
    return p;
}
```

- `sizeof(struct packet)` = 4（只有 len）
- 数据区和结构体在**同一块内存**里，一次 malloc、一次 free
- 比"结构体 + char* 再单独 malloc"更快、更少碎片

**这是网络协议解析、内核代码里的标准手法。**

## 7.6 内存对齐与 sizeof

```c
struct A { int a; char b; double c; };   // 4 + 1(+3) + 8 = 16
struct B { int a; double c; char b; };   // 4(+4) + 8 + 1(+7) = 24
```

规则：每个成员的偏移必须是**min(成员大小, 对齐模数)** 的整数倍；结构体总大小是**最大成员大小**的整数倍。

**为什么**：CPU 一次总线周期读一个字，不对齐就要读两次再拼接。代价是空间，换的是速度。

---

# 第 8 章 第一册实操任务

按顺序做，每个都能用下面的命令验证：

```bash
gcc -g -Wall -Wextra -fsanitize=address,undefined 文件名.c -o 文件名 && ./文件名
```

## 任务 1：辨析五个声明

不运行，先写出答案，再写代码验证：

```c
int *a[3];          int (*b)[3];
const char *c;      char * const d;
int (*e)(int);
```

问题：每个的 `sizeof` 是多少（64 位）？哪些能改内容、哪些能改指针？

## 任务 2：二维数组传参

写 `void fill(int (*m)[4], int rows, int cols)`，把矩阵填成 `i*10+j`，再写 `print` 输出。要求**传参时不用 `[]` 写法**，只用指针写法。

## 任务 3：用 qsort 排结构体

```c
typedef struct { char name[20]; int score; } Student;
```
按分数降序排，分数相同按名字升序。**不允许用全局变量。**

## 任务 4：函数指针表

写一个计算器：`add/sub/mul/div` 四个函数，用函数指针数组派发，主函数读 `3 + 4` 这样的输入并输出结果。要求**不许出现 if-else 链判断运算符**。

## 任务 5：realloc 安全封装

```c
int grow(int **arr, int old_n, int new_n);
```
要求：扩展成功返回 0 并更新 `*arr`；失败返回 -1，且**原数组保持不变**（不能泄漏）。

## 任务 6：柔性数组

实现一个消息队列节点 `struct msg { int type; int len; char body[]; }`，写 `msg_new(type, body, len)` 和 `msg_free()`，用 ASan 验证无泄漏。

---

## 验收标准

- 任务 1：五个 `sizeof` 全对（3 个指针是 8，`int *a[3]` 是 24，`int (*b)[3]` 是 8）
- 任务 2：能解释"为什么第二维不能省"
- 任务 3：`qsort` 的 cmp 返回 `-1/0/1` 而不是直接相减
- 任务 4：新增一个 `mod` 只需改一行数组
- 任务 5：故意让 realloc 失败（传个巨大值），验证原数组还在
- 任务 6：ASan 报 0 leak

**做完这一册，指针这块基本没有盲区了。** 下一册进入数据组织：链表、栈、队列、排序。



---

## 第二册  链表 · 栈与队列 · 排序
## 数据结构入门：链表 · 栈与队列 · 排序

> 这一册的每个结构都要求**自己手写一遍**，不许直接调库。
> 原因很简单：STL 会替你管内存，你就永远学不会指针怎么连。

---

## 第 1 章 为什么需要链表

`malloc` 只给你"一段连续内存"。但内存用久了会碎：

```
总共还剩 10MB，但最大的连续块只有 2KB
→ 你要 4KB 数组，malloc 照样返回 NULL
```

链表用指针把这些零碎块串起来，**不要求连续**：

```
[数据|next] → [数据|next] → [数据|next] → NULL
   地址随意        地址随意        地址随意
```

| | 数组 | 链表 |
|---|---|---|
| 内存 | 必须连续、一次分配 | 分散、随用随申请 |
| 随机访问 | O(1) | O(n) |
| 头插 | O(n) | O(1) |
| 尾部插入 | O(1)（有位置） | O(n)（无尾指针时） |
| 扩容 | realloc 或新建+拷贝 | 直接 malloc 一个节点 |
| 缓存友好 | 高 | 低 |

**选型判断**：查得多用数组，增删多用链表，**不确定时先用数组**（现代 CPU 的缓存让数组经常赢）。

---

## 第 2 章 单链表（带头节点）全解

### 2.1 节点定义

```c
typedef struct node {
    int data;
    struct node *next;
} Node;
```

结构体不能包含自身**变量**（大小无法确定），但可以包含指向自身的**指针**（大小固定 8 字节）。

### 2.2 为什么带头节点（哨兵）

```
head → [ 空 | next ] → [ 1 | •] → [ 3 | •] → [ 5 | NULL ]
       哨兵(不存数据)      第一个真节点
```

三个好处：

1. **空表和非空表代码统一** —— 永远存在"前驱"，插入第一个节点不用特判
2. **删除首节点不用改头指针** —— 改的是 `head->next`
3. **所有操作都变成"改前驱的 next"** —— 一套逻辑走到底

代价：多一个节点的内存，遍历要 `head = head->next` 跳过它（最容易忘的一步）。

### 2.3 完整实现

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct node {
    int data;
    struct node *next;
} Node;

/* 创建空链表（只有哨兵） */
Node *list_create(void)
{
    Node *head = (Node *)malloc(sizeof(Node));
    if (head == NULL) return NULL;
    head->next = NULL;
    return head;
}

/* 头插：逆序 */
int list_push_front(Node *head, int val)
{
    Node *n = (Node *)malloc(sizeof(Node));
    if (n == NULL) return -1;
    n->data = val;
    n->next = head->next;    /* ① 新节点先接上原来的第一个 */
    head->next = n;          /* ② 哨兵再指向新节点 */
    return 0;
}

/* 尾插：保持顺序 */
int list_push_back(Node *head, int val)
{
    Node *pre = head;
    while (pre->next != NULL) pre = pre->next;   /* 停在最后一个真节点 */

    Node *n = (Node *)malloc(sizeof(Node));
    if (n == NULL) return -1;
    n->data = val;
    n->next = NULL;
    pre->next = n;
    return 0;
}

/* 遍历 */
void list_print(const Node *head)
{
    for (const Node *p = head->next; p != NULL; p = p->next)
        printf("%d -> ", p->data);
    printf("NULL\n");
}

/* 长度 */
int list_length(const Node *head)
{
    int n = 0;
    for (const Node *p = head->next; p != NULL; p = p->next) n++;
    return n;
}

/* 查找：返回节点指针，找不到返回 NULL */
Node *list_find(Node *head, int key)
{
    for (Node *p = head->next; p != NULL; p = p->next)
        if (p->data == key) return p;
    return NULL;
}

/* 删除第一个值等于 key 的节点 */
int list_remove(Node *head, int key)
{
    Node *pre = head;
    while (pre->next != NULL && pre->next->data != key)
        pre = pre->next;
    if (pre->next == NULL) return -1;      /* 没找到 */

    Node *del = pre->next;
    pre->next = del->next;                 /* 先跨过 */
    free(del);                             /* 再释放 */
    return 0;
}

/* 销毁：连哨兵一起 */
void list_destroy(Node *head)
{
    Node *cur = head;
    while (cur != NULL) {
        Node *next = cur->next;            /* 先记住下一个 */
        free(cur);                          /* 再释放当前 */
        cur = next;
    }
}

/* 反转（三指针） */
void list_reverse(Node *head)
{
    Node *pre = NULL;
    Node *cur = head->next;
    while (cur != NULL) {
        Node *next = cur->next;
        cur->next = pre;
        pre = cur;
        cur = next;
    }
    head->next = pre;
}

int main(void)
{
    Node *l = list_create();
    if (l == NULL) return 1;

    for (int i = 1; i <= 5; i++) list_push_back(l, i * 2);
    list_print(l);              /* 2 -> 4 -> 6 -> 8 -> 10 -> NULL */

    list_remove(l, 6);
    list_print(l);              /* 2 -> 4 -> 8 -> 10 -> NULL */

    list_reverse(l);
    list_print(l);              /* 10 -> 8 -> 4 -> 2 -> NULL */

    printf("len = %d\n", list_length(l));
    list_destroy(l);
    return 0;
}
```

### 2.4 三个必须想通的细节

**① 头插为什么必须"先接后断"**

```c
n->next = head->next;   /* 先接：新节点记住原来的第一个 */
head->next = n;         /* 后断：哨兵改指向新节点 */
```

写反了会怎样：`head->next = n` 之后，原来的第一个节点地址就丢了——**断链 + 内存泄漏**。

**② 尾插的循环条件**

```c
while (pre->next != NULL)    /* 正确：停在最后一个真节点 */
while (pre != NULL)          /* 错误：走出链表，segfault */
```

**③ 删除为什么要"先跨过再 free"**

```c
pre->next = del->next;   /* 先跨过：此时 del->next 还能读 */
free(del);               /* 再释放 */
```

反过来的话，`free(del)` 之后 `del->next` 读的是已释放内存——值可能是任何东西（悬垂指针）。

### 2.5 带尾指针的优化

每次尾插都 O(n) 太浪费。加一个 tail 指针：

```c
typedef struct {
    Node *head;   /* 哨兵 */
    Node *tail;   /* 指向最后一个真节点（空表时等于 head） */
    int   size;
} List;

void list_init(List *l) {
    l->head = (Node *)malloc(sizeof(Node));
    l->head->next = NULL;
    l->tail = l->head;
    l->size = 0;
}

void list_append(List *l, int val) {       /* O(1) */
    Node *n = (Node *)malloc(sizeof(Node));
    n->data = val;
    n->next = NULL;
    l->tail->next = n;
    l->tail = n;
    l->size++;
}
```

**注意**：删除尾节点时，`tail` 必须重新找（因为不知道前驱），除非改成双向链表。这是"用空间换时间"的经典权衡。

---

## 第 3 章 双向链表与循环链表

### 3.1 双向链表

```c
typedef struct dnode {
    int data;
    struct dnode *prev;
    struct dnode *next;
} DNode;
```

**好处**：删除某个节点时不用从头找前驱，O(1)；可以反向遍历。

```c
void dlist_insert_after(DNode *pos, int val)   /* 在 pos 之后插入 */
{
    DNode *n = (DNode *)malloc(sizeof(DNode));
    n->data = val;

    n->next = pos->next;
    n->prev = pos;
    if (pos->next != NULL) pos->next->prev = n;   /* 关键：原后继的 prev 也要改 */
    pos->next = n;
}

void dlist_remove(DNode *n)
{
    if (n->prev != NULL) n->prev->next = n->next;
    if (n->next != NULL) n->next->prev = n->prev;
    free(n);
}
```

**双向链表的坑**：`prev` 和 `next` 必须同时维护。**改了一半就断链**，且不会立刻报错。

### 3.2 循环链表

尾节点的 `next` 指回头节点（或第一个真节点）。用途：

- **约瑟夫环**
- 轮询调度
- 需要"从任意位置开始一直走"的场景

```c
/* 判断循环链表遍历结束：比较指针而不是判 NULL */
Node *p = head->next;
do {
    /* 处理 p */
    p = p->next;
} while (p != head->next);   /* 回到起点即结束 */
```

**如果判 `p != NULL` 会死循环**——循环链表里没有 NULL。

---

## 第 4 章 链表经典题（面试必考）

### 4.1 快慢指针：找中间节点

```c
Node *middle(Node *head)
{
    Node *slow = head->next, *fast = head->next;
    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
    }
    return slow;      /* 偶数个节点时返回中间偏后那个 */
}
```

**原理**：快指针速度是慢的两倍，快到头时慢正好在中间。

### 4.2 判断有环 + 找环入口

```c
int has_cycle(Node *head)
{
    Node *slow = head, *fast = head;
    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) return 1;
    }
    return 0;
}

Node *cycle_entry(Node *head)
{
    Node *slow = head, *fast = head;
    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {
            /* 相遇后，一个从头走，一个从相遇点走，速度相同 */
            Node *p = head;
            while (p != slow) { p = p->next; slow = slow->next; }
            return p;
        }
    }
    return NULL;
}
```

**数学原理**（记结论就行）：设头到入口距离 a，入口到相遇点距离 b，环长 L。相遇时快走了 a+b+L·k，慢走了 a+b，且快 = 2×慢 →

```
2(a+b) = a+b+kL  →  a = kL - b
```

含义：从头走 a 步，和从相遇点走 (L-b) 步，会同时到达入口。

### 4.3 删除倒数第 N 个

```c
int remove_nth_from_end(Node *head, int n)
{
    Node *fast = head, *slow = head;
    for (int i = 0; i < n; i++) {          /* fast 先走 n 步 */
        if (fast->next == NULL) return -1; /* n 超过长度 */
        fast = fast->next;
    }
    while (fast->next != NULL) {           /* 一起走，fast 到尾时 slow 在倒数第 n+1 个 */
        fast = fast->next;
        slow = slow->next;
    }
    Node *del = slow->next;
    slow->next = del->next;
    free(del);
    return 0;
}
```

**这个套路叫"双指针定距"**，滑动窗口、找倒数第 k 都用它。

### 4.4 合并两个有序链表

```c
Node *merge(Node *a, Node *b)     /* a、b 都带头节点，结果复用原节点 */
{
    Node dummy = {0, NULL};
    Node *tail = &dummy;

    Node *pa = a->next, *pb = b->next;
    while (pa != NULL && pb != NULL) {
        if (pa->data <= pb->data) { tail->next = pa; pa = pa->next; }
        else                      { tail->next = pb; pb = pb->next; }
        tail = tail->next;
    }
    tail->next = (pa != NULL) ? pa : pb;   /* 剩下那串整段接上 */
    return dummy.next;
}
```

**`dummy` 是栈上的哨兵**（不是 malloc 的），函数返回后它的 `next` 是有效的——这个技巧能省掉一堆"是不是第一个节点"的判断。

### 4.5 链表排序

| 方式 | 做法 | 复杂度 | 评价 |
|---|---|---|---|
| 换数据 | 求长度 + 两层冒泡，只交换 `data` | O(n²) | 简单，数据大时搬家成本高 |
| 换节点 | 三指针改链 | O(n²) | 面试考，容易写错 |
| **归并** | 快慢指针二分 + merge | **O(n log n)** | **链表最佳选择** |

**结论记这句**：链表适合**归并排序**和**插入排序**，不适合快排（无法随机访问，pivot 选不好就退化）。

```c
Node *merge_sort(Node *head)     /* head 是第一个真节点，非哨兵 */
{
    if (head == NULL || head->next == NULL) return head;

    Node *slow = head, *fast = head->next;
    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
    }
    Node *mid = slow->next;
    slow->next = NULL;                    /* 断开 */

    /* merge2 = 4.4 节 merge 的"不带哨兵"版本：
       两个参数都是第一个真节点，返回合并后的第一个真节点 */
    return merge2(merge_sort(head), merge_sort(mid));
}
```

---

## 第 5 章 栈

### 5.1 概念

**后进先出（LIFO）**。只在一端（栈顶）操作。

**栈的两个层面别混**：

- **内存的栈**：函数调用、局部变量，系统管，自动
- **数据结构栈**：你自己实现，手写 push/pop

### 5.2 顺序栈

```c
#define CAP 100

typedef struct {
    int data[CAP];
    int top;          /* 栈顶元素下标，-1 表示空 */
} Stack;

void stack_init(Stack *s) { s->top = -1; }
int  stack_empty(const Stack *s) { return s->top == -1; }
int  stack_full(const Stack *s) { return s->top == CAP - 1; }

int stack_push(Stack *s, int v) {
    if (stack_full(s)) return -1;
    s->data[++s->top] = v;    /* 先加下标，再存 */
    return 0;
}

int stack_pop(Stack *s, int *out) {
    if (stack_empty(s)) return -1;
    *out = s->data[s->top--];
    return 0;
}
```

**`top` 的两种约定不要混**：指向栈顶元素（初始 -1）或指向下一个空位（初始 0）。**混用是这类代码最常见的 bug。**

### 5.3 链式栈

```c
typedef struct snode {
    int data;
    struct snode *next;
} SNode;

typedef struct {
    SNode *top;    /* 直接指向栈顶，不设哨兵也行 */
} LStack;

int lstack_push(LStack *s, int v) {
    SNode *n = (SNode *)malloc(sizeof(SNode));
    if (!n) return -1;
    n->data = v;
    n->next = s->top;
    s->top = n;
    return 0;
}

int lstack_pop(LStack *s, int *out) {
    if (s->top == NULL) return -1;
    SNode *n = s->top;
    *out = n->data;
    s->top = n->next;
    free(n);
    return 0;
}
```

链式栈的 push/pop 就是**链表头插 + 头删**，O(1) 且不用预设容量。

### 5.4 三个经典应用

**① 括号匹配**

```c
int is_balanced(const char *s) {
    char st[256]; int top = -1;
    for (; *s; s++) {
        if (*s == '(' || *s == '[' || *s == '{') st[++top] = *s;
        else if (*s == ')' || *s == ']' || *s == '}') {
            if (top < 0) return 0;
            char c = st[top--];
            if ((*s == ')' && c != '(') ||
                (*s == ']' && c != '[') ||
                (*s == '}' && c != '{')) return 0;
        }
    }
    return top == -1;
}
```

**② 逆波兰表达式求值**

```c
int eval_rpn(const char *tokens[], int n) {
    int st[100], top = -1;
    for (int i = 0; i < n; i++) {
        const char *t = tokens[i];
        if (t[0] == '+' || t[0] == '-' || t[0] == '*' || t[0] == '/') {
            int b = st[top--], a = st[top--];
            switch (t[0]) {
                case '+': st[++top] = a + b; break;
                case '-': st[++top] = a - b; break;
                case '*': st[++top] = a * b; break;
                case '/': st[++top] = a / b; break;
            }
        } else {
            st[++top] = atoi(t);
        }
    }
    return st[top];
}
```

**③ 递归转非递归**（理解调用栈）

```c
/* 递归版 */
int fact(int n) { return n <= 1 ? 1 : n * fact(n - 1); }

/* 用显式栈模拟 */
int fact_iter(int n) {
    Stack s; stack_init(&s);
    while (n > 1) { stack_push(&s, n); n--; }
    int r = 1;
    int v;
    while (!stack_empty(&s)) { stack_pop(&s, &v); r *= v; }
    return r;
}
```

**递归的本质就是把参数压进系统的栈**。所有递归都能用显式栈改写，这就是"递归 → 迭代"的通用方法。

---

## 第 6 章 队列

### 6.1 概念

**先进先出（FIFO）**，尾部入队、头部出队。

### 6.2 循环队列（顺序实现的标准做法）

朴素数组队列"出队后前面空间浪费"，所以用**环形**：

```c
#define QCAP 8

typedef struct {
    int data[QCAP];
    int front;      /* 队头下标 */
    int rear;       /* 队尾的"下一个空位" */
} Queue;

void q_init(Queue *q) { q->front = q->rear = 0; }

int q_empty(const Queue *q) { return q->front == q->rear; }
int q_full(const Queue *q)  { return (q->rear + 1) % QCAP == q->front; }

int q_push(Queue *q, int v) {
    if (q_full(q)) return -1;
    q->data[q->rear] = v;
    q->rear = (q->rear + 1) % QCAP;
    return 0;
}

int q_pop(Queue *q, int *out) {
    if (q_empty(q)) return -1;
    *out = q->data[q->front];
    q->front = (q->front + 1) % QCAP;
    return 0;
}

int q_size(const Queue *q) {
    return (q->rear - q->front + QCAP) % QCAP;
}
```

**为什么要牺牲一个位置**：如果允许存满，`front == rear` 就无法区分"空"和"满"。三种解法：

| 方案 | 做法 | 代价 |
|---|---|---|
| **牺牲一格** | 判 `(rear+1)%N == front` 为满 | 容量少 1 |
| 加计数器 | 用 `size` 变量区分 | 多一个变量 |
| 加标志位 | `last_op_was_push` | 逻辑稍复杂 |

**面试常问**：为什么循环队列要留下一个空位。

### 6.3 链式队列

```c
typedef struct qnode { int data; struct qnode *next; } QNode;

typedef struct {
    QNode *front;   /* 队头（出队） */
    QNode *rear;    /* 队尾（入队） */
} LQueue;

int lq_push(LQueue *q, int v) {
    QNode *n = malloc(sizeof(QNode));
    if (!n) return -1;
    n->data = v;
    n->next = NULL;
    if (q->rear == NULL) q->front = q->rear = n;   /* 空队列特判 */
    else { q->rear->next = n; q->rear = n; }
    return 0;
}

int lq_pop(LQueue *q, int *out) {
    if (q->front == NULL) return -1;
    QNode *n = q->front;
    *out = n->data;
    q->front = n->next;
    if (q->front == NULL) q->rear = NULL;    /* 别忘：空了要同时清 rear */
    free(n);
    return 0;
}
```

**唯一的坑**：出队最后一个元素时，`rear` 必须一起置 NULL。忘了就会变成野指针。

### 6.4 优先队列与堆

队列的变种：出队顺序按**优先级**而非到达顺序。标准实现是**二叉堆**。

```c
/* 大顶堆：数组存完全二叉树，parent = (i-1)/2, child = 2i+1 / 2i+2 */
typedef struct { int *a; int n; int cap; } Heap;

static void swap(int *x, int *y) { int t = *x; *x = *y; *y = t; }

static void sift_up(Heap *h, int i) {
    while (i > 0) {
        int p = (i - 1) / 2;
        if (h->a[p] >= h->a[i]) break;
        swap(&h->a[p], &h->a[i]);
        i = p;
    }
}

static void sift_down(Heap *h, int i) {
    for (;;) {
        int l = 2 * i + 1, r = 2 * i + 2, m = i;
        if (l < h->n && h->a[l] > h->a[m]) m = l;
        if (r < h->n && h->a[r] > h->a[m]) m = r;
        if (m == i) break;
        swap(&h->a[m], &h->a[i]);
        i = m;
    }
}

void heap_push(Heap *h, int v) { h->a[h->n++] = v; sift_up(h, h->n - 1); }

int heap_pop(Heap *h, int *out) {
    if (h->n == 0) return -1;
    *out = h->a[0];
    h->a[0] = h->a[--h->n];
    sift_down(h, 0);
    return 0;
}
```

**push 和 pop 都是 O(log n)**。这就是 `priority_queue` / 堆排序 / Top-K 的地基。

---

## 第 7 章 排序算法

### 7.1 三种 O(n²)：先建立手感

```c
/* 冒泡：相邻比较交换，每轮把最大的推到末尾 */
void bubble(int *a, int n) {
    for (int i = 0; i < n - 1; i++) {
        int swapped = 0;
        for (int j = 0; j < n - 1 - i; j++)
            if (a[j] > a[j + 1]) {
                int t = a[j]; a[j] = a[j + 1]; a[j + 1] = t;
                swapped = 1;
            }
        if (!swapped) break;          /* 已有序，提前退出：最好 O(n) */
    }
}

/* 选择：每轮选最小的放到前面 */
void selection(int *a, int n) {
    for (int i = 0; i < n - 1; i++) {
        int min = i;
        for (int j = i + 1; j < n; j++)
            if (a[j] < a[min]) min = j;
        if (min != i) { int t = a[i]; a[i] = a[min]; a[min] = t; }
    }
}

/* 插入：把当前元素插到前面已排好的序列里（像整理扑克牌） */
void insertion(int *a, int n) {
    for (int i = 1; i < n; i++) {
        int key = a[i], j = i - 1;
        while (j >= 0 && a[j] > key) { a[j + 1] = a[j]; j--; }
        a[j + 1] = key;
    }
}
```

**插入排序是唯一"近乎有序时接近 O(n)"的**，也是标准库在小数组（<16 个元素）时的选择。

### 7.2 希尔排序：插入排序的加速版

```c
void shell(int *a, int n) {
    for (int gap = n / 2; gap > 0; gap /= 2)
        for (int i = gap; i < n; i++) {
            int key = a[i], j = i - gap;
            while (j >= 0 && a[j] > key) { a[j + gap] = a[j]; j -= gap; }
            a[j + gap] = key;
        }
}
```

**思想**：先让元素大跨度移动（远距离元素快速就位），最后 gap=1 时数组已基本有序，插入排序很快。

复杂度约 O(n^1.3)，**不稳定**（相等元素可能跨组交换）。

### 7.3 归并排序：稳定、O(n log n)、要额外空间

```c
static void merge_range(int *a, int *tmp, int lo, int mid, int hi) {
    int i = lo, j = mid + 1, k = lo;
    while (i <= mid && j <= hi)
        tmp[k++] = (a[i] <= a[j]) ? a[i++] : a[j++];   /* <= 保证稳定 */
    while (i <= mid) tmp[k++] = a[i++];
    while (j <= hi)  tmp[k++] = a[j++];
    for (int t = lo; t <= hi; t++) a[t] = tmp[t];
}

void merge_sort_rec(int *a, int *tmp, int lo, int hi) {
    if (lo >= hi) return;
    int mid = lo + (hi - lo) / 2;
    merge_sort_rec(a, tmp, lo, mid);
    merge_sort_rec(a, tmp, mid + 1, hi);
    merge_range(a, tmp, lo, mid, hi);
}

void merge_sort(int *a, int n) {
    int *tmp = (int *)malloc(n * sizeof(int));
    if (!tmp) return;
    merge_sort_rec(a, tmp, 0, n - 1);
    free(tmp);
}
```

**归并的三个特性**：唯一稳定的 O(n log n)；需要 O(n) 额外空间；**天然适合链表和外部排序**。

### 7.4 快速排序：平均最快，但会退化

```c
static int partition(int *a, int lo, int hi) {
    /* 三数取中，避免有序数组退化成 O(n²) */
    int mid = lo + (hi - lo) / 2;
    if (a[mid] < a[lo]) { int t = a[lo]; a[lo] = a[mid]; a[mid] = t; }
    if (a[hi]  < a[lo]) { int t = a[lo]; a[lo] = a[hi];  a[hi]  = t; }
    if (a[hi]  < a[mid]){ int t = a[mid];a[mid]= a[hi];  a[hi]  = t; }
    int pivot = a[mid];
    { int t = a[mid]; a[mid] = a[hi - 1]; a[hi - 1] = t; }

    int i = lo, j = hi - 1;
    for (;;) {
        while (a[++i] < pivot) {}
        while (a[--j] > pivot) {}
        if (i >= j) break;
        int t = a[i]; a[i] = a[j]; a[j] = t;
    }
    { int t = a[i]; a[i] = a[hi - 1]; a[hi - 1] = t; }
    return i;
}

void quick_sort_rec(int *a, int lo, int hi) {
    if (lo >= hi) return;
    if (hi - lo < 10) { /* 小数组用插入排序，工程优化 */
        for (int i = lo + 1; i <= hi; i++) {
            int key = a[i], j = i - 1;
            while (j >= lo && a[j] > key) { a[j + 1] = a[j]; j--; }
            a[j + 1] = key;
        }
        return;
    }
    int p = partition(a, lo, hi);
    quick_sort_rec(a, lo, p - 1);
    quick_sort_rec(a, p + 1, hi);
}
```

**快排的三个坑**：

1. **已排序数组 + 固定选第一个当 pivot → O(n²)**，必须三数取中或随机化
2. **递归深度最坏 O(n)**，可能爆栈；工程上用"先递归小的一半 + 尾递归优化"
3. **不稳定**

### 7.5 堆排序：O(n log n)、原地、不稳定

```c
static void heapify(int *a, int n, int i) {
    for (;;) {
        int l = 2 * i + 1, r = 2 * i + 2, m = i;
        if (l < n && a[l] > a[m]) m = l;
        if (r < n && a[r] > a[m]) m = r;
        if (m == i) break;
        int t = a[m]; a[m] = a[i]; a[i] = t;
        i = m;
    }
}

void heap_sort(int *a, int n) {
    for (int i = n / 2 - 1; i >= 0; i--) heapify(a, n, i);   /* 建堆 O(n) */
    for (int i = n - 1; i > 0; i--) {
        int t = a[0]; a[0] = a[i]; a[i] = t;                 /* 堆顶换到末尾 */
        heapify(a, i, 0);                                     /* 剩下的重新调整 */
    }
}
```

**唯一"最坏也是 O(n log n) 且不需要额外空间"的排序**。这就是它存在于标准库的原因（`partial_sort`）。

### 7.6 非比较排序：计数 / 桶 / 基数

```c
void counting_sort(int *a, int n, int maxv) {   /* 值域 [0, maxv] */
    int *cnt = (int *)calloc(maxv + 1, sizeof(int));
    for (int i = 0; i < n; i++) cnt[a[i]]++;
    int k = 0;
    for (int v = 0; v <= maxv; v++)
        while (cnt[v]-- > 0) a[k++] = v;
    free(cnt);
}
```

**O(n + k)，但要求值域有限**。适合年龄、分数、ASCII 这类。数据范围大时会浪费大量内存。

### 7.7 对比总表（背这张就够）

| 算法 | 平均 | 最坏 | 空间 | 稳定 | 适用场景 |
|---|---|---|---|---|---|
| 冒泡 | O(n²) | O(n²) | O(1) | √ | 教学，几乎不用 |
| 选择 | O(n²) | O(n²) | O(1) | × | 交换次数最少（n-1 次） |
| 插入 | O(n²) | O(n²) | O(1) | √ | **小数组 / 近乎有序** |
| 希尔 | O(n^1.3) | O(n²) | O(1) | × | 中等规模 |
| 归并 | O(n log n) | O(n log n) | **O(n)** | √ | **要求稳定 / 链表 / 外部排序** |
| 快排 | O(n log n) | **O(n²)** | O(log n) | × | **通用最快**，要注意 pivot |
| 堆排 | O(n log n) | O(n log n) | O(1) | × | 最坏情况有保证 / Top-K |
| 计数 | O(n+k) | O(n+k) | O(k) | √ | 值域小的整数 |

**三个必须记住的结论**：

1. **没有"最好的排序"**，只有"最合适的"
2. **稳定 = 相等元素相对顺序不变**，多关键字排序时必须稳定（如先按分数排，再按姓名排）
3. 实际工程里 `qsort` 用的是"快排 + 插入排序（小数组）+ 三数取中"

---

## 第 8 章 第二册实操任务

编译命令：

```bash
gcc -g -Wall -Wextra -fsanitize=address,undefined 文件名.c -o 文件名 && ./文件名
```

### 任务 1：链表库（15 个函数）

```c
Node *list_create(void);
void  list_destroy(Node *head);
int   list_push_front(Node *head, int v);
int   list_push_back(Node *head, int v);
int   list_insert(Node *head, int pos, int v);   /* 第 pos 个之前 */
int   list_remove_val(Node *head, int v);
int   list_remove_pos(Node *head, int pos);
int   list_remove_all(Node *head, int v);
Node *list_find(Node *head, int v);
int   list_length(Node *head);
void  list_reverse(Node *head);
void  list_sort(Node *head);
Node *list_middle(Node *head);
int   list_has_cycle(Node *head);
void  list_print(Node *head);
```

**验收**：空表、单节点、删唯一节点、删头、删尾，五种情况全跑通；ASan 报 0 leak。

### 任务 2：用栈判断回文

读一个字符串，用栈判断是否回文。**不许用 `strrev` 或数组反转**。

### 任务 3：循环队列

实现 `q_init/q_push/q_pop/q_empty/q_full/q_size`，容量 8。写测试：连续 push 7 个、pop 3 个、再 push 3 个，验证不丢数据。

### 任务 4：八个排序统一测试

同一个随机数组（10000 个），分别用 8 种排序跑一遍，输出**耗时**和**是否有序**。要求：

- 用 `clock()` 或 `clock_gettime` 计时
- 每个排序都验证结果正确
- 观察：快排和归并的差距、插入排序在"近乎有序"数组上的表现

### 任务 5（挑战）：Top-K

100 万个随机数里找最大的 10 个，**不许全部排序**。用堆实现，复杂度 O(n log k)。

---

## 验收标准

- 任务 1：五种边界全过
- 任务 2：空串、单字符、奇数长度、偶数长度都对
- 任务 3：`q_size` 在环回后仍然正确
- 任务 4：能看到"快排 > 归并 > 希尔 > 插入 > 选择 ≈ 冒泡"这个量级差
- 任务 5：内存占用不超过 O(k)



---

## 第三册  文件 · 被跳过的章节 · 走向 C++
## 文件操作 · 被跳过的章节 · 走向 C++

> 这一册收尾 C 语言：文件、位运算、预处理器、结构体进阶、链接与存储期，
> 最后用一章把 C 的知识"翻译"成 C++，让你进 C++ 时不是从零开始。

---

# 第 1 章 文件操作

## 1.1 核心模型：一切皆流

C 把文件看成**一串字节**，你拿到的是一个 `FILE *` 句柄：

```
你的程序  ←→  FILE 结构体（缓冲区）  ←→  磁盘
                  ↑
            读写位置指针在移动
```

**为什么要缓冲区**：磁盘一次读写几个字节太慢，系统攒一批（常见 4KB/8KB）再一起做。副作用是：

> **不 `fclose`，缓冲区里的数据可能还在内存里，文件是空的。**

这是新手最常见的"写了但文件没内容"。

## 1.2 打开与关闭

```c
FILE *fopen(const char *path, const char *mode);
int   fclose(FILE *fp);      /* 成功返回 0，失败 EOF */
```

**mode 全表**（背这张）：

| mode | 文件不存在 | 文件已存在 | 读 | 写 |
|---|---|---|---|---|
| `"r"` | **返回 NULL** | 打开 | √ | × |
| `"w"` | 新建 | **清空** | × | √ |
| `"a"` | 新建 | 末尾追加 | × | √ |
| `"r+"` | 返回 NULL | 打开 | √ | √ |
| `"w+"` | 新建 | **清空** | √ | √ |
| `"a+"` | 新建 | 末尾追加 | √ | √ |

加 `b` 表示二进制：`"rb"`、`"wb+"`、`"ab"`。

```c
FILE *fp = fopen("data.txt", "r");
if (fp == NULL) {
    perror("fopen");     /* 打印 "fopen: No such file or directory" */
    return -1;
}
/* ... */
fclose(fp);
```

**规矩**：每个 `fopen` 必须有一个 `fclose`，和 `malloc/free` 一样配平。

## 1.3 字符读写

```c
int fputc(int ch, FILE *fp);    /* 成功返回写入的字符，失败 EOF */
int fgetc(FILE *fp);            /* 成功返回字符（提升为 int），末尾/出错返回 EOF */
```

**为什么返回 int 不返回 char**：因为要用 `EOF`（一般是 −1）表示结束，而 `char` 装不下"−1 和 0xFF 的区别"。

```c
int ch;                          /* 必须是 int */
while ((ch = fgetc(fp)) != EOF) {
    putchar(ch);
}
```

```c
char ch;                         /* 在 unsigned char 平台上会死循环 */
while ((ch = fgetc(fp)) != EOF) { }
```

**这就是那个经典坑**：`fgetc` 返回 0xFF 时，`char`（无符号）等于 255，永远不等于 −1，循环不停。

## 1.4 行读写与 feof 的陷阱

```c
char *fgets(char *buf, int n, FILE *fp);
int   fputs(const char *s, FILE *fp);
```

`fgets` 三条规则：

1. 最多读 **n−1** 个字符（留一位给 `'\0'`）
2. 遇到 `'\n'` 停止，**并把 `'\n'` 也读进去**
3. 结束时自动补 `'\0'`

```c
char buf[1024];
while (fgets(buf, sizeof buf, fp) != NULL) {
    printf("%s", buf);        /* buf 里可能自带 '\n'，别再加 */
}
```

**`feof` 为什么不能用**：

```c
while (!feof(fp)) {          /* 错：会多输出一次 */
    char c = fgetc(fp);
    printf("%c", c);
}
```

`feof` 看的是**标志位**，而标志位要"读到末尾失败之后"才置位。你判断时它还是假的，于是又进一次循环。

> **企业开发中能不用 feof 就不用**。用返回值判断。

```c
while ((c = fgetc(fp)) != EOF) { ... }        /* 对 */
while (fgets(buf, n, fp) != NULL) { ... }      /* 对 */
```

## 1.5 格式化读写

```c
int fprintf(FILE *fp, const char *fmt, ...);
int fscanf(FILE *fp, const char *fmt, ...);
```

```c
fprintf(fp, "%d %s %.2f\n", 1, "apple", 3.5);
fscanf(fp, "%d %s %lf", &id, name, &price);     /* 注意 & 和 %lf */
```

**坑**：`fscanf` 的返回值是"成功赋值的项数"，必须检查：

```c
if (fscanf(fp, "%d %s %lf", &id, name, &price) != 3) {
    /* 格式不匹配或到文件尾 */
}
```

**坑 2**：`%s` 不检查缓冲区大小，和 `scanf` 一样危险。用 `%19s` 限宽。

## 1.6 块读写（二进制专用）

```c
size_t fwrite(const void *ptr, size_t size, size_t nmemb, FILE *fp);
size_t fread (void *ptr, size_t size, size_t nmemb, FILE *fp);
/* 返回"成功的元素个数"，不是字节数 */
```

**单位陷阱**：

```c
/* 文件里是 9 个字节 "lnj\0it666" */
fread(buf, 1, 1024, fp);   /* 每次 1 字节 → 全部读到 */
fread(buf, 4, 1024, fp);   /* 每次 4 字节 → [lnj\0][it66]，最后 1 字节凑不满 4，取不到 */
```

**判断读全的标准**：返回值要和 `nmemb` 比。

```c
if (fread(&p, sizeof p, 1, fp) != 1) { /* 没读到一个完整的 */ }
```

三种正确姿势：

```c
while (fread(buf, 4, 1, fp) == 1)  { }    /* 每次一个 4 字节元素 */
while (fread(buf, 1, 4, fp) == 4)  { }    /* 每次最多 4 字节 */
while (fread(buf, 1, 1, fp) == 1)  { }    /* 一次 1 字节，最通用 */
```

## 1.7 定位

```c
long ftell(FILE *fp);                              /* 距文件头字节数，失败 -1 */
int  fseek(FILE *fp, long off, int whence);        /* 成功 0，失败 -1 */
void rewind(FILE *fp);                             /* = fseek(fp, 0, SEEK_SET) */
/* whence: SEEK_SET(0) 头 / SEEK_CUR(1) 当前 / SEEK_END(2) 尾 */
```

两个经典用法：

```c
/* 求文件大小 */
fseek(fp, 0, SEEK_END);
long size = ftell(fp);
rewind(fp);

/* 定点改写（覆盖，不插入） */
fseek(fp, 7, SEEK_SET);
fputs("ABC", fp);
```

**注意**：`fwrite` 之后要读，必须 `fseek/rewind`，因为读写指针在移动。而且 **`fwrite` 之后要 `fflush` 或 `fseek` 才能切到读模式**（标准规定写和读之间必须有定位操作）。

## 1.8 文本 vs 二进制

| | 存什么 | 例子 | 用什么 |
|---|---|---|---|
| 文本 | ASCII，一字符一字节 | `.c` `.txt` `.csv` | fputc/fgetc、fputs/fgets、fprintf/fscanf |
| 二进制 | 内存原样拷贝 | `.exe` `.png` `.dat` | fwrite/fread |

```c
int n = 666;
fprintf(f, "%d", n);              /* 3 字节：'6''6''6' */
fwrite(&n, sizeof n, 1, f);       /* 4 字节：9A 02 00 00（小端） */
```

**Windows 特有**：文本模式下 `\n` 会被自动转成 `\r\n`（写入）或反过来（读取）。所以 **Windows 下读写二进制必须加 `b`**，否则文件会变成怪东西。Linux/macOS 不区分。

## 1.9 结构体与链表持久化

```c
typedef struct { char name[20]; int age; double score; } Student;

/* 写单个 */
Student s = {"Tom", 20, 88.5};
FILE *fp = fopen("stu.dat", "wb");
fwrite(&s, sizeof s, 1, fp);
fclose(fp);

/* 读单个 */
Student t;
fp = fopen("stu.dat", "rb");
if (fread(&t, sizeof t, 1, fp) == 1) printf("%s\n", t.name);
fclose(fp);
```

**结构体数组**：

```c
fwrite(arr, sizeof(Student), n, fp);                 /* 一次写 n 个 */

while (fread(&t, sizeof t, 1, fp) == 1) { ... }       /* 循环读 */
```

**链表存盘的关键**：

```c
int save_list(Node *head, const char *path)
{
    FILE *fp = fopen(path, "wb");
    if (!fp) return -1;
    for (Node *p = head->next; p; p = p->next)
        fwrite(&p->data, sizeof(int), 1, fp);   /* 只存数据域！ */
    fclose(fp);
    return 0;
}

Node *load_list(const char *path)
{
    FILE *fp = fopen(path, "rb");
    if (!fp) return NULL;
    Node *head = list_create();
    int v;
    while (fread(&v, sizeof v, 1, fp) == 1)
        list_push_back(head, v);                 /* 读回来重建链 */
    fclose(fp);
    return head;
}
```

**为什么不能直接 `fwrite(node, sizeof(Node), 1, fp)`**：`next` 是地址，**换一个进程/换一次运行地址就无效**。存盘只存内容，指针读回来重建。

这叫**序列化**——你已经见过它的雏形了。

## 1.10 其他常用函数

| 函数 | 作用 |
|---|---|
| `fflush(fp)` | 强制把缓冲区写盘（`fflush(stdin)` 是非标准，别用） |
| `ferror(fp)` | 是否发生错误 |
| `clearerr(fp)` | 清除错误/结束标志 |
| `remove(path)` | 删除文件 |
| `rename(old, new)` | 重命名/移动 |
| `tmpfile()` | 创建临时文件，关闭即删 |
| `setvbuf(fp, buf, mode, size)` | 自定义缓冲区 |

---

# 第 2 章 位运算与位字段

## 2.1 六个运算符

```
&  与（清零/取位）      |  或（置1）      ^  异或（翻转）
~  取反                 << 左移（×2^n）    >> 右移（÷2^n）
```

**右移的两种**：无符号补 0；有符号通常补符号位（算术右移），但**标准未规定**，别依赖。

## 2.2 六个必背套路

```c
x & 1                 /* 判奇偶：比 x % 2 快，且对负数也正确 */
x & (x - 1)           /* 清掉最低位的 1 */
x & -x                /* 取出最低位的 1（lowbit，树状数组用） */
x ^ x = 0             /* 异或自己为 0 */
x ^ y ^ y = x         /* 异或两次还原（加密的基础） */
x << 1                /* 乘 2；x >> 1 除 2（对无符号） */
```

**统计二进制里 1 的个数**：

```c
int popcount(unsigned x) {
    int n = 0;
    while (x) { x &= x - 1; n++; }    /* 循环次数 = 1 的个数 */
    return n;
}
```

**交换两个数（不用临时变量）**：

```c
a ^= b; b ^= a; a ^= b;
```

**注意**：如果 a 和 b 是同一个变量（或同一地址），会变成 0。所以这个技巧**只能用于确定不同的两个变量**。

## 2.3 位字段（bit-field）

```c
struct flags {
    unsigned int ready  : 1;    /* 占 1 位 */
    unsigned int error  : 1;
    unsigned int mode   : 3;    /* 占 3 位，取值 0-7 */
    unsigned int        : 0;    /* 强制下一个成员从新字节开始（无名位域） */
    unsigned int count  : 8;
};
```

**用途**：协议头、硬件寄存器、省内存。

**三个坑**：

1. **位域的布局由编译器决定**（从低位还是高位开始、能不能跨字节），**不可移植**。跨平台传数据时不要用位域。
2. 不能取地址（`&f.ready` 非法），因为它不是独立对象。
3. 位域类型只建议用 `unsigned int` / `signed int` / `_Bool`。

## 2.4 大小端的判断

```c
/* 方法一：union */
int is_little_endian(void) {
    union { unsigned int i; unsigned char c[4]; } u;
    u.i = 1;
    return u.c[0] == 1;      /* 低地址存低字节 → 小端 */
}

/* 方法二：指针 */
int is_little_endian2(void) {
    unsigned int x = 1;
    return *(unsigned char *)&x == 1;
}
```

| | 低地址存什么 | 典型平台 |
|---|---|---|
| **小端** | 低字节 | x86、ARM（默认） |
| **大端** | 高字节 | 网络字节序、部分嵌入式 |

```c
/* 端口转换 */
#include <arpa/inet.h>
htonl(x);   /* host to network long：转成大端 */
ntohl(x);   /* 反向 */
```

**嵌入式必知**：串口收数据、解析协议帧时，字节序搞反会让数值变成天文数字。

---

# 第 3 章 预处理器深入

## 3.1 #define 的三个陷阱

```c
#define SQUARE(x) x * x
SQUARE(2+3)        /* 展开成 2+3*2+3 = 11，不是 25 */

#define SQUARE(x) ((x) * (x))     /* 对：参数和整体都加括号 */
```

```c
#define MAX(a, b) a > b ? a : b
int m = MAX(x, y) * 2;    /* 展开成 x > y ? x : y * 2，优先级错 */
#define MAX(a,b) ((a) > (b) ? (a) : (b))   /* 对 */
```

```c
#define SQR(x) ((x) * (x))
int i = 3;
SQR(i++)     /* 展开成 ((i++) * (i++)) —— i 被加了两次！ */
```

**结论**：宏的参数**不要有副作用**（`i++`、`f()`）。这是宏和函数的本质区别——**宏是文本替换，不计算参数**。

## 3.2 宏名和参数之间不能有空格

```c
#define MAX (a, b) ((a) > (b) ? (a) : (b))
/* 这会被当成：把 "MAX" 定义成 "(a, b) ((a) > (b) ? (a) : (b))"
   因为 MAX 后面有空格，不再被识别为函数式宏 */
```

## 3.3 `#` 和 `##`

```c
#define STR(x) #x          /* # 把参数变成字符串 */
STR(hello)                 /* → "hello" */

#define CAT(a, b) a##b     /* ## 拼接 */
int CAT(var, 1) = 10;      /* → int var1 = 10; */
```

**实用场景**：批量生成代码、调试打印。

```c
#define LOG(fmt, ...) fprintf(stderr, "[%s:%d] " fmt "\n", __FILE__, __LINE__, ##__VA_ARGS__)
LOG("x = %d", x);
```

## 3.4 可变参数宏

```c
#define DEBUG(fmt, ...) printf("[DBG] " fmt "\n", __VA_ARGS__)
DEBUG("a = %d, b = %d", 1, 2);

#define DEBUG2(fmt, ...) do { \
    printf("[DBG] " fmt "\n", ##__VA_ARGS__); \
} while (0)
```

**为什么要包 `do { } while (0)`**：让宏在 `if (x) DEBUG(...); else ...` 里能正确工作。**这是宏的标准写法，记住。**

## 3.5 条件编译

```c
#ifdef _WIN32
    #include <windows.h>
#elif defined(__linux__)
    #include <unistd.h>
#else
    #error "unsupported platform"
#endif
```

```c
#if DEBUG_LEVEL >= 2
    printf("detail: %d\n", x);
#endif

#ifndef NDEBUG
    #define ASSERT(c) ((c) ? (void)0 : abort())
#else
    #define ASSERT(c) ((void)0)
#endif
```

**注意**：`#if` 里的表达式在**编译期**求值，只能用常量、宏、`defined`，**不能用变量**。

## 3.6 头文件保护

```c
/* student.h */
#ifndef STUDENT_H
#define STUDENT_H

typedef struct { int id; char name[20]; } Student;
void student_print(const Student *s);

#endif
```

或者（现代编译器都支持）：

```c
#pragma once
```

| | 传统守卫 | `#pragma once` |
|---|---|---|
| 标准 | 是（C89） | 否（但 GCC/Clang/MSVC 全支持） |
| 速度 | 稍慢（要读文件） | 快 |
| 同一文件多路径 | 能处理硬链接不同路径 | 按文件识别，更稳 |

**工程上推荐 `#pragma once`**，团队统一即可。

## 3.7 预定义宏（调试必备）

```c
__FILE__      当前文件名
__LINE__      当前行号
__func__      当前函数名（C99）
__DATE__      编译日期
__TIME__      编译时间
__STDC__      是否标准 C
```

```c
#define CHECK(cond) do { \
    if (!(cond)) { \
        fprintf(stderr, "%s:%d: check failed: %s\n", __FILE__, __LINE__, #cond); \
        abort(); \
    } \
} while (0)
```

---

# 第 4 章 结构体进阶

## 4.1 内存对齐与 offsetof

```c
#include <stddef.h>

struct A {
    int    a;     /* 偏移 0，占 4 */
    char   b;     /* 偏移 4，占 1，后面补 3 */
    double c;     /* 偏移 8，占 8 */
};                /* 总大小 16 */

printf("%zu\n", sizeof(struct A));          /* 16 */
printf("%zu\n", offsetof(struct A, c));     /* 8 */
```

**规则**：成员偏移必须是 `min(成员大小, 对齐模数)` 的整数倍；总大小是最大成员大小的整数倍。

**优化惯例**：**成员按大小从大到小排**，能减少填充。

```c
struct B { int a; char b; double c; };   /* 16 */
struct C { int a; double c; char b; };   /* 24 —— 同样的成员，多 8 字节 */
```

**改对齐模数**（嵌入式、协议常用）：

```c
#pragma pack(push, 1)      /* 1 字节对齐，不留填充 */
struct Packet { char type; int len; };
#pragma pack(pop)
```

**代价**：不对齐访问在某些架构（ARM 早期、部分 DSP）上会直接崩溃或变慢。网络协议解析可以用，其余场景慎用。

## 4.2 柔性数组

```c
struct msg {
    int type;
    int len;
    char body[];      /* 柔性数组成员：必须是最后一个，sizeof 不算它 */
};

struct msg *mk(int n) {
    struct msg *m = malloc(sizeof(struct msg) + n);
    if (!m) return NULL;
    m->type = 1;
    m->len = n;
    return m;
}
```

**为什么比"结构体 + char* 单独 malloc"好**：
- 一次 malloc / 一次 free
- 数据与头部内存相邻，缓存友好
- 少一个指针（省 8 字节）+ 少一次间接寻址

这是网络协议栈、内核代码的标准手法。

## 4.3 结构体作为"简易类"

C 没有类，但可以做"C 风格的面向对象"：

```c
typedef struct {
    int x, y;
    void (*move)(struct Point *self, int dx, int dy);   /* 函数指针成员 */
} Point;

static void point_move(Point *self, int dx, int dy) {
    self->x += dx;
    self->y += dy;
}

Point point_new(int x, int y) {
    return (Point){x, y, point_move};
}

int main(void) {
    Point p = point_new(1, 2);
    p.move(&p, 3, 4);          /* 手动传 self */
    return 0;
}
```

**这就是 C++ 的 `this`**。你已经能看到 `p.move(&p, ...)` 里那个 `&p` 有多啰嗦——C++ 的 `p.move(3,4)` 就是把它藏起来了。

---

# 第 5 章 作用域 · 链接 · 存储期

## 5.1 三个概念别混

| 概念 | 回答什么 |
|---|---|
| **作用域**（scope） | 名字在**代码的哪里**可见 |
| **链接**（linkage） | 名字在**哪些文件**可见 |
| **存储期**（storage duration） | 变量**活多久** |

## 5.2 作用域

```c
int g;                      /* 文件作用域 */
void f(void) {
    int a;                  /* 块作用域 */
    { int b; }              /* b 只在这个块里 */
    for (int i = 0; i < 3; i++) { }   /* i 只在 for 里 */
}
```

## 5.3 链接：static 的真正含义

| 写法 | 链接 | 意义 |
|---|---|---|
| 全局变量（无 static） | 外部链接 | 其他 .c 也能用（需 extern 声明） |
| `static` 全局变量 | 内部链接 | **只在本 .c 可见** |
| `static` 函数 | 内部链接 | **只在本 .c 可调用** |
| 局部变量 | 无链接 | — |

**"static 修饰全局变量/函数 = 私有化"** —— 这是它在工程里最主要的用途，用来避免多文件同名冲突。

## 5.4 存储期：static 局部变量为什么能累积

```c
void f(void) {
    static int n = 0;    /* 只初始化一次，存在静态区 */
    n++;
    printf("%d ", n);    /* 1 2 3 */
}

void g(void) {
    static int m;        /* 未初始化 → 自动为 0，且只初始化一次 */
    m = 0;               /* 每次调用都重新赋值！ */
    m++;
    printf("%d ", m);    /* 1 1 1 */
}
```

**关键区分**：累积与否取决于**"初始化"是不是在 static 声明里做的**，而不是取决于后面怎么赋值。

## 5.5 四种存储期

| 存储期 | 谁有 | 生命周期 | 初值 |
|---|---|---|---|
| 自动（auto） | 普通局部变量 | 块结束 | 垃圾 |
| 静态（static） | 全局、static 局部 | 整个程序 | 0 |
| 动态（allocated） | malloc 来的 | 到 free | 垃圾 |
| 线程（thread_local） | `_Thread_local` | 线程 | 0 |

## 5.6 多文件工程标准结构

```c
/* stack.h —— 只放声明 */
#ifndef STACK_H
#define STACK_H
#define STACK_CAP 100

typedef struct { int data[STACK_CAP]; int top; } Stack;
void stack_init(Stack *s);
int  stack_push(Stack *s, int v);
#endif
```

```c
/* stack.c —— 放定义，内部的东西加 static */
#include "stack.h"

static int is_full(const Stack *s) { return s->top == STACK_CAP - 1; }  /* 私有 */

void stack_init(Stack *s) { s->top = -1; }

int stack_push(Stack *s, int v) {
    if (is_full(s)) return -1;
    s->data[++s->top] = v;
    return 0;
}
```

```c
/* main.c */
#include "stack.h"
int main(void) { Stack s; stack_init(&s); stack_push(&s, 1); return 0; }
```

```bash
gcc -Wall -Wextra main.c stack.c -o app
```

---

# 第 6 章 其他必须知道的

## 6.1 命令行参数

```c
int main(int argc, char *argv[])
{
    /* argc：参数个数（含程序名）；argv[0] 是程序路径 */
    for (int i = 0; i < argc; i++)
        printf("argv[%d] = %s\n", i, argv[i]);
    return 0;
}
```

```bash
./app -n 5 input.txt
# argc = 4，argv[1] = "-n"，argv[3] = "input.txt"
```

**注意**：`argv` 的字符串**可以修改**（标准允许），但不要修改 `argv` 数组本身。

## 6.2 可变参数

```c
#include <stdarg.h>

int sum(int count, ...)
{
    va_list ap;
    va_start(ap, count);        /* 从最后一个具名参数之后开始 */
    int total = 0;
    for (int i = 0; i < count; i++)
        total += va_arg(ap, int);    /* 必须知道类型！ */
    va_end(ap);
    return total;
}
```

**三大限制**：

1. **必须自己知道参数个数和类型**（编译器不管）
2. `va_arg` 的类型写错就是未定义行为
3. 不能对 `float` 用 `va_arg`（会被提升为 `double`），要写 `va_arg(ap, double)`

**这就是 `printf` 类型不匹配会出问题的原因。**

## 6.3 未定义行为清单（C 语言最危险的部分）

| 行为 | 例子 |
|---|---|
| 数组越界 | `a[10]` 访问 `int a[10]` |
| 悬垂指针 | `free(p)` 后再用 `p` |
| 有符号整数溢出 | `INT_MAX + 1` |
| 除以零 | `x / 0` |
| 未初始化变量读取 | `int a; printf("%d", a);` |
| 同一表达式多次修改同一变量 | `i++ + i++` |
| `printf` 格式与参数不匹配 | `printf("%d", 3.14)` |
| `char` 溢出 | `char c = 300;` |

**"未定义"不是"随便一个值"，而是"编译器可以做任何事"**——包括让你的程序看起来正常运行。

## 6.4 调试三件套

```bash
# 1) 编译期：把所有警告打开，警告即错误
gcc -Wall -Wextra -Werror -pedantic -std=c17

# 2) 运行期：AddressSanitizer 抓内存错误（越界、泄漏、UAF）
gcc -g -fsanitize=address,undefined a.c -o a && ./a

# 3) gdb：断点、单步、看栈
gdb ./a
# (gdb) break main
# (gdb) run
# (gdb) next / step / print x / bt
```

**ASan 是最值得养成的习惯**：它在力扣上永远不会提醒你，但你写嵌入式代码时，一次野指针就是一次现场事故。

---

# 第 7 章 从 C 到 C++

> 这一章不教你全部 C++，只做一件事：**把你会的东西翻译过去**。你会发现自己已经会了一半。

## 7.1 引用：指针的语法糖

```c
/* C：传指针 */
void swap(int *a, int *b) { int t = *a; *a = *b; *b = t; }
swap(&x, &y);
```

```cpp
// C++：传引用
void swap(int &a, int &b) { int t = a; a = b; b = t; }
swap(x, y);              // 不用 &
```

**引用的三条规则**：

1. 必须**定义时初始化**，之后不能改绑
2. 没有"空引用"（不像指针可以 NULL）
3. 底层实现还是地址，但语法上像值

```cpp
int &r = x;      // r 是 x 的别名
r = 10;          // x 变成 10
// int &r2;      // 错误：必须初始化
```

**什么时候用引用，什么时候用指针**：
- 参数"必须有效、不能为空" → 引用
- 参数"可能为空"、需要指针算术 → 指针

## 7.2 函数重载与默认参数

```cpp
int    add(int a, int b);
double add(double a, double b);      // 同名，参数类型不同
double add(double a, double b, double c = 0);   // 默认参数
```

**C 做不到**（C 里函数名就是符号名，不能重复）。C++ 通过**名字修饰**（name mangling）实现——把参数类型编进符号名。

**这解释了一个常见问题**：C++ 调用 C 库为什么要 `extern "C"`——因为 C 的符号名没有修饰。

## 7.3 namespace

```cpp
namespace math {
    int add(int a, int b) { return a + b; }
}

math::add(1, 2);
```

**解决的是**：C 里只能用 `static` 或长前缀（`stack_init`、`stack_push`）防重名。

## 7.4 new / delete

```cpp
int *p = new int(10);          // 分配并初始化
int *arr = new int[100];       // 数组
delete p;
delete[] arr;                  // 注意 []
```

| | malloc/free | new/delete |
|---|---|---|
| 构造/析构 | 不调用 | **调用** |
| 返回值 | void*（要强转） | 正确类型 |
| 失败 | 返回 NULL | **抛异常** |
| 大小 | 手动算 | 自动 |

**最大区别**：`new` 会调构造函数，`delete` 会调析构函数。这是 RAII 的基础。

## 7.5 类：构造函数与析构函数

```cpp
class Stack {
public:
    Stack(int cap = 100) : data_(new int[cap]), top_(-1), cap_(cap) {}   // 构造函数
    ~Stack() { delete[] data_; }                                          // 析构函数
    void push(int v) { if (top_ + 1 < cap_) data_[++top_] = v; }
    int pop() { return data_[top_--]; }
private:
    int *data_;
    int  top_;
    int  cap_;
};
```

**对比 C 版本**：

```c
typedef struct { int *data; int top; int cap; } Stack;
int stack_init(Stack *s, int cap);    /* 要手动调 */
void stack_free(Stack *s);            /* 要记得调 */
```

C++ 里这两件事**自动发生**：栈上对象离开作用域自动析构，所以**不会忘记释放**。

## 7.6 RAII：C++ 最重要的思想

```cpp
class FileGuard {
public:
    explicit FileGuard(const char *path) : fp_(fopen(path, "r")) {}
    ~FileGuard() { if (fp_) fclose(fp); }
    FILE *get() const { return fp_; }
    bool ok() const { return fp_ != nullptr; }
private:
    FILE *fp_;
};

void read() {
    FileGuard f("data.txt");
    if (!f.ok()) return;
    /* ... 用 f.get() ... */
}   // 无论怎么返回，fclose 都会执行
```

**这就是 C 里"每个 fopen 都要 fclose"的自动化版本。** 你的 `Transaction` 类（第二册没用，第一册提过）也是同一个思路。

C 的等价物是 `goto cleanup`：

```c
int f(void) {
    int ret = -1;
    FILE *fp = NULL;
    int *buf = NULL;

    fp = fopen(...); if (!fp) goto cleanup;
    buf = malloc(...); if (!buf) goto cleanup;
    /* ... 干活 ... */
    ret = 0;
cleanup:
    free(buf);
    if (fp) fclose(fp);
    return ret;
}
```

**C++ 的 RAII 就是这个模式的语言级自动化。** 你已经会它的 C 版本了。

## 7.7 用类重写链表（对比练习）

```cpp
class List {
public:
    List() : head_(new Node{0, nullptr}) {}
    ~List() {
        Node *p = head_;
        while (p) { Node *n = p->next; delete p; p = n; }
    }
    void push_front(int v) {
        head_->next = new Node{v, head_->next};
    }
    void print() const {
        for (Node *p = head_->next; p; p = p->next) std::cout << p->data << " ";
        std::cout << "\n";
    }
private:
    struct Node { int data; Node *next; };
    Node *head_;
};
```

**注意**：这个类还有 bug——**默认拷贝构造会导致双重释放**。这正是 C++ 要学"三法则/五法则"的原因：

```cpp
List(const List &) = delete;              // 禁止拷贝（最简单）
List &operator=(const List &) = delete;
```

## 7.8 你进 C++ 时已经会的东西

| C 里练过的 | C++ 里对应 | 你已经会的比例 |
|---|---|---|
| `struct` + 一组函数 | 类 + 成员函数 | 80% |
| 函数指针表 | 虚函数 / `std::function` | 60% |
| `malloc/free` 配平 | 构造/析构 / RAII | 70% |
| `goto cleanup` | RAII | 90% |
| `typedef int (*Calc)(int,int)` | `using Calc = std::function<int(int,int)>` | 70% |
| 手写链表/栈/队列 | STL 容器 | 60% |
| 宏 | `constexpr` / 模板 / inline 函数 | 50% |

**你的优势**：你知道内存怎么摆、指针怎么连、free 忘写会怎样。**这是直接学 Java/Python 的人永远缺的一课。**

**你的短板**：没写过"一个类管自己的资源"，没被"拷贝一份就双重释放"坑过。所以进 C++ 后前两周重点是**三件事**：构造函数、析构函数、拷贝控制。

---

# 第 8 章 第三册实操任务

## 任务 1：文件工具集

写三个程序：

```c
/* wc.c：统计行数、单词数、字符数 */
void count_file(const char *path, int *lines, int *words, int *chars);

/* copy.c：逐字节复制 + 分块复制两个版本，比较耗时 */
int copy_file_byte(const char *src, const char *dst);
int copy_file_block(const char *src, const char *dst);

/* encode.c：异或加密/解密（同一个函数） */
int encode_file(const char *src, const char *dst, unsigned char key);
```

**验收**：用 `cmp` 验证复制正确；解密后和原文一致。

## 任务 2：学生成绩管理系统（综合）

要求：

- `Student` 结构体（学号、姓名、三科成绩、总分）
- 链表存储
- 文件持久化（启动时加载，退出时保存）
- 功能：增、删、改、查、按总分排序、统计平均分
- 用多文件组织（`student.h` / `student.c` / `main.c`）
- 全流程 ASan 无泄漏

**这是把前两册+这一册全部串起来的一道题。**

## 任务 3：位图

实现一个 1000 位的位图（bitset）：

```c
typedef struct { unsigned char *bits; size_t n; } Bitmap;
Bitmap *bm_new(size_t n);
void    bm_set(Bitmap *b, size_t i);
void    bm_clear(Bitmap *b, size_t i);
int     bm_test(const Bitmap *b, size_t i);
void    bm_free(Bitmap *b);
```

**用在**：判断 100 万个整数中哪些出现过，内存只用 125KB（而不是 4MB）。

## 任务 4：宏与预处理器

写一个 `LOG(level, fmt, ...)` 宏，要求：

- 输出格式 `[LEVEL] file:line func: message`
- `level` 低于 `MIN_LEVEL` 时**完全不产生代码**（不是运行时判断）
- 能正确处理 `if (x) LOG(...); else ...`

## 任务 5：C → C++ 重写

把任务 2 的 `Stack` 或链表改写成 C++ 类：

- 构造函数 / 析构函数自动管理内存
- 禁止拷贝（`= delete`）
- 用 `std::vector` 存数据（对比手写数组）
- 用 `g++ -fsanitize=address` 验证无泄漏

---

# 附录 A 编译命令速查

```bash
# 基本
gcc -Wall -Wextra -std=c17 main.c -o app

# 调试版（必须加 -g）
gcc -g -Wall -Wextra -fsanitize=address,undefined main.c -o app

# 多文件
gcc -g -Wall -Wextra main.c stack.c file.c -o app

# 分步编译（大工程）
gcc -c stack.c -o stack.o
gcc -c main.c  -o main.o
gcc main.o stack.o -o app

# 优化版（发布）
gcc -O2 -DNDEBUG main.c -o app

# 生成汇编看编译器做了什么
gcc -S -O0 main.c -o main.s
```

---

# 附录 B 全书易错清单（50 条精选）

**指针**
1. `int *p[10]` 是数组，`int (*p)[10]` 是指针
2. `const int *p` 锁内容，`int *const p` 锁指针
3. 二级指针才改得了调用者的指针
4. 数组名退化为指针后 `sizeof` 变成 8
5. 返回局部数组地址 = 野指针

**内存**
6. `malloc` 不清零，`calloc` 清零
7. `realloc` 用临时变量接收返回值
8. `free` 后必须置 NULL
9. `free(NULL)` 是安全的
10. `malloc(0)` 不返回 NULL
11. `sizeof(ptr)` ≠ `sizeof(*ptr)`
12. 字符串要 `strlen+1`

**链表**
13. 头插必须"先接后断"
14. 删除必须"先跨过再 free"
15. 销毁必须先存 next
16. 遍历要跳过哨兵

**文件**
17. 不 `fclose` 数据可能没写盘
18. `feof` 要"先读后判断"
19. `fgetc` 返回值必须用 `int` 接
20. `fread`/`fwrite` 返回的是元素个数
21. 指针不能直接存盘
22. Windows 二进制模式必须加 `b`

**位运算**
23. `x & (x-1)` 清最低位 1
24. 异或交换不能用于同一变量
25. 位域布局不可移植

**预处理**
26. 宏参数和整体都要加括号
27. 宏参数不能有副作用
28. 宏名和括号之间不能有空格
29. 多语句宏用 `do {} while(0)` 包

**语言**
30. `const` 在 C 里不是编译期常量
31. `static` 局部变量只初始化一次
32. `static` 全局变量 = 文件私有
33. 有符号整数溢出是未定义行为
34. `i++ + i++` 是未定义行为
35. `printf("%d", 3.14)` 是未定义行为

---

# 附录 C 三册学习路径

```
第一册（指针与内存）    4–5 天
   ↓ 能做任务 1–6
第二册（链表栈队排序）   10–14 天
   ↓ 能做任务 1–5
第三册（文件与其他）     6–8 天
   ↓ 能做任务 1–5
总览：一个"学生成绩管理系统"把所有点串起来
   ↓
C++ 入门（引用、类、RAII、STL）
```

**判断自己能不能进 C++ 的标准**：

能不看任何资料，从零写一个"带头节点的链表 + 文件持久化"的完整程序，用 `student.h/student.c/main.c` 三个文件组织，ASan 报 0 leak。

达到这个标准，C 语言这块就不用再回头了。
