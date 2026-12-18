---
title: C 语言深入：指针四兄弟到数据结构
aliases:
  - C 高阶语法
  - 数据结构实操
tags:
  - 编程/C语言
  - 数据结构
  - 教程
created: 2026-11-17
---

# C 语言深入：指针四兄弟到数据结构

> 从"看得懂语法"到"知道为什么要这样设计"。
> 每一节都给出可编译的完整代码，不要只读——**打字比读三遍有用**。

---

# 第一部分　指针的四种变体

## 0. 一切的起点：`[]` 和 `()` 的优先级高于 `*`

理解这四个概念只需要一条规则：

```
后缀运算符 [] 和 ()  的优先级  高于  *  （解引用）
```

所以读声明时，**从变量名出发，先往右看，再往左看**（"右左法则"）：

```c
int *a[10];     // a 先跟 [10] 结合 → 是数组 → 再看左边 int* → 元素是 int 指针
int (*b)[10];   // 括号强制 b 先跟 * 结合 → 是指针 → 再看右边 [10] → 指向 int[10]
```

**一句话口诀：**

> **括号里的`*`先结合 → 是指针；`[]` 先结合 → 是数组。**

---

## 1. 指针数组（Array of Pointers）

**定义**：一个数组，里面的每个元素都是指针。

```c
int *arr[5];      // 5 个元素的数组，每个元素是 int*
```

内存布局：

```
arr[0] ──┐
arr[1] ──┤
arr[2] ──┤  这 5 个格子各存一个地址（8 字节 × 5 = 40 字节）
arr[3] ──┤
arr[4] ──┘
```

### 1.1 典型用途一：字符串数组（最常用）

```c
#include <stdio.h>

int main(void)
{
    /* 指针数组：每个元素指向一个字符串常量 */
    const char *menu[] = {
        "New Project",
        "Open File",
        "Save",
        "Exit"
    };

    int n = sizeof(menu) / sizeof(menu[0]);   /* = 4 */

    for (int i = 0; i < n; i++) {
        printf("%d. %s\n", i + 1, menu[i]);
    }
    return 0;
}
```

**关键对比**——为什么要用指针数组，而不是二维数组？

```c
const char menu1[4][16] = { "New Project", "Open File", "Save", "Exit" };  /* 4×16 = 64 字节 */
const char *menu2[]     = { "New Project", "Open File", "Save", "Exit" };  /* 4×8 + 字符串常量 = 32 + 22 字节 */
```

| | 二维 char 数组 | 指针数组 |
|---|---|---|
| 内存 | 每行必须等宽（按最长字符串分配 16 字节），**浪费** | 各行长度各自合适，**紧凑** |
| 排序 | 交换要 `strcpy` 复制 16 字节 | 只交换 8 字节的指针，**快得多** |
| 修改内容 | 可以逐个字符改 | 指向常量时**不能改**（只读段） |

**排序字符串，用指针数组就变成"排指针"**：

```c
#include <stdio.h>
#include <string.h>

static void sort_strings(const char *arr[], int n)
{
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - 1 - i; j++) {
            if (strcmp(arr[j], arr[j + 1]) > 0) {
                const char *t = arr[j];      /* 只换指针，不动字符串本身 */
                arr[j] = arr[j + 1];
                arr[j + 1] = t;
            }
        }
    }
}

int main(void)
{
    const char *words[] = { "pear", "apple", "fig", "banana" };
    int n = sizeof(words) / sizeof(words[0]);

    sort_strings(words, n);

    for (int i = 0; i < n; i++) printf("%s\n", words[i]);
    /* 输出：apple  banana  fig  pear */
    return 0;
}
```

> 这就是 `qsort` 能高效排序任意类型数据的原因——**它排的是"元素"，元素可以是指针**。

### 1.2 典型用途二：动态二维数组（不规则行）

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int rows = 3;
    int *mat[3];                  /* 指针数组，3 行 */

    /* 每行长度可以不同 */
    mat[0] = malloc(2 * sizeof(int));
    mat[1] = malloc(4 * sizeof(int));
    mat[2] = malloc(3 * sizeof(int));

    if (!mat[0] || !mat[1] || !mat[2]) { /* 处理失败 */ }

    for (int j = 0; j < 2; j++) mat[0][j] = j;
    for (int j = 0; j < 4; j++) mat[1][j] = j * 10;
    for (int j = 0; j < 3; j++) mat[2][j] = j * 100;

    for (int i = 0; i < rows; i++) {
        int len = (i == 0) ? 2 : (i == 1) ? 4 : 3;
        for (int j = 0; j < len; j++) printf("%4d", mat[i][j]);
        printf("\n");
    }

    for (int i = 0; i < rows; i++) free(mat[i]);
    return 0;
}
```

**这就是"锯齿数组"（jagged array）**——每行长度可以不一样，二维数组做不到。

### 1.3 典型用途三：嵌入式里的查表

```c
/* 用指针数组做"命令表"，比一堆 if-else 干净 */
typedef void (*cmd_fn)(void);

static void cmd_led_on(void)  { /* ... */ }
static void cmd_led_off(void) { /* ... */ }
static void cmd_reset(void)   { /* ... */ }

static const struct {
    const char *name;
    cmd_fn      fn;
} cmd_table[] = {
    { "led_on",  cmd_led_on  },
    { "led_off", cmd_led_off },
    { "reset",   cmd_reset   },
};
```

这里 `cmd_table` 是结构体数组，每个结构体里有一个 `const char *`（指针）和一个函数指针——**指针数组的思想在实践中无处不在**。

---

## 2. 数组指针（Pointer to an Array）

**定义**：一个指针，指向"整个数组"。

```c
int (*p)[5];      // p 是一个指针，指向 int[5] 这个整体
```

### 2.1 最关键的差异：`+1` 跳过多少

这是理解数组指针的核心。看两个声明的 `+1` 行为：

```c
int arr[5] = {10, 20, 30, 40, 50};

int *p1 = arr;        /* 指向第一个元素 */
int (*p2)[5] = &arr;  /* 指向整个数组 */

printf("%p\n", (void*)p1);
printf("%p\n", (void*)(p1 + 1));   /* 差 4 字节（一个 int） */

printf("%p\n", (void*)p2);
printf("%p\n", (void*)(p2 + 1));   /* 差 20 字节（整个数组） */
```

| 表达式 | 类型 | `+1` 跳过 |
|---|---|---|
| `p1` | `int *` | 4 字节（1 个 int） |
| `p2` | `int (*)[5]` | 20 字节（5 个 int） |

**图示**：

```
p1 ──→ [10][20][30][40][50]
         ↑
        p1+1 指向这

p2 ──→ ┌─────────────────┐
        │ [10][20][30][40][50] │  ← 整个数组算一个"单位"
        └─────────────────┘
                p2+1 指向数组之后
```

### 2.2 真正的战场：二维数组的行指针

**二维数组 `int a[3][4]` 的本质，是"3 个元素的数组，每个元素是 int[4]"**。

```c
int a[3][4] = {
    {1,  2,  3,  4},
    {5,  6,  7,  8},
    {9, 10, 11, 12}
};
```

| 表达式 | 类型 | 含义 |
|---|---|---|
| `a` | `int (*)[4]` | 指向第 0 行（整个 int[4]） |
| `a + 1` | `int (*)[4]` | 指向第 1 行，地址 +16 字节 |
| `a[i]` | `int *` | 第 i 行首元素地址（退化） |
| `a[i][j]` | `int` | 具体的值 |
| `*(a + i) + j` | `int *` | 等于 `a[i] + j` |
| `*(*(a + i) + j)` | `int` | 等于 `a[i][j]` |

**用数组指针遍历二维数组**：

```c
#include <stdio.h>

void print_matrix(int (*m)[4], int rows)   /* 形参就是数组指针 */
{
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < 4; j++) {
            printf("%3d", m[i][j]);        /* m[i] 是第 i 行，类型 int* */
        }
        printf("\n");
    }
}

int main(void)
{
    int a[3][4] = {
        { 1,  2,  3,  4},
        { 5,  6,  7,  8},
        { 9, 10, 11, 12}
    };
    print_matrix(a, 3);
    return 0;
}
```

> **为什么形参不能写成 `int **m`？**
> 因为 `int **` 是"指向 int* 的指针"，每次 `+1` 跳 8 字节；而 `int (*)[4]` 每次 `+1` 跳 16 字节。
> **二维数组传参必须用数组指针，用 `int**` 会导致地址计算全错，程序崩溃或读到垃圾。**

### 2.3 数组指针 VS 二维数组的区别

```c
int a[3][4];            /* 真·二维数组：3×4×4 = 48 字节，内存连续 */
int (*p)[4] = a;        /* p 只是"知道怎么走"的指针，不拥有内存 */

int *mat[3];            /* 指针数组：3 个指针，各指向一块独立内存 */
```

| | 真二维数组 | 指针数组模拟的二维 |
|---|---|---|
| 内存 | **连续** 48 字节 | 行与行**不连续**（各自 malloc） |
| 传参类型 | `int (*)[4]` | `int **` |
| 释放 | 不用释放 | 逐行 free |
| 缓存友好 | 好（连续访问快） | 差（跳内存页） |

**嵌入式里优先用真二维数组**——缓存友好、没有碎片、不用释放。

---

## 3. 指针函数（Function Returning Pointer）

**定义**：返回值为指针的**函数**。落脚点是"函数"。

```c
int *find(int *arr, int n, int target);   /* 返回 int* 的函数 */
```

### 3.1 例子：返回数组中的最大值地址

```c
#include <stdio.h>

int *find_max(int *arr, int n)
{
    if (n <= 0) return NULL;

    int *pmax = &arr[0];
    for (int i = 1; i < n; i++) {
        if (arr[i] > *pmax) pmax = &arr[i];
    }
    return pmax;              /* 返回的是数组内部的地址，安全 */
}

int main(void)
{
    int data[] = {3, 7, 2, 9, 5};
    int *p = find_max(data, 5);

    if (p) {
        printf("max = %d, index = %ld\n", *p, p - data);
        *p = 100;             /* 通过返回的指针可以直接改原数组 */
        printf("after: data[3] = %d\n", data[3]);
    }
    return 0;
}
```

### 3.2 ⚠️ 最经典的致命错误：返回局部变量地址

```c
int *bad(void)
{
    int x = 42;
    return &x;            /* 严重错误！x 在函数返回后已销毁 */
}

int main(void)
{
    int *p = bad();
    printf("%d\n", *p);   /* 未定义行为：可能崩溃、可能读到垃圾、可能"看起来正常" */
    return 0;
}
```

**为什么危险**：`x` 在栈上，函数返回后栈帧被回收，那块内存随时会被别的函数覆盖。**"看起来正常"是最可怕的**——它会在某个时刻突然错，且极难定位。

**三种安全的返回指针方式**：

| 方式 | 例子 | 说明 |
|---|---|---|
| 返回**传入的指针** | `int *find_max(int *arr, ...)` | 指向调用者的内存，最安全 |
| 返回 **static 变量** | `static int buf[10]; return buf;` | 全局生命周期，但**不可重入、非线程安全** |
| 返回 **malloc 的指针** | `int *p = malloc(...); return p;` | 调用者负责 free，嵌入式慎用 |

```c
/* 方式二：static，嵌入式里很常见（返回固定缓冲区） */
char *get_version(void)
{
    static char ver[] = "v1.0.3";
    return ver;
}
```

### 3.3 嵌入式实例：返回寄存器地址

在 STM32 的 HAL 库里，外设的"基地址 + 偏移"最终就是一个指针：

```c
/* 简化示意：GPIOA 的 ODR 寄存器地址 */
volatile uint32_t *p_odr = &GPIOA->ODR;
*p_odr |= (1U << 5);        /* 置位 PA5 */
```

`&GPIOA->ODR` 就是"取一个指针"，本质是 `0x4001080C` 这个地址被当成 `volatile uint32_t*`。

---

## 4. 函数指针（Pointer to Function）

**定义**：一个指针，指向函数。落脚点是"指针"。

```c
int (*pf)(int, int);      /* pf 是一个指针，指向"两个 int 参数返回 int"的函数 */
```

### 4.1 基础用法

```c
#include <stdio.h>

int add(int a, int b) { return a + b; }
int sub(int a, int b) { return a - b; }
int mul(int a, int b) { return a * b; }

int main(void)
{
    int (*op)(int, int) = add;      /* 赋值为函数名（函数名就是地址） */

    printf("%d\n", op(3, 4));       /* 7 */
    op = sub;
    printf("%d\n", op(3, 4));       /* -1 */
    op = mul;
    printf("%d\n", op(3, 4));       /* 12 */

    /* 两种等价的调用写法 */
    printf("%d %d\n", (*op)(5, 6), op(5, 6));
    return 0;
}
```

> `(*op)(5,6)` 和 `op(5,6)` 完全等价。C 语言里函数指针调用时 `*` 可以省略，因为 `op` 已经是地址了。

### 4.2 核心价值：把"行为"当参数传（回调）

这是函数指针唯一不可替代的地方——**让调用者决定被调用者做什么**。

```c
#include <stdio.h>

/* 通用遍历：对数组中每个元素执行 action */
void for_each(int *arr, int n, void (*action)(int))
{
    for (int i = 0; i < n; i++) {
        action(arr[i]);
    }
}

static void print_item(int v) { printf("%d ", v); }
static void double_item(int v) { printf("%d ", v * 2); }
static void square_item(int v) { printf("%d ", v * v); }

int main(void)
{
    int data[] = {1, 2, 3, 4, 5};

    printf("原始: ");  for_each(data, 5, print_item);  printf("\n");
    printf("两倍: ");  for_each(data, 5, double_item); printf("\n");
    printf("平方: ");  for_each(data, 5, square_item); printf("\n");
    return 0;
}
```

**如果不使用函数指针，就要写三个几乎一样的循环**——这是所有重复代码的根源。

### 4.3 函数指针数组：状态机与命令表

```c
#include <stdio.h>

typedef enum { ST_IDLE, ST_RUN, ST_ERROR, ST_COUNT } state_t;

static state_t do_idle(void)  { printf("IDLE  -> RUN\n");   return ST_RUN;   }
static state_t do_run(void)   { printf("RUN   -> IDLE\n");  return ST_IDLE;  }
static state_t do_error(void) { printf("ERROR -> IDLE\n");  return ST_IDLE;  }

/* 函数指针数组：下标就是状态值 */
static state_t (*const state_table[ST_COUNT])(void) = {
    [ST_IDLE]  = do_idle,
    [ST_RUN]   = do_run,
    [ST_ERROR] = do_error,
};

int main(void)
{
    state_t s = ST_IDLE;
    for (int i = 0; i < 5; i++) {
        s = state_table[s]();      /* 查表跳转，没有 switch */
    }
    return 0;
}
```

> **为什么嵌入式偏爱这种写法？**
> `switch` 编译后是一串比较跳转，而查表是一个间接跳转——**执行时间与状态数量无关**，实时性更好。代价是可读性略降，所以适合"状态多、切换频繁"的场景。

### 4.4 嵌入式实例一：中断向量表

STM32 启动文件里那张表，本质就是**函数指针数组**：

```c
/* startup_stm32f103xb.s 的 C 语言等价物（简化） */
typedef void (*vector_t)(void);

__attribute__((section(".isr_vector")))
const vector_t g_pfnVectors[] = {
    (vector_t)0x20005000,          /* 第 0 项：初始栈顶（不是函数！） */
    Reset_Handler,                 /* 第 1 项：复位入口 */
    NMI_Handler,
    HardFault_Handler,
    MemManage_Handler,
    /* ... 后面几十项 */
    USART1_IRQHandler,             /* 你配的串口中断 */
};
```

**芯片上电时，硬件做两件事**：

1. 读 `[0]` 作为栈顶 MSP
2. 读 `[1]` 作为入口，跳过去执行

中断发生时同理——硬件按中断号 `n` 查 `[16 + n]`，跳过去。**这就是"中断"的实现机制，没有魔法**。

### 4.5 嵌入式实例二：HAL 的回调函数

```c
/* HAL 内部持有你的回调指针（简化示意） */
static void (*gpio_exti_callback)(uint16_t pin) = NULL;

void HAL_GPIO_EXTI_RegisterCallback(void (*cb)(uint16_t))
{
    gpio_exti_callback = cb;
}

/* 中断服务函数里调用 */
void EXTI15_10_IRQHandler(void)
{
    uint16_t pin = /* 判断哪个引脚触发 */;
    if (gpio_exti_callback) gpio_exti_callback(pin);   /* 转给你的函数 */
}
```

你在 CubeMX 工程里重写 `HAL_GPIO_EXTI_Callback()` 之所以能生效，靠的就是 **weak 符号 + 函数指针/函数重定义**这套机制。

### 4.6 ⚠️ 易错点清单

| 错误写法 | 问题 | 正确写法 |
|---|---|---|
| `int *f(int)` vs `int (*f)(int)` | 前者是"返回int*的函数"，后者是"函数指针" | 分清括号位置 |
| `pf = add()` | `add()` 是调用，返回值不是地址 | `pf = add;` |
| `int (*pf)() = &add;` | `&add` 和 `add` 都行，但没必要 | `pf = add;` |
| `void (*p)(void); p();` | p 未初始化，野指针 | 先赋值或判空 |
| 用 `==` 比较两个函数指针 | **标准不保证**函数地址唯一（内联/去重） | 比较 ID 或枚举 |

---

## 5. 四个概念总对照

| 名称 | 声明 | 是什么 | 读法 |
|---|---|---|---|
| **指针数组** | `int *a[5]` | 数组（5 个 int*） | "它是一个数组，装指针" |
| **数组指针** | `int (*a)[5]` | 指针（指向 int[5]） | "它是一个指针，指向数组" |
| **指针函数** | `int *f(void)` | 函数（返回 int*） | "它是一个函数，返回指针" |
| **函数指针** | `int (*f)(void)` | 指针（指向函数） | "它是一个指针，指向函数" |

**一句话记忆链**：

```
带"数组"的是数组 → 指针数组、数组指针
带"函数"的是函数 → 指针函数、函数指针
        ↑              ↑
     中心词在最后两个字

"指针数组" 中心词是"数组" → int *a[5]
"数组指针" 中心词是"指针" → int (*a)[5]
"指针函数" 中心词是"函数" → int *f(void)
"函数指针" 中心词是"指针" → int (*f)(void)
```

> **中文名称的最后一个词，就是这个声明"本质上是什么"。**
> 这个规律比死记 `[]` 优先级更快，考试和实际写代码都用得上。

### 5.1 typedef 让它们可读

实际工程里别直接写 `int (*)(int,int)`，用 typedef：

```c
typedef int  (*binop_t)(int, int);        /* 二元运算函数指针类型 */
typedef void (*isr_t)(void);              /* 中断服务函数类型 */
typedef char *string_t;                   /* 字符串指针 */
typedef int  *int_arr5_t[5];              /* 5 个 int 指针的数组 */

binop_t op = add;                         /* 现在声明清爽了 */
isr_t   vector[16];                       /* 函数指针数组 */
```

**STM32 标准库和 HAL 里随处可见**：

```c
typedef struct {
    uint32_t                GPIO_Pin;
    GPIOMode_TypeDef        GPIO_Mode;
    GPIOSpeed_TypeDef       GPIO_Speed;
} GPIO_InitTypeDef;
```

（这个不是函数指针，但同样的思路——**给复杂类型起名字，是 C 里最重要的工程习惯之一**）

---

## 6. 四个概念的实战小练习

**练习 1**：用指针数组 + 函数指针，写一个"菜单命令解析器"
> 输入 `"led on"`，找到对应函数并执行。

**练习 2**：写 `void apply(int *arr, int n, int (*f)(int))`，把数组每个元素替换为 `f(元素)`，用 `printf` 验证。

**练习 3**：写 `int (*pick(int code))(int, int)`——一个**返回函数指针的指针函数**。调用 `pick(0)(3,4)` 返回 7（加法），`pick(1)(3,4)` 返回 -1（减法）。
> 这个练习把四个概念串成一句话，做完你对"右左法则"就有肌肉记忆了。

---

# 第二部分　文件

## 1. 文件在 C 里是什么

C 语言不直接操作"磁盘上的文件"，而是操作一个**缓冲区对象** `FILE`：

```
你的程序  ←→  FILE（内存缓冲区，通常 4KB）  ←→  操作系统  ←→  磁盘
```

```c
#include <stdio.h>

FILE *fp = fopen("data.txt", "r");
```

`FILE` 是一个**不透明结构体**（opaque type）——你拿不到它的内部字段，也不需要。所有操作通过 `FILE *` 这个"句柄"完成。

**为什么要缓冲？** 磁盘 I/O 按块（4KB）读写效率高，逐字节读写极慢。`FILE` 帮你攒够一块再写，或一次读一块到内存慢慢用。

---

## 2. 打开文件：六种模式

| 模式 | 读 | 写 | 文件不存在 | 文件已存在 |
|---|---|---|---|---|
| `"r"` | ✅ | ❌ | **返回 NULL（失败）** | 从头读 |
| `"w"` | ❌ | ✅ | 创建 | **清空（截断为 0）** |
| `"a"` | ❌ | ✅ | 创建 | **追加到末尾** |
| `"r+"` | ✅ | ✅ | 返回 NULL | 从头读写，不清空 |
| `"w+"` | ✅ | ✅ | 创建 | **清空** |
| `"a+"` | ✅ | ✅ | 创建 | 读从头，写追加 |

**加 `b` 表示二进制模式**：`"rb"`、`"wb"`、`"ab"`。

> **Linux/mac 上 `b` 无区别**（换行就是 `\n`）。
> **Windows 上有区别**：文本模式下 `\n` 写入时自动变成 `\r\n`，读时反之。二进制模式不做转换。
> **写跨平台代码时，读写二进制数据（结构体、图片）必须加 `b`**，否则 Windows 上数据会损坏。

### 2.1 必须检查返回值

```c
FILE *fp = fopen("config.txt", "r");
if (fp == NULL) {
    perror("fopen");        /* 打印 "fopen: No such file or directory" */
    return -1;
}
/* ... 使用 ... */
fclose(fp);
```

`perror` 会根据 `errno` 打印人类可读的错误原因，比 `printf("open failed")` 有用一百倍。

### 2.2 可以打开的常见错误

| 错误 | 原因 |
|---|---|
| `fopen` 返回 NULL，`perror` 说 Permission denied | 文件只读，但用了 `"w"` |
| `"w"` 模式打开了重要文件 | **内容被清空了**！`"w"` 是破坏性的 |
| 路径含中文/空格 | shell 和程序解析不同，尽量用英文路径 |
| 没用 `fclose` 就退出 | 缓冲区数据丢失（尤其是 `"w"` 模式） |

---

## 3. 读写函数全表

### 3.1 字符级

```c
int fgetc(FILE *fp);              /* 读一个字符，返回 int（为了能返回 EOF=-1） */
int fputc(int c, FILE *fp);       /* 写一个字符 */

int getc(FILE *fp);               /* 同 fgetc，可能是宏 */
int putc(int c, FILE *fp);
```

**⚠️ 为什么返回 `int` 而不是 `char`？**

因为要区分"读到字节 0xFF"和"读到文件末尾 EOF（-1）"。如果返回 `char`（有符号，范围 -128~127），`0xFF` 会被解释成 `-1`，和 EOF 混淆——**文件读到一半就"提前结束"**。

```c
int ch;
while ((ch = fgetc(fp)) != EOF) {   /* 必须用 int 接收！ */
    putchar(ch);
}
```

### 3.2 行级

```c
char *fgets(char *s, int size, FILE *fp);   /* 读一行（最多 size-1 字符），含 '\n' */
int   fputs(const char *s, FILE *fp);       /* 写字符串，不含 '\0'，不自动加 '\n' */
```

`fgets` 的三个要点：

1. **会保留换行符 `\n`**（除非行太长被截断）
2. **最多读 `size - 1` 个字符**，最后补 `'\0'`——**防缓冲区溢出，这是它比 `gets` 安全的原因**（`gets` 已在 C11 被删除）
3. 成功返回 `s`，遇到 EOF 或错误返回 `NULL`

```c
char line[256];
while (fgets(line, sizeof(line), fp) != NULL) {
    size_t len = strlen(line);
    if (len > 0 && line[len - 1] == '\n') {
        line[len - 1] = '\0';       /* 去掉换行，方便后续处理 */
    }
    printf("[%s]\n", line);
}
```

### 3.3 格式化

```c
int fprintf(FILE *fp, const char *fmt, ...);   /* 同 printf，输出到文件 */
int fscanf(FILE *fp, const char *fmt, ...);    /* 同 scanf，从文件读 */
```

```c
/* 写配置 */
fprintf(fp, "baud=%d\nname=%s\n", 115200, "usart1");

/* 读配置 */
int baud;
char name[32];
fscanf(fp, "baud=%d\nname=%31s\n", &baud, name);
```

⚠️ `fscanf` 的坑：

- 遇到格式不匹配**直接失败且难恢复**
- `%s` 不检查长度，必须写 `%31s` 限制
- 无法处理"这一行格式不对就跳过"

**实用建议**：结构化数据用 `fgets` + `sscanf`，比直接 `fscanf` 可控得多：

```c
char line[128];
while (fgets(line, sizeof(line), fp)) {
    int baud;
    char name[32];
    if (sscanf(line, "baud=%d", &baud) == 1)  { /* 处理 baud */ }
    else if (sscanf(line, "name=%31s", name) == 1) { /* 处理 name */ }
    else { /* 忽略无效行 */ }
}
```

### 3.4 块级（二进制）

```c
size_t fread (void *ptr, size_t size, size_t nmemb, FILE *fp);
size_t fwrite(const void *ptr, size_t size, size_t nmemb, FILE *fp);
```

**返回值是"成功读写的元素个数"，不是字节数**：

```c
int buf[10];
size_t n = fread(buf, sizeof(int), 10, fp);
/* n 是"读到了几个 int"，不是"读了多少字节" */
```

**判断是否读完**：

```c
if (feof(fp)) { /* 读到末尾 */ }
if (ferror(fp)) { /* 出错 */ }
```

⚠️ **`feof` 的经典误用**：

```c
/* 错误写法 */
while (!feof(fp)) {
    fread(&x, sizeof(x), 1, fp);
    /* 最后一次会多处理一个！因为 feof 只有在"读失败后"才变真 */
}

/* 正确写法：看 fread 的返回值 */
while (fread(&x, sizeof(x), 1, fp) == 1) {
    /* 处理 x */
}
```

### 3.5 定位

```c
int   fseek(FILE *fp, long offset, int whence);   /* 0 成功，非 0 失败 */
long  ftell(FILE *fp);                            /* 当前位置 */
void  rewind(FILE *fp);                           /* 回到开头，等价 fseek(fp,0,SEEK_SET) */
```

`whence` 三个值：

| 值 | 含义 |
|---|---|
| `SEEK_SET` | 从文件开头算 |
| `SEEK_CUR` | 从当前位置算 |
| `SEEK_END` | 从文件末尾算（`offset` 通常为负） |

**求文件大小**：

```c
fseek(fp, 0, SEEK_END);
long size = ftell(fp);
fseek(fp, 0, SEEK_SET);      /* 别忘了回到开头！ */
```

> 注意：`ftell` 返回 `long`，32 位系统上最大 2GB。大文件要用 `fseeko`/`ftello`（POSIX）。

---

## 4. 完整实例：简易配置文件的读写

```c
#include <stdio.h>
#include <string.h>

typedef struct {
    int   baudrate;
    char  port[32];
    int   databits;
} SerialCfg;

/* 写配置 */
int cfg_save(const char *path, const SerialCfg *c)
{
    FILE *fp = fopen(path, "w");
    if (!fp) { perror("fopen write"); return -1; }

    fprintf(fp, "# serial config\n");
    fprintf(fp, "baudrate=%d\n", c->baudrate);
    fprintf(fp, "port=%s\n",     c->port);
    fprintf(fp, "databits=%d\n", c->databits);

    fclose(fp);                  /* 必须关，否则缓冲区没刷盘 */
    return 0;
}

/* 读配置 */
int cfg_load(const char *path, SerialCfg *c)
{
    FILE *fp = fopen(path, "r");
    if (!fp) { perror("fopen read"); return -1; }

    char line[128];
    while (fgets(line, sizeof(line), fp)) {
        if (line[0] == '#') continue;          /* 跳过注释 */

        if (sscanf(line, "baudrate=%d", &c->baudrate) == 1) continue;
        if (sscanf(line, "databits=%d", &c->databits) == 1) continue;
        if (sscanf(line, "port=%31s", c->port) == 1)        continue;
        /* 不认识的行静默忽略 */
    }

    fclose(fp);
    return 0;
}

int main(void)
{
    SerialCfg cfg = { 115200, "usart1", 8 };

    if (cfg_save("serial.ini", &cfg) != 0) return 1;

    SerialCfg loaded = {0};
    if (cfg_load("serial.ini", &loaded) != 0) return 1;

    printf("baud=%d port=%s bits=%d\n",
           loaded.baudrate, loaded.port, loaded.databits);
    return 0;
}
```

**这个模式的价值**：配置和代码分离。改波特率不用重新编译，改一个文本文件即可。**嵌入式里的参数存储就是这么做的**（只不过最终存在 Flash/EEPROM 而不是磁盘）。

---

## 5. 嵌入式视角：文件用在哪儿

单片机没有文件系统时，文件多半用在这两个场合：

| 场合 | 做法 |
|---|---|
| **PC 端工具** | 上位机软件读日志、生成固件 bin、解析串口数据 |
| **带文件系统的 MCU** | FatFS（SD 卡）、LittleFS（Flash）、SPIFFS |

**Flash 里存配置的典型写法**（没有文件系统，直接按地址读）：

```c
/* 用结构体直接映射一段 Flash */
typedef struct {
    uint32_t magic;          /* 0x5A5AA5A5，用于判断是否已初始化 */
    uint32_t baudrate;
    uint32_t crc;
} Config_t;

#define CONFIG_ADDR  0x0800FC00UL      /* F103 最后一页 */

const Config_t *cfg = (const Config_t *)CONFIG_ADDR;
if (cfg->magic == 0x5A5AA5A5) {
    /* 配置有效 */
}
```

**`magic` 字段的作用**：全新芯片的 Flash 是 `0xFF`，如果不清零就当作有效数据，程序会读到垃圾。加一个魔数判断"这块区域被正确写过"，是最便宜的保护。

---

# 第三部分　排序算法

## 1. 先建立一张"地图"

学排序最怕的是"背了一堆算法，不知道该用哪个"。先看全景：

| 算法 | 平均时间 | 最坏时间 | 空间 | 稳定性 | 特点 |
|---|---|---|---|---|---|
| 冒泡排序 | O(n²) | O(n²) | O(1) | ✅ 稳定 | 最简单，实际不用 |
| 选择排序 | O(n²) | O(n²) | O(1) | ❌ 不稳定 | 交换次数最少（n-1 次） |
| 插入排序 | O(n²) | O(n²) | O(1) | ✅ 稳定 | **近乎有序时接近 O(n)** |
| 希尔排序 | O(n^1.3) | O(n²) | O(1) | ❌ 不稳定 | 插入排序的改进版 |
| 归并排序 | O(n log n) | O(n log n) | **O(n)** | ✅ 稳定 | 唯一稳定的 O(n log n) |
| 快速排序 | O(n log n) | **O(n²)** | O(log n) | ❌ 不稳定 | 实际最快 |
| 堆排序 | O(n log n) | O(n log n) | O(1) | ❌ 不稳定 | 空间最优的 O(n log n) |
| 计数排序 | O(n + k) | O(n + k) | O(k) | ✅ 稳定 | 非比较，要求值域小 |
| 基数排序 | O(d(n + k)) | 同左 | O(n + k) | ✅ 稳定 | 非比较，按位排 |

**三句话总结：**

> - **数据量小（n < 50）** → 插入排序。常数因子小，实际比快排还快
> - **一般情况** → 快速排序。平均最快
> - **要求稳定** → 归并排序。唯一稳定且 O(n log n)
> - **内存极度紧张** → 堆排序。O(1) 额外空间
> - **考试** → 全都要会手写；**工程** → 直接用 `qsort`

---

## 2. 冒泡排序（Bubble Sort）

**思想**：相邻两个比较，大的往后挪。每一轮把最大的"冒"到最后。

```c
#include <stdio.h>

void bubble_sort(int *a, int n)
{
    for (int i = 0; i < n - 1; i++) {
        int swapped = 0;                    /* 优化：本轮有没有交换 */
        for (int j = 0; j < n - 1 - i; j++) {   /* 后面 i 个已排好 */
            if (a[j] > a[j + 1]) {
                int t = a[j];
                a[j] = a[j + 1];
                a[j + 1] = t;
                swapped = 1;
            }
        }
        if (!swapped) break;                /* 已经有序，提前结束 */
    }
}

int main(void)
{
    int a[] = {5, 2, 9, 1, 5, 6};
    int n = sizeof(a) / sizeof(a[0]);
    bubble_sort(a, n);
    for (int i = 0; i < n; i++) printf("%d ", a[i]);
    printf("\n");
    return 0;
}
```

**一次完整的冒泡过程**（`{5,2,9,1}`）：

```
初始:     5  2  9  1
第1轮:    2  5  1 [9]     比较3次，9冒到末尾
第2轮:    2  1 [5  9]     比较2次
第3轮:   [1  2  5  9]     比较1次
```

**稳定性分析**：`a[j] > a[j+1]` 用**严格大于**，相等时不交换 → **稳定**。
如果写成 `>=`，相等也交换 → **变不稳定**。**稳定性的开关常常就是这一个符号。**

**为什么实际不用**：交换操作太多。n=1000 时最坏要交换约 50 万次，而选择排序只需要 999 次。

---

## 3. 选择排序（Selection Sort）

**思想**：每轮找出剩余部分的最小值，和当前位置交换。

```c
void selection_sort(int *a, int n)
{
    for (int i = 0; i < n - 1; i++) {
        int min = i;
        for (int j = i + 1; j < n; j++) {
            if (a[j] < a[min]) min = j;
        }
        if (min != i) {
            int t = a[i]; a[i] = a[min]; a[min] = t;
        }
    }
}
```

**过程**（`{5,2,9,1}`）：

```
初始:     5  2  9  1
第1轮:   [1] 2  9  5     找最小1，和位置0的5交换
第2轮:   [1  2] 9  5     找最小2，位置正确不交换
第3轮:   [1  2  5  9]
```

**优点**：交换次数最少（最多 n-1 次）。
**为什么不稳定**：

```
数组:  [5a, 5b, 2]
第1轮找最小 2，和位置0的 5a 交换
结果:  [2, 5b, 5a]        ← 两个 5 的相对顺序变了！
```

**这个例子要记住**——它说明"不稳定"不是理论缺陷，而是**交换跨越了远距离，破坏了原有顺序**。

---

## 4. 插入排序（Insertion Sort）

**思想**：像打扑克整理手牌。左手是已排好的，每次从右手拿一张，插到左手合适位置。

```c
void insertion_sort(int *a, int n)
{
    for (int i = 1; i < n; i++) {
        int key = a[i];              /* 要插入的牌 */
        int j = i - 1;

        while (j >= 0 && a[j] > key) {   /* 比 key 大的都往右挪 */
            a[j + 1] = a[j];
            j--;
        }
        a[j + 1] = key;                  /* 插进空位 */
    }
}
```

**过程**（`{5,2,9,1}`）：

```
初始:     5 | 2  9  1        | 左边是已排序区
i=1:      2  5 | 9  1        2 插到 5 前面
i=2:      2  5  9 | 1        9 不动
i=3:      1  2  5  9         1 插到最前
```

**为什么它比冒泡快（实际工程里）**：

| | 冒泡 | 插入 |
|---|---|---|
| 数据搬移 | 每次比较都可能交换（3 次赋值） | 只在最后插入时移动，且用**赋值**而非**交换** |
| 近乎有序的数据 | 还是要 O(n²) 比较 | **接近 O(n)**（内层 while 几乎不执行） |

**这解释了为什么 `qsort` 在小区间会退化成插入排序**——标准库实现里，长度 < 8 的区间直接用插入排序，因为它的常数因子最小。

**稳定性**：`a[j] > key` 用严格大于，相等时停止移动 → 相等的元素保持原顺序 → **稳定**。

---

## 5. 希尔排序（Shell Sort）

**思想**：插入排序对"近乎有序"的数据极快。那就先做几轮"大步长"的粗排，让数据变得"基本有序"，最后做一次步长为 1 的插入排序。

```c
void shell_sort(int *a, int n)
{
    for (int gap = n / 2; gap > 0; gap /= 2) {      /* 步长序列：n/2, n/4, ..., 1 */
        for (int i = gap; i < n; i++) {
            int key = a[i];
            int j = i - gap;

            while (j >= 0 && a[j] > key) {
                a[j + gap] = a[j];
                j -= gap;
            }
            a[j + gap] = key;
        }
    }
}
```

**和插入排序的唯一区别**：把 `1` 换成了 `gap`。

**过程**（`{9,1,5,8,3,7,4,6,2}`，n=9）：

```
gap=4:  比较 (0,4) (1,5) (2,6) (3,7) (4,8)
gap=2:  比较 (0,2) (1,3) ...
gap=1:  普通插入排序（此时已近乎有序，很快）
```

**为什么步长选 n/2 不是最优**：这个序列在最坏情况下仍是 O(n²)（Hibbard 序列 `2^k-1` 能到 O(n^1.5)，Sedgewick 序列更好）。但**实际表现足够好，且实现只有 5 行**——工程上够用。

**不稳定**：相同元素可能分在不同组，跨组移动会打乱顺序。

---

## 6. 归并排序（Merge Sort）

**思想**：分治。把数组对半切，各自排好，再"合并"两个有序数组。

```c
#include <stdlib.h>
#include <string.h>

/* 合并两个有序区间 [lo, mid) 和 [mid, hi) */
static void merge(int *a, int *tmp, int lo, int mid, int hi)
{
    int i = lo, j = mid, k = lo;

    while (i < mid && j < hi) {
        /* <= 保证稳定：相等时优先取左边 */
        if (a[i] <= a[j]) tmp[k++] = a[i++];
        else              tmp[k++] = a[j++];
    }
    while (i < mid) tmp[k++] = a[i++];
    while (j < hi)  tmp[k++] = a[j++];

    memcpy(a + lo, tmp + lo, (size_t)(hi - lo) * sizeof(int));
}

static void msort(int *a, int *tmp, int lo, int hi)
{
    if (hi - lo <= 1) return;              /* 0 或 1 个元素，天然有序 */

    int mid = lo + (hi - lo) / 2;          /* 防溢出写法，别写 (lo+hi)/2 */
    msort(a, tmp, lo, mid);
    msort(a, tmp, mid, hi);
    merge(a, tmp, lo, mid, hi);
}

void merge_sort(int *a, int n)
{
    if (n <= 1) return;
    int *tmp = malloc((size_t)n * sizeof(int));
    if (!tmp) return;                      /* 分配失败，放弃排序 */
    msort(a, tmp, 0, n);
    free(tmp);
}
```

**递归树**（n=8）：

```
                [8 3 5 1 9 2 7 4]
              /                   \
        [8 3 5 1]               [9 2 7 4]
        /       \               /       \
    [8 3]     [5 1]         [9 2]     [7 4]
    /  \      /  \          /  \      /  \
  [8] [3]   [5] [1]       [9] [2]   [7] [4]
    \  /      \  /          \  /      \  /
   [3 8]     [1 5]         [2 9]     [4 7]
        \   /                    \   /
      [1 3 5 8]                [2 4 7 9]
              \                /
            [1 2 3 4 5 7 8 9]
```

**复杂度**：树高 `log₂n`，每层合并 O(n) → **O(n log n)，且最坏也是**。

**为什么稳定**：合并时 `a[i] <= a[j]` 优先取左边，相等元素保持"左边先"的原始顺序 → **稳定**。

**代价**：需要 O(n) 的临时数组。**这是它唯一输给快排的地方**。

> **一个防溢出细节**：`mid = (lo + hi) / 2` 在 lo、hi 都接近 INT_MAX 时会溢出。正确写法 `lo + (hi - lo) / 2`。这个 bug 曾导致 Java 的二分查找出错 9 年才被发现。

---

## 7. 快速排序（Quick Sort）

**思想**：选一个基准（pivot），把比它小的放左边、大的放右边，然后左右两边各自递归。

```c
static void swap(int *a, int *b) { int t = *a; *a = *b; *b = t; }

/* Lomuto 分区：选最后一个元素为 pivot */
static int partition(int *a, int lo, int hi)
{
    int pivot = a[hi];
    int i = lo;                        /* i 指向"小于区的下一个位置" */

    for (int j = lo; j < hi; j++) {
        if (a[j] < pivot) {
            swap(&a[i], &a[j]);
            i++;
        }
    }
    swap(&a[i], &a[hi]);               /* pivot 归位 */
    return i;
}

static void qsort_rec(int *a, int lo, int hi)
{
    while (lo < hi) {
        int p = partition(a, lo, hi);

        /* 优化：先递归较小的一半，大的用循环处理（栈深度 O(log n)） */
        if (p - lo < hi - p) {
            qsort_rec(a, lo, p - 1);
            lo = p + 1;
        } else {
            qsort_rec(a, p + 1, hi);
            hi = p - 1;
        }
    }
}

void quick_sort(int *a, int n)
{
    if (n > 1) qsort_rec(a, 0, n - 1);
}
```

**分区过程**（`{3,7,8,5,2,1,9,4}`，pivot=4）：

```
j=0: 3<4  → i=0 换自己  [3,7,8,5,2,1,9,4]  i=1
j=1: 7<4? 否
j=2: 8<4? 否
j=3: 5<4? 否
j=4: 2<4  → 换 a[1],a[4]  [3,2,8,5,7,1,9,4]  i=2
j=5: 1<4  → 换 a[2],a[5]  [3,2,1,5,7,8,9,4]  i=3
j=6: 9<4? 否
最后: 换 a[3],a[7]  [3,2,1,4,7,8,9,5]  return 3
                       ↑ pivot 归位
```

### 7.1 ⚠️ 快排的致命弱点：最坏 O(n²)

**当数据已经有序时，每次选末尾为 pivot，分区极度不均**：

```
[1 2 3 4 5 6 7 8]  pivot=8
→ [1 2 3 4 5 6 7] 8     每次只缩小 1 个
→ [1 2 3 4 5 6] 7 ...
总共 n 层递归，每层 O(n) → O(n²)
```

**而且递归深度 n**，n=10000 时栈溢出崩溃。

### 7.2 三种改进

**① 随机选 pivot**（最简单）

```c
int r = lo + rand() % (hi - lo + 1);
swap(&a[r], &a[hi]);
```

**② 三数取中**（工程常用）

```c
static int median_of_three(int *a, int lo, int hi)
{
    int mid = lo + (hi - lo) / 2;
    if (a[lo] > a[mid]) swap(&a[lo], &a[mid]);
    if (a[lo] > a[hi])  swap(&a[lo], &a[hi]);
    if (a[mid] > a[hi]) swap(&a[mid], &a[hi]);
    return mid;                       /* 此时 a[lo] <= a[mid] <= a[hi] */
}
```

**③ 小区间用插入排序**（标准库做法）

```c
if (hi - lo < 16) {           /* 小区间不再递归 */
    insertion_sort(a + lo, hi - lo + 1);
    return;
}
```

> **glibc 的 qsort 实际实现**：三数取中 + 小区间插入排序 + 内省排序（递归过深时切换堆排序）。**它的复杂度已经是工程意义上的 O(n log n)**。

### 7.3 为什么快排不稳定

```
[3a, 3b, 1]  pivot=1
分区后: [1, 3b, 3a]    ← 顺序反了
```

pivot 归位时的长距离交换，会打乱相等元素的相对顺序。

---

## 8. 堆排序（Heap Sort）

**思想**：把数组看成一棵完全二叉树（用下标关系隐式表示），先建成**大顶堆**（父 ≥ 子），然后反复"取堆顶（最大值）放到末尾，重新调整堆"。

**下标关系**（0 起始）：

```
父节点 i 的左孩子 = 2i + 1
父节点 i 的右孩子 = 2i + 2
孩子 j 的父节点  = (j - 1) / 2
```

```c
/* 调整以 i 为根的子树，使其成为大顶堆。n 是堆的大小 */
static void sift_down(int *a, int i, int n)
{
    while (1) {
        int largest = i;
        int l = 2 * i + 1;
        int r = 2 * i + 2;

        if (l < n && a[l] > a[largest]) largest = l;
        if (r < n && a[r] > a[largest]) largest = r;

        if (largest == i) break;           /* 已经是堆，停 */

        swap(&a[i], &a[largest]);
        i = largest;                        /* 继续往下调整 */
    }
}

void heap_sort(int *a, int n)
{
    /* 1 建堆：从最后一个非叶节点往前调整 */
    for (int i = n / 2 - 1; i >= 0; i--) {
        sift_down(a, i, n);
    }

    /* 2 反复取堆顶 */
    for (int i = n - 1; i > 0; i--) {
        swap(&a[0], &a[i]);                 /* 最大值换到末尾 */
        sift_down(a, 0, i);                 /* 剩余部分重新成堆 */
    }
}
```

**过程**（`{4,10,3,5,1}`）：

```
建堆:
        4               10
       / \             /  \
     10   3    →      5    3
     / \             / \
    5   1           4   1

排序:
   [10,5,3,4,1]  取10换到末尾 → [1,5,3,4 | 10] 调整 → [5,4,3,1 | 10]
   [5,4,3,1 | 10] 取5换到末尾 → [1,4,3 | 5,10]  调整 → [4,1,3 | 5,10]
   ...
```

**为什么用堆排**：**O(n log n) 且 O(1) 额外空间**——归并要 O(n)，快排要 O(log n) 栈。内存极紧张时（某些 MCU）它是唯一选择。

**为什么实际少用**：**缓存不友好**。堆的跳转（`2i+1`、`2i+2`）在数组上大幅跳跃，CPU 缓存命中率低。实测比快排慢 2-3 倍。

**不稳定**：堆顶和末尾交换是长距离的。

---

## 9. 稳定性：为什么这件事值得单独讲

### 9.1 定义

> 排序前后，**值相等的元素保持原有的相对顺序**，就是稳定的。

```
排序前:  [5a, 3, 5b, 1]      （a、b 只是标记，值都是 5）
稳定排序: [1, 3, 5a, 5b]     ← 5a 还在 5b 前面 ✅
不稳定:   [1, 3, 5b, 5a]     ← 顺序被打乱 ❌
```

### 9.2 为什么重要：多关键字排序

**场景**：学生表要先按班级排，同班内按成绩排。

**用稳定排序可以分两步做**：

```c
/* 第一步：先按成绩排（次要关键字） */
stable_sort_by_score(students, n);

/* 第二步：再按班级排（主要关键字） */
stable_sort_by_class(students, n);

/* 结果自动满足：班级有序，同班内成绩也有序 */
```

**原理**：第二步排序时，"同班级"的元素在**第一步已经按成绩排好**，稳定排序不会破坏这个顺序。

**如果用不稳定排序**：第二步会把同班内的成绩顺序打乱，必须写一个"先比班级、班级相同再比成绩"的复合比较函数。**能做，但代码复杂度上升**。

**这就是 `std::stable_sort` 存在的原因**，也是 Java 的 `Collections.sort` 选择归并排序（TimSort）的原因。

### 9.3 各算法不稳定的具体原因

| 算法 | 不稳定的机制 |
|---|---|
| 选择排序 | 最小值与当前位置**长距离交换**，跨过了相等元素 |
| 希尔排序 | 相同元素可能分在**不同步长的组**里，跨组移动 |
| 快速排序 | pivot 归位时**长距离交换** |
| 堆排序 | 堆顶与末尾**长距离交换** |
| 归并排序 | **稳定**（合并时左边优先） |
| 插入排序 | **稳定**（相等时停止移动） |
| 冒泡排序 | **稳定**（相等时不交换） |

**一句话规律**：

> **长距离交换 → 不稳定。相邻移动 → 稳定。**
> **分治 + 跨区间交换 → 不稳定。分治 + 顺序合并 → 稳定。**

### 9.4 工程上的实用结论

| 需求 | 选择 |
|---|---|
| 只要排好，不关心相等元素 | 快排（`qsort`） |
| 多关键字排序，想分步做 | 归并（`std::stable_sort`） |
| 嵌入式，内存不能多花 | 堆排 或 插入排序 |
| n 很小（< 50） | 插入排序 |
| 值域很小（如 0-255 的字节） | 计数排序 |

---

## 10. 计数排序（了解，非比较排序）

**思想**：不比较大小，直接统计每个值出现几次，然后按值顺序还原。

```c
void counting_sort(int *a, int n, int maxval)
{
    int *cnt = calloc((size_t)(maxval + 1), sizeof(int));
    if (!cnt) return;

    for (int i = 0; i < n; i++) cnt[a[i]]++;      /* 计数 */

    int k = 0;
    for (int v = 0; v <= maxval; v++) {
        while (cnt[v]-- > 0) a[k++] = v;          /* 按值还原 */
    }
    free(cnt);
}
```

- **复杂度 O(n + k)**，k 是值域大小。**比 O(n log n) 还快**
- **限制**：值必须是非负整数且范围不大。排序 100 万个数但值域是 0~10 亿 → 要开 4GB 内存，不可行
- **稳定**：上面这个写法其实不稳定（相同值被合并统计了）。要稳定需要"前缀和 + 从后往前填"

**嵌入式里的真实用途**：对 ADC 采样值做直方图、统计 GPIO 电平分布——**计数本身就是目的**。

---

# 第四部分　随机数

## 1. `rand()` 是伪随机

```c
#include <stdlib.h>

int r = rand();        /* 返回 0 ~ RAND_MAX（通常是 32767 或 2147483647） */
```

**"伪"的意思**：它内部是一个确定的数学序列：

```
下一个数 = (前一个数 × a + c) % m
```

给定初始值（种子），**整个序列就固定了**。同一颗种子 → 同样的序列。

```c
int main(void)
{
    for (int i = 0; i < 3; i++) printf("%d ", rand());
    printf("\n");
    /* 每次运行输出完全相同！因为默认种子是 1 */
    return 0;
}
```

## 2. 用 `srand()` 播种

```c
#include <stdlib.h>
#include <time.h>

int main(void)
{
    srand((unsigned)time(NULL));      /* 用当前时间做种子 */
    for (int i = 0; i < 5; i++) printf("%d ", rand());
    printf("\n");
    return 0;
}
```

**三个要点**：

| 要点 | 说明 |
|---|---|
| **只在程序开始时播种一次** | 循环里调 `srand` 会导致每次种子相同（`time` 精度是秒），序列重复 |
| **`time(NULL)` 返回秒数** | 同一秒内启动两次程序，序列相同。要求更高可用 `clock_gettime` 的纳秒 |
| **不播种就用默认种子 1** | 所以为调试可复现，**故意不播种**是合法做法 |

---

## 3. 生成指定范围的随机数

### 3.1 基础公式（有偏差，但常用）

```c
/* 生成 [0, n-1] */
int r = rand() % n;

/* 生成 [a, b] */
int r = a + rand() % (b - a + 1);

/* 生成 [0, 1] 的浮点 */
double f = (double)rand() / RAND_MAX;
```

### 3.2 ⚠️ `%` 方法的问题：取模偏差

假设 `RAND_MAX = 32767`，要生成 `[0, 9]`：

```
32767 + 1 = 32768
32768 / 10 = 3276 余 8
```

意味着 0~7 这 8 个数会出现 3277 次，8~9 只出现 3276 次。**偏差很小，但存在**。

**够用吗？** 做作业、小游戏、随机测试数据——**完全够用**。
做密码学、蒙特卡洛仿真——**不能用**。

### 3.3 消除偏差的写法（了解）

```c
/* 拒绝采样：超出范围的直接丢掉重来 */
int rand_range_exact(int lo, int hi)
{
    int range = hi - lo + 1;
    int limit = RAND_MAX - (RAND_MAX % range);   /* 最大的整倍数 */

    int r;
    do { r = rand(); } while (r >= limit);        /* 丢弃尾部余数区 */

    return lo + r % range;
}
```

> 工程上如果需要高质量随机，别自己写——用 `arc4random()`（mac/BSD）或 `getrandom()`（Linux）。

---

## 4. 洗牌算法（Fisher-Yates）

**需求**：把数组随机打乱，且每种排列概率相等。

**错误写法**（很多人第一反应）：

```c
/* ❌ 错误：效率低且概率不均 */
for (int i = 0; i < n; i++) {
    int j = rand() % n;
    swap(&a[i], &a[j]);
}
```

问题：每个位置被"选中"的次数是 `n` 次，但某些排列会以不同概率出现。

**正确写法**（Fisher-Yates，O(n)）：

```c
void shuffle(int *a, int n)
{
    for (int i = n - 1; i > 0; i--) {
        int j = rand() % (i + 1);        /* 从 [0, i] 中随机选一个 */
        int t = a[i]; a[i] = a[j]; a[j] = t;
    }
}
```

**原理**：第 i 步从"还没确定的前 i+1 个元素"里随机选一个放到位置 i。每一步都是**等概率**的，最终 n! 种排列概率全相同。

**用途**：
- 随机测试数据（排序算法的输入）
- 抽奖、发牌
- **嵌入式**：随机跳频（无线抗干扰）、随机延时（避免多设备同时发送冲突）

---

## 5. 用随机数生成排序测试数据

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

/* 生成 n 个 [lo, hi] 的随机整数 */
int *gen_random_array(int n, int lo, int hi)
{
    int *a = malloc((size_t)n * sizeof(int));
    if (!a) return NULL;

    for (int i = 0; i < n; i++) {
        a[i] = lo + rand() % (hi - lo + 1);
    }
    return a;
}

void print_array(const char *tag, const int *a, int n)
{
    printf("%s[%d]: ", tag, n);
    for (int i = 0; i < n && i < 20; i++) printf("%d ", a[i]);
    if (n > 20) printf("...");
    printf("\n");
}

int main(void)
{
    srand((unsigned)time(NULL));

    int n = 10;
    int *a = gen_random_array(n, 1, 100);
    if (!a) return 1;

    print_array("原始 ", a, n);
    /* 调用排序函数 */
    print_array("排序后", a, n);

    free(a);
    return 0;
}
```

**测试排序算法的正确姿势**：

1. **小数据手工验证**：n=5，肉眼确认结果
2. **随机大数据**：n=10000，跑完检查"是否非降序"
3. **边界情况**：n=0、n=1、全相同、已有序、完全逆序
4. **对比验证**：拿排序结果和 `qsort` 的结果逐项比对

```c
/* 验证是否已排序 */
int is_sorted(const int *a, int n)
{
    for (int i = 1; i < n; i++) {
        if (a[i - 1] > a[i]) return 0;
    }
    return 1;
}

/* 对比两个数组是否相同 */
int same_array(const int *a, const int *b, int n)
{
    for (int i = 0; i < n; i++) {
        if (a[i] != b[i]) return 0;
    }
    return 1;
}
```

---

# 第五部分　排序函数封装

## 1. 标准库的 `qsort`：函数指针的经典应用

```c
#include <stdlib.h>

void qsort(void *base,        /* 数组首地址（void* 表示"任意类型"） */
           size_t nmemb,      /* 元素个数 */
           size_t size,       /* 每个元素的字节数 */
           int (*compar)(const void *, const void *));   /* 比较函数 */
```

**`qsort` 怎么做到"排任意类型"？** 两个手段：

1. **`void *` + `size`**：不知道类型，但知道每个元素多大，就能按字节寻址
2. **比较函数指针**：不知道"怎么比"，让调用者告诉它

**`qsort` 内部的交换用 `memcpy` 按字节搬**：

```c
/* 简化示意 */
static void byte_swap(void *a, void *b, size_t size)
{
    unsigned char tmp[64];          /* 假设元素不超过 64 字节 */
    memcpy(tmp, a, size);
    memcpy(a, b, size);
    memcpy(b, tmp, size);
}
```

### 1.1 用 qsort 排各种类型

**整数（升序）**：

```c
int cmp_int_asc(const void *a, const void *b)
{
    int x = *(const int *)a;        /* 必须转回真实类型再解引用 */
    int y = *(const int *)b;

    /* ❌ 千万别写 return x - y; 会溢出！ */
    return (x > y) - (x < y);       /* ✅ 安全的写法，返回 -1/0/1 */
}
```

> **`return x - y` 的坑**：如果 x = 2000000000，y = -2000000000，`x - y` 溢出成负数，排序结果错误。**这是真实发生过的 bug**。

**整数（降序）**：把 `-1/1` 反过来，或交换 a、b：

```c
int cmp_int_desc(const void *a, const void *b) { return cmp_int_asc(b, a); }
```

**字符串**：

```c
int cmp_str(const void *a, const void *b)
{
    /* a、b 是"指向 char* 的指针"，要转成 const char* const* 再解引用 */
    const char *sa = *(const char *const *)a;
    const char *sb = *(const char *const *)b;
    return strcmp(sa, sb);
}

/* 用法 */
const char *names[] = { "pear", "apple", "fig" };
qsort(names, 3, sizeof(names[0]), cmp_str);
```

> **为什么是 `const char *const *`？**
> `names` 的元素类型是 `const char *`。`qsort` 传给你的是"指向元素"的指针，所以是 `const char **`。加 `const` 保证不改内容。
> **这是 `qsort` 最容易写错的地方**——记住：**参数是指向元素的指针，要解引用一层**。

**结构体（多关键字）**：

```c
typedef struct {
    char name[16];
    int  score;
    int  age;
} Student;

/* 先按分数降序，分数相同按年龄升序，再相同按名字 */
int cmp_student(const void *a, const void *b)
{
    const Student *x = (const Student *)a;
    const Student *y = (const Student *)b;

    if (x->score != y->score) return (y->score > x->score) ? 1 : -1;
    if (x->age   != y->age)   return (x->age   > y->age)   ? 1 : -1;
    return strcmp(x->name, y->name);
}
```

**浮点数**（注意不能直接减）：

```c
int cmp_double(const void *a, const void *b)
{
    double x = *(const double *)a;
    double y = *(const double *)b;
    return (x > y) - (x < y);
}
```

### 1.2 qsort 的三个坑

| 坑 | 说明 |
|---|---|
| `return x - y` 溢出 | 用 `(x>y)-(x<y)` |
| 结构体比较忘了转类型 | 参数是 `void*`，不解引用就是垃圾 |
| 字符串数组用了 `const char*` | 必须 `const char* const*`，解引用一层 |

---

## 2. 自己封装：带"通用比较器"的排序

理解了 `qsort` 的原理，可以自己写一个"能排任意类型"的排序（用插入排序做例子，逻辑最清晰）：

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

typedef int (*cmp_t)(const void *, const void *);

/* 通用插入排序：任意类型，任意比较规则 */
void generic_sort(void *base, size_t n, size_t size, cmp_t cmp)
{
    unsigned char *p = (unsigned char *)base;
    unsigned char *key = malloc(size);
    if (!key) return;

    for (size_t i = 1; i < n; i++) {
        memcpy(key, p + i * size, size);      /* 取出第 i 个元素 */

        size_t j = i;
        while (j > 0 && cmp(p + (j - 1) * size, key) > 0) {
            memcpy(p + j * size, p + (j - 1) * size, size);   /* 后移一位 */
            j--;
        }
        memcpy(p + j * size, key, size);      /* 插入 */
    }
    free(key);
}
```

**关键点**：所有"元素"操作都用 `p + i * size` + `memcpy`，**完全不关心元素是什么类型**。

用法：

```c
int cmp_int(const void *a, const void *b)
{
    int x = *(const int *)a, y = *(const int *)b;
    return (x > y) - (x < y);
}

int main(void)
{
    int a[] = {5, 2, 9, 1, 5, 6};
    generic_sort(a, 6, sizeof(int), cmp_int);
    for (int i = 0; i < 6; i++) printf("%d ", a[i]);
    printf("\n");
    return 0;
}
```

---

## 3. 函数指针数组：一个"排序算法选择器"

这是把前面所有知识串起来的最好练习：

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

typedef void (*sort_t)(int *, int);

/* 前面实现的各排序函数声明 */
void bubble_sort(int *a, int n);
void selection_sort(int *a, int n);
void insertion_sort(int *a, int n);
void shell_sort(int *a, int n);
void merge_sort(int *a, int n);
void quick_sort(int *a, int n);
void heap_sort(int *a, int n);

/* 函数指针数组 —— 表驱动 */
static const struct {
    const char *name;
    sort_t      fn;
} algorithms[] = {
    { "bubble",    bubble_sort    },
    { "selection", selection_sort },
    { "insertion", insertion_sort },
    { "shell",     shell_sort     },
    { "merge",     merge_sort     },
    { "quick",     quick_sort     },
    { "heap",      heap_sort      },
};
#define NALG  (sizeof(algorithms) / sizeof(algorithms[0]))

int main(void)
{
    srand((unsigned)time(NULL));

    const int n = 20000;
    int *orig = malloc((size_t)n * sizeof(int));
    int *work = malloc((size_t)n * sizeof(int));
    if (!orig || !work) return 1;

    for (int i = 0; i < n; i++) orig[i] = rand() % 100000;

    printf("%-12s %-10s %s\n", "algorithm", "time(ms)", "sorted?");
    printf("--------------------------------------\n");

    for (size_t k = 0; k < NALG; k++) {
        memcpy(work, orig, (size_t)n * sizeof(int));

        clock_t t0 = clock();
        algorithms[k].fn(work, n);
        clock_t t1 = clock();

        int ok = 1;
        for (int i = 1; i < n; i++) if (work[i - 1] > work[i]) { ok = 0; break; }

        printf("%-12s %-10.2f %s\n",
               algorithms[k].name,
               (double)(t1 - t0) * 1000.0 / CLOCKS_PER_SEC,
               ok ? "OK" : "FAIL");
    }

    free(orig);
    free(work);
    return 0;
}
```

**这个程序的三个价值**：

1. **验证正确性**：每个算法都要输出 `OK`
2. **亲眼看到性能差异**：n=20000 时，冒泡要几秒，快排只要几毫秒
3. **体会表驱动的威力**：加新算法只需在数组里加一行，主逻辑不动

**典型输出**（M1 MacBook，n=20000）：

```
algorithm    time(ms)   sorted?
--------------------------------------
bubble       1620.35    OK
selection    480.12     OK
insertion    210.87     OK
shell        6.42       OK
merge        4.11       OK
quick        1.85       OK
heap         5.93       OK
```

> **注意**：这里的绝对时间是"毫秒"，但对比关系是稳定的：**O(n²) 和 O(n log n) 差了两个数量级**。这就是算法课的意义。

**嵌入式里的类似做法**：菜单命令表、状态机表、中断向量表——**表和函数指针，是 C 语言里替代 `switch` 的标准手段**。

# 第六部分　数组的增删改查

## 1. 先认清"数组"的两个身份

| 说法 | 含义 | 特点 |
|---|---|---|
| **静态数组** | `int a[100];` | 大小编译时定死，**不能增删**，只能改查 |
| **动态数组** | `malloc` + `capacity` 管理 | 能扩容，这就是"顺序表" |

**关键认知**：C 语言的数组**一旦定义了大小，就永远是那个大小**。所谓"往数组里加元素"，本质是：

1. 数组里有个变量记录"用了几个"（`size`）
2. "加"就是 `a[size++] = x`
3. "删"就是把后面的元素往前挪，然后 `size--`

**数组本身的容量不变，变的是"我用了多少"这个计数。**

```c
int a[10];          /* 容量 10 */
int size = 0;       /* 已用 0 个 */

a[size++] = 42;     /* 加：现在用了 1 个 */
a[size++] = 17;
printf("%d\n", a[0]);   /* 查 */

/* 删掉 a[0]：把 a[1] 往前挪 */
for (int i = 1; i < size; i++) a[i - 1] = a[i];
size--;                  /* 现在用了 1 个，a[0] = 17 */
```

**这段代码就是"顺序表"的全部本质。** 后面所有封装都是在它外面套壳。

---

## 2. 增（Insert）

### 2.1 尾部追加 O(1)

```c
int append(int *a, int *size, int cap, int value)
{
    if (*size >= cap) return -1;      /* 满了，拒绝 */
    a[(*size)++] = value;
    return 0;
}
```

**为什么是 O(1)**：不移动任何已有元素。

### 2.2 指定位置插入 O(n)

```c
int insert_at(int *a, int *size, int cap, int pos, int value)
{
    if (*size >= cap)        return -1;      /* 满了 */
    if (pos < 0 || pos > *size) return -2;   /* 位置非法（pos == size 是合法的追加） */

    /* 从后往前挪，给 pos 腾位置 */
    for (int i = *size; i > pos; i--) {
        a[i] = a[i - 1];
    }
    a[pos] = value;
    (*size)++;
    return 0;
}
```

**挪动的方向很重要**：

```
插入前: [10, 20, 30, __, __]   size=3, pos=1, value=99

正确（从后往前）:
  a[3] = a[2]  →  [10, 20, 30, 30, __]
  a[2] = a[1]  →  [10, 20, 20, 30, __]
  a[1] = 99    →  [10, 99, 20, 30, __]   ✅

错误（从前往后）:
  a[2] = a[1]  →  [10, 20, 20, 30, __]
  a[3] = a[2]  →  [10, 20, 20, 20, __]   ❌ 30 被覆盖了
  a[4] = a[3]  →  ...
```

> **规律：插入往右挪，必须从后往前；删除往左挪，必须从前往后。** 写反了就数据丢失。

### 2.3 有序插入（插入排序的一步）

```c
/* 假设 a 已升序，插入 value 后仍升序 */
void insert_sorted(int *a, int *size, int cap, int value)
{
    if (*size >= cap) return;

    int i = *size - 1;
    while (i >= 0 && a[i] > value) {    /* 从后往前找位置 */
        a[i + 1] = a[i];
        i--;
    }
    a[i + 1] = value;
    (*size)++;
}
```

**这就是插入排序的内层循环**。理解了这个，插入排序就是"反复调用它"。

---

## 3. 删（Delete）

### 3.1 按位置删 O(n)

```c
int remove_at(int *a, int *size, int pos)
{
    if (pos < 0 || pos >= *size) return -1;

    for (int i = pos; i < *size - 1; i++) {
        a[i] = a[i + 1];        /* 从前往后挪，覆盖被删的位置 */
    }
    (*size)--;
    return 0;
}
```

**注意 `i < *size - 1`**：最后一个元素后面没有元素，不能读 `a[size]`。

### 3.2 按值删第一个 O(n)

```c
int remove_value(int *a, int *size, int value)
{
    for (int i = 0; i < *size; i++) {
        if (a[i] == value) {
            return remove_at(a, size, i);
        }
    }
    return -1;      /* 没找到 */
}
```

### 3.3 按值删所有（双指针技巧）O(n)

**错误做法**（边遍历边删，下标会乱）：

```c
/* ❌ 有问题 */
for (int i = 0; i < *size; i++) {
    if (a[i] == value) {
        remove_at(a, size, i);   /* size 变了，i 还要调整 */
    }
}
```

**正确做法**：快慢指针，一次遍历完成。

```c
int remove_all_value(int *a, int *size, int value)
{
    int k = 0;                       /* 慢指针：新数组的长度 */
    for (int i = 0; i < *size; i++) {
        if (a[i] != value) {
            a[k++] = a[i];           /* 保留的往前提 */
        }
    }
    int removed = *size - k;
    *size = k;
    return removed;
}
```

**过程**（`[1,3,3,2,3,4]`，删 3）：

```
i=0: a[0]=1 ≠3 → a[0]=1, k=1
i=1: a[1]=3 =3 → 跳过
i=2: a[2]=3 =3 → 跳过
i=3: a[3]=2 ≠3 → a[1]=2, k=2
i=4: a[4]=3 =3 → 跳过
i=5: a[5]=4 ≠3 → a[2]=4, k=3

结果: [1,2,4], size=3, 删了 3 个
```

> **双指针（快慢指针）是数组题的核心技巧**，LeetCode 上大量"原地删除/去重"的题都是这个套路。**一次遍历 O(n) 解决，比"找到就删"的 O(n²) 快得多。**

### 3.4 去重（有序数组）

```c
/* 有序数组去重，返回新长度 */
int dedup_sorted(int *a, int n)
{
    if (n <= 1) return n;

    int k = 1;
    for (int i = 1; i < n; i++) {
        if (a[i] != a[k - 1]) {
            a[k++] = a[i];
        }
    }
    return k;
}
```

---

## 4. 改（Update）与 查（Search）

### 4.1 按位置改查 O(1)

```c
int get(const int *a, int size, int pos)        { return (pos >= 0 && pos < size) ? a[pos] : -1; }
void set(int *a, int size, int pos, int value)  { if (pos >= 0 && pos < size) a[pos] = value; }
```

**`O(1)` 的随机访问是数组最大的优势**——这条特性来自"连续内存 + 下标乘元素大小"。

### 4.2 按值查找

**顺序查找 O(n)**：

```c
int find_linear(const int *a, int size, int value)
{
    for (int i = 0; i < size; i++) {
        if (a[i] == value) return i;
    }
    return -1;
}
```

**二分查找 O(log n)**（**前提：数组必须已排序**）：

```c
int find_binary(const int *a, int size, int value)
{
    int lo = 0, hi = size - 1;

    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;        /* 防溢出 */
        if (a[mid] == value) return mid;
        if (a[mid] < value)  lo = mid + 1;
        else                 hi = mid - 1;
    }
    return -1;
}
```

**为什么是 log n**：每次砍掉一半。n=1000000 时，最多 20 次比较。

**二分查找的三个易错点**：

| 错误 | 正确 |
|---|---|
| `mid = (lo + hi) / 2` | `lo + (hi - lo) / 2`（防溢出） |
| `while (lo < hi)` | `while (lo <= hi)`（否则漏掉最后一个） |
| `hi = mid` | `hi = mid - 1`（否则死循环） |

---

## 5. 增删改查的复杂度总结

| 操作 | 数组/顺序表 | 说明 |
|---|---|---|
| 按下标访问 | **O(1)** | 最大优势 |
| 尾部追加 | O(1)（摊还） | 扩容时偶尔 O(n) |
| 指定位置插入 | O(n) | 要挪后面的元素 |
| 指定位置删除 | O(n) | 同上 |
| 按值查找（无序） | O(n) | 只能从头找 |
| 按值查找（有序） | **O(log n)** | 二分 |
| 判断是否包含 | O(n) / O(log n) | 同上 |

**一句话**：**数组是"查快、改慢"**。适合"读多写少"的场景（查表、缓冲区）。

---

# 第七部分　顺序表（动态数组）

## 1. 为什么要封装

裸数组有三个问题：

1. **容量写死**：`int a[100]` 只能放 100 个，多了就崩
2. **size 和数组分离**：`a` 和 `size` 是两个变量，容易忘同步
3. **操作代码重复**：每个用到的地方都要重写插入逻辑

**封装 = 把"数据 + 长度 + 容量"打包，把操作变成函数**。

---

## 2. 完整实现

### 2.1 头文件 `seqlist.h`

```c
#ifndef SEQLIST_H
#define SEQLIST_H

#include <stddef.h>

typedef struct {
    int    *data;        /* 指向堆上的数组 */
    size_t  size;        /* 当前元素个数 */
    size_t  capacity;    /* 已分配的容量 */
} SeqList;

/* 生命周期 */
SeqList *sl_create(size_t init_cap);
void     sl_destroy(SeqList *l);

/* 增 */
int sl_push_back(SeqList *l, int v);              /* 尾部追加 O(1) */
int sl_insert(SeqList *l, size_t pos, int v);     /* 指定位置插入 O(n) */

/* 删 */
int sl_remove_at(SeqList *l, size_t pos);         /* 删指定位置 O(n) */
int sl_remove_value(SeqList *l, int v);           /* 删第一个匹配值 O(n) */
int sl_pop_back(SeqList *l, int *out);            /* 弹出尾部 O(1) */

/* 改 / 查 */
int sl_get(const SeqList *l, size_t pos, int *out);
int sl_set(SeqList *l, size_t pos, int v);
int sl_find(const SeqList *l, int v);             /* 返回下标，-1 表示没找到 */

/* 辅助 */
void sl_print(const SeqList *l, const char *tag);
size_t sl_size(const SeqList *l);

#endif
```

### 2.2 实现 `seqlist.c`

```c
#include "seqlist.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define INIT_CAP_DEFAULT  8

/* ---------- 生命周期 ---------- */

SeqList *sl_create(size_t init_cap)
{
    if (init_cap == 0) init_cap = INIT_CAP_DEFAULT;

    SeqList *l = malloc(sizeof(SeqList));
    if (!l) return NULL;

    l->data = malloc(init_cap * sizeof(int));
    if (!l->data) {
        free(l);
        return NULL;
    }

    l->size = 0;
    l->capacity = init_cap;
    return l;
}

void sl_destroy(SeqList *l)
{
    if (!l) return;
    free(l->data);
    free(l);
}

/* ---------- 内部：扩容 ---------- */

static int sl_ensure_capacity(SeqList *l, size_t need)
{
    if (need <= l->capacity) return 0;

    size_t newcap = l->capacity ? l->capacity : INIT_CAP_DEFAULT;
    while (newcap < need) {
        newcap *= 2;                       /* 倍增策略，摊还 O(1) */
    }

    int *p = realloc(l->data, newcap * sizeof(int));
    if (!p) return -1;                     /* 扩容失败，原数据还在 */

    l->data = p;
    l->capacity = newcap;
    return 0;
}

/* ---------- 增 ---------- */

int sl_push_back(SeqList *l, int v)
{
    if (!l) return -1;
    if (sl_ensure_capacity(l, l->size + 1) != 0) return -2;

    l->data[l->size++] = v;
    return 0;
}

int sl_insert(SeqList *l, size_t pos, int v)
{
    if (!l) return -1;
    if (pos > l->size) return -2;                       /* pos == size 允许（等于追加） */
    if (sl_ensure_capacity(l, l->size + 1) != 0) return -3;

    for (size_t i = l->size; i > pos; i--) {            /* 从后往前挪 */
        l->data[i] = l->data[i - 1];
    }
    l->data[pos] = v;
    l->size++;
    return 0;
}

/* ---------- 删 ---------- */

int sl_remove_at(SeqList *l, size_t pos)
{
    if (!l || pos >= l->size) return -1;

    for (size_t i = pos; i < l->size - 1; i++) {        /* 从前往后挪 */
        l->data[i] = l->data[i + 1];
    }
    l->size--;
    return 0;
}

int sl_remove_value(SeqList *l, int v)
{
    if (!l) return -1;

    for (size_t i = 0; i < l->size; i++) {
        if (l->data[i] == v) return sl_remove_at(l, i);
    }
    return -1;
}

int sl_pop_back(SeqList *l, int *out)
{
    if (!l || l->size == 0) return -1;

    if (out) *out = l->data[l->size - 1];
    l->size--;
    return 0;
}

/* ---------- 改 / 查 ---------- */

int sl_get(const SeqList *l, size_t pos, int *out)
{
    if (!l || pos >= l->size) return -1;
    if (out) *out = l->data[pos];
    return 0;
}

int sl_set(SeqList *l, size_t pos, int v)
{
    if (!l || pos >= l->size) return -1;
    l->data[pos] = v;
    return 0;
}

int sl_find(const SeqList *l, int v)
{
    if (!l) return -1;
    for (size_t i = 0; i < l->size; i++) {
        if (l->data[i] == v) return (int)i;
    }
    return -1;
}

/* ---------- 辅助 ---------- */

void sl_print(const SeqList *l, const char *tag)
{
    printf("%s size=%zu cap=%zu: [", tag, l->size, l->capacity);
    for (size_t i = 0; i < l->size; i++) {
        printf("%d%s", l->data[i], (i + 1 < l->size) ? ", " : "");
    }
    printf("]\n");
}

size_t sl_size(const SeqList *l) { return l ? l->size : 0; }
```

### 2.3 测试 `main.c`

```c
#include "seqlist.h"
#include <stdio.h>

int main(void)
{
    SeqList *l = sl_create(2);
    if (!l) return 1;

    /* 追加，观察扩容 */
    for (int i = 1; i <= 5; i++) {
        sl_push_back(l, i * 10);
    }
    sl_print(l, "push 5 次后");          /* cap 应该从 2 → 4 → 8 */

    /* 插入 */
    sl_insert(l, 0, 999);
    sl_print(l, "头部插入 999");

    sl_insert(l, 3, 777);
    sl_print(l, "位置3插入 777");

    /* 删除 */
    sl_remove_at(l, 2);
    sl_print(l, "删除位置2");

    sl_remove_value(l, 999);
    sl_print(l, "删除值 999");

    /* 查找 */
    int idx = sl_find(l, 50);
    printf("50 的下标: %d\n", idx);

    /* 改 */
    sl_set(l, 0, 111);
    sl_print(l, "改 a[0]=111");

    sl_destroy(l);
    return 0;
}
```

**预期输出**：

```
push 5 次后 size=5 cap=8: [10, 20, 30, 40, 50]
头部插入 999 size=6 cap=8: [999, 10, 20, 30, 40, 50]
位置3插入 777 size=7 cap=8: [999, 10, 20, 777, 30, 40, 50]
删除位置2 size=6 cap=8: [999, 10, 777, 30, 40, 50]
删除值 999 size=5 cap=8: [10, 777, 30, 40, 50]
50 的下标: 4
改 a[0]=111 size=5 cap=8: [111, 777, 30, 40, 50]
```

---

## 3. 三个设计决策，值得细想

### 3.1 为什么扩容是"×2"而不是"+10"

| 策略 | 追加 n 次的拷贝总次数 | 均摊每次 |
|---|---|---|
| 每次 +1 | 1+2+3+...+n = n²/2 | **O(n)** |
| 每次 ×2 | 1+2+4+...+n ≈ 2n | **O(1)** |

**这就是"摊还分析"（amortized analysis）**：单次扩容是 O(n)，但摊到每次追加只有 O(1)。

**×1.5 还是 ×2？** 1.5 更省内存（浪费少），2 更快（扩容次数少）。Java ArrayList 用 1.5，glibc 的 realloc 类似 2。

### 3.2 为什么用 `realloc` 而不是"新建 + 拷贝 + 释放"

`realloc` 会在**原位置后面有空间时直接扩展**，避免拷贝：

```
原:   [####____]      后有空闲 → 原地扩展，O(1)
      ↑已有

原:   [####][其他]    后无空闲 → 找新块，拷贝，free 旧的，O(n)
```

**但 `realloc` 有个陷阱**：

```c
/* ❌ 错误：如果 realloc 失败，原指针丢失，内存泄漏 */
l->data = realloc(l->data, newsize);

/* ✅ 正确：先接住返回值 */
int *p = realloc(l->data, newsize);
if (!p) return -1;          /* 失败时 l->data 仍然有效 */
l->data = p;
```

### 3.3 为什么 `sl_create` 返回指针，而不是返回结构体

```c
SeqList *sl_create(...);        /* 返回指针 */
SeqList  sl_create(...);        /* 返回结构体（也行） */
```

两种都可以。返回指针的好处是**内部数据在堆上，结构体地址稳定**（不会因为按值传递而复制）。返回结构体在 C 里也常见（小结构体复制成本低）。

**我选指针，因为要和后面的链表接口保持一致**——链表必须用指针（节点是动态分配的）。

---

## 4. 顺序表的优缺点

| 优点 | 缺点 |
|---|---|
| 随机访问 O(1)，`a[i]` 直接算地址 | 插入/删除 O(n)，要挪元素 |
| 内存连续，**缓存友好**（实际跑得快） | 需要预先分配或扩容（可能失败） |
| 实现简单，不用管指针 | 扩容时可能大规模拷贝，**实时性差** |
| 无额外指针开销（链表每个节点多 8 字节） | 内存碎片（多次 realloc） |

**嵌入式里的判断**：

| 场景 | 选择 |
|---|---|
| 元素数量已知且固定 | 静态数组，别用动态 |
| 频繁随机访问（查表） | 顺序表 |
| 频繁中间插入删除 | 链表 |
| 实时性要求高（中断里） | **都不用动态分配**，用静态环形缓冲 |
| 内存 < 8KB 的 MCU | **避免 malloc**，用静态数组 + 手动管理 |

> **重要**：STM32 的 HAL 里几乎看不到 `malloc`。**嵌入式工程通常禁用动态内存**——因为碎片化会导致运行几小时后突然分配失败，且极难复现。**但你要理解顺序表，因为它是"动态数组"的原型，PC 端代码离不开它。**

---

# 第八部分　链表

## 1. 链表 VS 顺序表：核心差异

| | 顺序表 | 链表 |
|---|---|---|
| 内存 | **连续**一块 | **分散**的节点，靠指针串起来 |
| 随机访问 | O(1) | **O(n)**（必须从头走） |
| 头部插入 | O(n) | **O(1)** |
| 中间插入（已知位置节点） | O(n) | **O(1)**（改两个指针） |
| 删除（已知位置节点） | O(n) | **O(1)** |
| 内存开销 | 只有数据 | 每节点多 8 字节指针 |
| 缓存 | **友好** | 不友好（跳内存） |

**一句话**："**数组是排好的座位，链表是手拉手的人**"。找人（访问）数组快，插队（插入）链表快。

---

## 2. 节点定义与创建

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int          data;
    struct Node *next;
} Node;
```

### 2.1 创建单个节点

```c
static Node *node_new(int value)
{
    Node *n = malloc(sizeof(Node));
    if (!n) return NULL;
    n->data = value;
    n->next = NULL;
    return n;
}
```

> **注意 `sizeof(Node)` 而不是 `sizeof(Node*)`**。写 `sizeof(*n)` 更保险——改类型时自动跟着变。

---

## 3. 三种建表方式

### 3.1 头插法（逆序建表）O(1)/次

```c
/* 从数组建表，头插：结果与输入顺序相反 */
Node *list_from_array_head(const int *a, int n)
{
    Node *head = NULL;
    for (int i = 0; i < n; i++) {
        Node *n = node_new(a[i]);
        if (!n) { /* 处理失败：释放已建的 */ break; }
        n->next = head;         /* 新节点指向原头 */
        head = n;               /* 头指针前移 */
    }
    return head;
}
```

**过程**（输入 `[1,2,3]`）：

```
i=0: head → [1] → NULL
i=1: head → [2] → [1] → NULL
i=2: head → [3] → [2] → [1] → NULL      ← 逆序了
```

**优点**：O(1)，不用找尾巴。
**用途**：**链表逆置的最简实现**——把原链表节点依次头插到新表。

### 3.2 尾插法（顺序建表）需要 tail 指针

```c
/* 尾插：结果与输入顺序一致 */
Node *list_from_array_tail(const int *a, int n)
{
    Node *head = NULL, *tail = NULL;

    for (int i = 0; i < n; i++) {
        Node *n = node_new(a[i]);
        if (!n) break;

        if (!head) {
            head = tail = n;          /* 第一个节点 */
        } else {
            tail->next = n;           /* 接到尾巴后面 */
            tail = n;                 /* 尾巴前移 */
        }
    }
    return head;
}
```

**为什么需要 `tail`**：没有 tail 的话，每次追加都要从头走到尾，建 n 个节点变成 O(n²)。

> **这是链表最常见的性能陷阱**：**维护一个尾指针，把 O(n) 追加变成 O(1)**。

### 3.3 带头结点（哨兵节点）

```c
/* 头结点不存数据（或存长度），只用来"占位" */
Node *list_create_with_dummy(void)
{
    Node *dummy = node_new(0);
    return dummy;         /* dummy 本身是"头结点"，dummy->next 才是第一个数据节点 */
}
```

**带头结点的好处**：

| 操作 | 不带头结点 | 带头结点 |
|---|---|---|
| 头部插入 | **要特判**：`if (head == NULL)` | 不用判，统一 `n->next = dummy->next; dummy->next = n;` |
| 删除第一个 | **要特判**：改 head 指针 | 不用判 |
| 代码分支 | 多 | **少** |

> **判断标准**：**如果"删除/插入第一个节点"需要单独写 if，就用头结点。**
> 但头结点也有代价：**头指针本身不能为空**，遍历时从 `head->next` 开始，容易写错。**新手建议先用不带头结点的版本，把特判理解透**。

---

## 4. 遍历与打印

```c
void list_print(const Node *head, const char *tag)
{
    printf("%s: ", tag);
    for (const Node *p = head; p; p = p->next) {
        printf("%d -> ", p->data);
    }
    printf("NULL\n");
}

int list_length(const Node *head)
{
    int n = 0;
    for (const Node *p = head; p; p = p->next) n++;
    return n;
}
```

> **两个细节**：
> - 用 `for (const Node *p = head; p; p = p->next)` 而不是 `while (p != NULL)`——更紧凑，且能一眼看出"p 是只读的"
> - 打印函数用 `const Node *`，承诺不修改链表

---

## 5. 插入

### 5.1 头部插入 O(1)

```c
int list_push_front(Node **phead, int value)
{
    Node *n = node_new(value);
    if (!n) return -1;
    n->next = *phead;
    *phead = n;
    return 0;
}
```

> **为什么参数是 `Node **phead`？**
> 因为要**修改调用者的 head 指针**。C 语言按值传参，传 `Node *head` 只能改 `head` 的副本。
> **这是新手最容易卡住的地方**——凡是"需要在函数里改指针本身"，就传二级指针。

### 5.2 尾部插入

```c
int list_push_back(Node **phead, int value)
{
    Node *n = node_new(value);
    if (!n) return -1;

    if (!*phead) {              /* 空链表 */
        *phead = n;
        return 0;
    }

    Node *p = *phead;
    while (p->next) p = p->next;   /* 走到最后一个 */
    p->next = n;
    return 0;
}
```

**复杂度 O(n)**（因为要走到末尾）。**如果要频繁尾插，维护 tail 指针**（见 3.2）。

### 5.3 指定位置插入

```c
/* 在第 pos 个位置（0 起始）插入，pos == 长度时等于尾插 */
int list_insert_at(Node **phead, int pos, int value)
{
    if (pos < 0) return -1;
    if (pos == 0) return list_push_front(phead, value);

    Node *prev = *phead;
    for (int i = 0; i < pos - 1 && prev; i++) {   /* 走到 pos 的前一个 */
        prev = prev->next;
    }
    if (!prev) return -2;                          /* pos 超出范围 */

    Node *n = node_new(value);
    if (!n) return -3;

    n->next = prev->next;
    prev->next = n;
    return 0;
}
```

**指针操作的两步**：

```c
n->next = prev->next;     /* ① 新节点先接上后面（顺序不能反！） */
prev->next = n;           /* ② 前一个节点改指向新节点 */
```

**反了会怎样**：

```c
prev->next = n;           /* ① 先改指向，后面的链表就"丢了" */
n->next = prev->next;     /* ② 这时 prev->next 已经是 n，n 指向自己 → 自环 */
```

> **口诀：先接后，再断前。** 插入和删除都遵守这个顺序。

---

## 6. 删除

### 6.1 删除指定值（第一个匹配）

```c
int list_remove_value(Node **phead, int value)
{
    Node **pp = phead;              /* 二级指针法，避免特判 */
    while (*pp) {
        if ((*pp)->data == value) {
            Node *victim = *pp;
            *pp = victim->next;      /* 让"指向它的那个指针"跳过它 */
            free(victim);
            return 0;
        }
        pp = &(*pp)->next;
    }
    return -1;                       /* 没找到 */
}
```

> **`Node **pp` 的技巧叫"二级指针遍历"**，好处是：**删除头节点和中间节点用同一段代码，不需要特判**。
> 这是《Linus Torvalds 谈指针》里提到的经典技巧——"理解指针的人会写 `Node **`"。

**过程**（删 2，链表 `1->2->3`）：

```
初始:     phead ──→ [1|●] ──→ [2|●] ──→ [3|NULL]
          pp = phead

检查 *pp = [1]，data=1 ≠ 2 → pp = &[1].next

检查 *pp = [2]，data=2 == 2 → 找到！
  victim = [2]
  *pp = [2].next = [3]      ← [1].next 现在指向 [3]
  free([2])

结果:     [1|●] ──→ [3|NULL]
```

### 6.2 删除所有匹配值

```c
int list_remove_all(Node **phead, int value)
{
    int cnt = 0;
    Node **pp = phead;
    while (*pp) {
        if ((*pp)->data == value) {
            Node *victim = *pp;
            *pp = victim->next;
            free(victim);
            cnt++;
            /* 注意：这里 pp 不前进，因为 *pp 已经变成下一个节点 */
        } else {
            pp = &(*pp)->next;
        }
    }
    return cnt;
}
```

**关键**：删除后**不移动 pp**，因为 `*pp` 已经指向下一个节点了。移动会跳过一个。

### 6.3 删除指定位置

```c
int list_remove_at(Node **phead, int pos)
{
    if (pos < 0) return -1;

    Node **pp = phead;
    for (int i = 0; i < pos && *pp; i++) {
        pp = &(*pp)->next;
    }
    if (!*pp) return -2;

    Node *victim = *pp;
    *pp = victim->next;
    free(victim);
    return 0;
}
```

---

## 7. 销毁（防止内存泄漏）

```c
void list_destroy(Node **phead)
{
    Node *p = *phead;
    while (p) {
        Node *next = p->next;      /* 先存 next，再 free */
        free(p);
        p = next;
    }
    *phead = NULL;
}
```

> **必须"先存 next 再 free"**：`free(p)` 之后 `p->next` 就是访问已释放内存（use-after-free）。ASAN 会立刻报错。

**用 ASAN 验证有没有泄漏**：

```bash
gcc -fsanitize=address -g -O0 list.c -o list && ./list
```

如果忘了释放某个节点，退出时 ASAN 会打印：

```
==12345==ERROR: LeakSanitizer: detected memory leaks
Direct leak of 16 byte(s) in 1 object(s) ...
```

---

## 8. 链表的经典操作

### 8.1 逆置（就地，不用额外节点）O(n)

**方法一：三指针迭代**

```c
Node *list_reverse(Node *head)
{
    Node *prev = NULL, *cur = head;

    while (cur) {
        Node *next = cur->next;    /* 先存下一个 */
        cur->next = prev;          /* 反向指 */
        prev = cur;                /* prev 前进 */
        cur = next;                /* cur 前进 */
    }
    return prev;                   /* prev 最终指向原尾（新头） */
}
```

**过程**（`1->2->3`）：

```
初始: prev=NULL, cur=[1]
第1轮: next=[2]  [1].next=NULL  prev=[1]  cur=[2]
第2轮: next=[3]  [2].next=[1]   prev=[2]  cur=[3]
第3轮: next=NULL [3].next=[2]   prev=[3]  cur=NULL
返回 prev=[3] → 3->2->1->NULL
```

**方法二：头插法重建**（复用第 3.1 节的思路）

```c
Node *list_reverse_v2(Node *head)
{
    Node *newhead = NULL;
    while (head) {
        Node *n = head;
        head = head->next;
        n->next = newhead;
        newhead = n;
    }
    return newhead;
}
```

两种都是 O(n)、O(1) 空间。**面试和考试都常考，务必能默写。**

### 8.2 找中间节点（快慢指针）

```c
Node *list_middle(Node *head)
{
    Node *slow = head, *fast = head;

    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    return slow;      /* 偶数个节点时返回中间偏后的那个 */
}
```

**原理**：fast 走两步，slow 走一步。fast 到头时，slow 正好在中间。

**这是快慢指针的基本功**，后面判环、找环入口都靠它。

### 8.3 判断是否有环（Floyd 判圈算法）

```c
int list_has_cycle(const Node *head)
{
    const Node *slow = head, *fast = head;

    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) return 1;      /* 相遇 → 有环 */
    }
    return 0;
}
```

**为什么一定相遇**：有环时，fast 每轮比 slow 多走一步。两者都在环里，距离每轮减 1，**必然在环长步内相遇**。

### 8.4 找环的入口

```c
Node *list_cycle_entry(Node *head)
{
    Node *slow = head, *fast = head;

    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {
            /* 相遇后，一个从 head 出发，一个从相遇点出发，同速前进 */
            Node *p = head;
            while (p != slow) {
                p = p->next;
                slow = slow->next;
            }
            return p;               /* 相遇点就是环入口 */
        }
    }
    return NULL;
}
```

**数学证明**（设头到入口距离 a，入口到相遇点距离 b，环长 L）：

- slow 走了 `a + b`
- fast 走了 `a + b + kL`（多绕了 k 圈）
- fast = 2 × slow → `a + b + kL = 2(a + b)` → `a = kL - b`

所以"从头走 a 步"和"从相遇点走 kL - b 步"会同时到达入口。

### 8.5 合并两个有序链表

```c
Node *list_merge_sorted(Node *a, Node *b)
{
    Node dummy = {0, NULL};         /* 栈上的哨兵，不用 malloc */
    Node *tail = &dummy;

    while (a && b) {
        if (a->data <= b->data) {   /* <= 保证稳定 */
            tail->next = a;
            a = a->next;
        } else {
            tail->next = b;
            b = b->next;
        }
        tail = tail->next;
    }
    tail->next = a ? a : b;         /* 接上剩余部分 */

    return dummy.next;
}
```

> **这个 `dummy` 是栈上的局部变量，函数返回后失效**——但 `dummy.next` 指向的是堆上的节点，返回它是安全的。**这是"栈上哨兵"的经典用法**，比 `malloc` 一个头结点干净。

**`tail->next = a ? a : b` 这一行**：不用 while 循环把剩余部分逐个接上，直接一次挂上去，O(1)。

### 8.6 找倒数第 k 个节点（一次遍历）

```c
Node *list_kth_from_end(Node *head, int k)
{
    if (k <= 0) return NULL;

    Node *fast = head, *slow = head;

    for (int i = 0; i < k; i++) {       /* fast 先走 k 步 */
        if (!fast) return NULL;         /* k 超过链表长度 */
        fast = fast->next;
    }

    while (fast) {                      /* 同步前进 */
        slow = slow->next;
        fast = fast->next;
    }
    return slow;
}
```

**原理**：fast 和 slow 相隔 k 个节点。fast 到尾时，slow 正好是倒数第 k 个。

---

## 9. 链表实现的取舍

| 设计选择 | 什么时候选 |
|---|---|
| **不带头结点** | 学习、逻辑简单、对特判能掌握 |
| **带头结点** | 工程代码，减少特判，删除第一个不用改 head |
| **单向链表** | 只需单向遍历（栈、队列、简单列表） |
| **双向链表** | 需要 O(1) 删除已知节点（LRU 缓存） |
| **循环链表** | 任务调度轮转、环形缓冲 |
| **维护 tail 指针** | 频繁尾插（队列） |

**嵌入式里的现实**：**链表用得比数组少**。因为节点分散、缓存不友好、`malloc` 有碎片风险。**但在需要"动态增删、数量不定"的场合（如协议栈的包缓冲、事件队列），它还是必需的。**

---

# 第九部分　栈

## 1. 什么是栈（LIFO）

**定义**：后进先出（Last In First Out）。只能在一端（栈顶）插入和删除。

**生活类比**：**一摞盘子**。只能从最上面拿，也只能往最上面放。想拿最底下的，必须先搬走上面所有的。

```
        ┌─────┐  ← 栈顶（top）只能在这操作
        │  3  │
        ├─────┤
        │  2  │
        ├─────┤
        │  1  │
        └─────┘  ← 栈底
```

**三个基本操作**：

| 操作 | 含义 | 复杂度 |
|---|---|---|
| `push(x)` | 压栈：放到栈顶 | O(1) |
| `pop()` | 出栈：取出栈顶 | O(1) |
| `top()` | 看栈顶（不取出） | O(1) |

---

## 2. 栈的三种实现

### 2.1 数组栈（最常用）

```c
#define STACK_MAX 64

typedef struct {
    int   data[STACK_MAX];
    int   top;            /* 栈顶下标，-1 表示空 */
} Stack;

void  stack_init(Stack *s)          { s->top = -1; }
int   stack_is_empty(const Stack *s){ return s->top == -1; }
int   stack_is_full(const Stack *s) { return s->top == STACK_MAX - 1; }

int stack_push(Stack *s, int v)
{
    if (stack_is_full(s)) return -1;    /* 栈满 */
    s->data[++s->top] = v;              /* 先自增再存 */
    return 0;
}

int stack_pop(Stack *s, int *out)
{
    if (stack_is_empty(s)) return -1;
    if (out) *out = s->data[s->top];
    s->top--;                            /* 只减下标，数据留着（下次会被覆盖） */
    return 0;
}

int stack_top(const Stack *s, int *out)
{
    if (stack_is_empty(s)) return -1;
    if (out) *out = s->data[s->top];
    return 0;
}
```

**测试**：

```c
#include <stdio.h>

int main(void)
{
    Stack s;
    stack_init(&s);

    for (int i = 1; i <= 3; i++) stack_push(&s, i * 10);

    int v;
    while (stack_pop(&s, &v) == 0) {
        printf("%d ", v);        /* 输出: 30 20 10 —— 后进先出 */
    }
    printf("\n");
    return 0;
}
```

> **数组栈的优点**：**内存连续、无 malloc、速度最快**。
> **这是嵌入式的首选**——只要栈深有上限（通常都有），就用静态数组。

### 2.2 动态数组栈（容量可伸缩）

```c
typedef struct {
    int   *data;
    int    top;          /* -1 表示空 */
    int    capacity;
} DynStack;

int dyn_push(DynStack *s, int v)
{
    if (s->top + 1 >= s->capacity) {
        int newcap = s->capacity ? s->capacity * 2 : 8;
        int *p = realloc(s->data, (size_t)newcap * sizeof(int));
        if (!p) return -1;
        s->data = p;
        s->capacity = newcap;
    }
    s->data[++s->top] = v;
    return 0;
}
```

**和顺序表的扩容逻辑一样**——都是"满了就 ×2"。

### 2.3 链栈

```c
typedef struct SNode {
    int           data;
    struct SNode *next;
} SNode;

typedef struct {
    SNode *top;          /* 栈顶就是链表头 */
} LinkedStack;

int ls_push(LinkedStack *s, int v)
{
    SNode *n = malloc(sizeof(SNode));
    if (!n) return -1;
    n->data = v;
    n->next = s->top;     /* 头插 */
    s->top = n;
    return 0;
}

int ls_pop(LinkedStack *s, int *out)
{
    if (!s->top) return -1;

    SNode *victim = s->top;
    if (out) *out = victim->data;
    s->top = victim->next;
    free(victim);
    return 0;
}
```

**链栈的特点**：

| 优点 | 缺点 |
|---|---|
| 容量无上限（受内存限制） | 每次 push 要 malloc，**慢且可能失败** |
| 不会"栈满" | 每个节点多 8 字节 |
| **头插 = O(1)**，天然适合栈 | 内存碎片 |

> **嵌入式里几乎不用链栈**——`malloc` 在实时系统里是禁忌。**但它能帮你理解"栈就是只能在一端操作的链表"。**

---

## 3. 栈的经典应用

### 3.1 括号匹配（最经典的栈题）

```c
#include <stdio.h>
#include <string.h>

/* 判断括号是否匹配，返回 1 匹配，0 不匹配 */
int brackets_match(const char *s)
{
    char stack[128];
    int top = -1;

    for (const char *p = s; *p; p++) {
        switch (*p) {
        case '(': case '[': case '{':
            if (top >= 127) return 0;        /* 栈满，说明嵌套太深 */
            stack[++top] = *p;
            break;

        case ')':
            if (top < 0 || stack[top] != '(') return 0;
            top--; break;
        case ']':
            if (top < 0 || stack[top] != '[') return 0;
            top--; break;
        case '}':
            if (top < 0 || stack[top] != '{') return 0;
            top--; break;

        default: break;                       /* 其他字符忽略 */
        }
    }
    return top == -1;                         /* 栈空才是匹配 */
}

int main(void)
{
    printf("%d\n", brackets_match("(a[b]{c})"));   /* 1 */
    printf("%d\n", brackets_match("(a[b)]"));      /* 0 */
    printf("%d\n", brackets_match("((("));         /* 0 */
    printf("%d\n", brackets_match(")))"));         /* 0 */
    return 0;
}
```

**为什么用栈**：括号是**嵌套结构**，最近打开的必须最先关闭 → 后进先出。

**编译器就靠这个检查语法**——你写代码时的"括号不匹配"报错，原理就是这个函数。

### 3.2 逆波兰表达式求值（后缀表达式）

**中缀**（人写的）：`3 + 4 * 2`
**后缀**（机器算的）：`3 4 2 * +`

**规则**：遇到数字压栈；遇到运算符，弹出两个数计算，结果压回。

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

/* 计算后缀表达式，如 "3 4 2 * +" = 11 */
double eval_rpn(const char *expr)
{
    double stack[64];
    int top = -1;

    char buf[64];
    strncpy(buf, expr, sizeof(buf) - 1);
    buf[sizeof(buf) - 1] = '\0';

    char *tok = strtok(buf, " ");
    while (tok) {
        if (isdigit((unsigned char)tok[0]) || tok[0] == '-' || tok[0] == '.') {
            stack[++top] = atof(tok);                  /* 数字：压栈 */
        } else {
            if (top < 1) return 0;                      /* 操作数不足 */
            double b = stack[top--];                    /* 注意顺序！ */
            double a = stack[top--];
            double r = 0;

            switch (tok[0]) {
            case '+': r = a + b; break;
            case '-': r = a - b; break;                 /* a - b，不是 b - a */
            case '*': r = a * b; break;
            case '/': r = (b != 0) ? a / b : 0; break;
            default: return 0;
            }
            stack[++top] = r;
        }
        tok = strtok(NULL, " ");
    }
    return (top == 0) ? stack[0] : 0;
}

int main(void)
{
    printf("%.2f\n", eval_rpn("3 4 2 * +"));      /* 11.00 */
    printf("%.2f\n", eval_rpn("5 1 2 + 4 * + 3 -"));  /* 14.00 */
    return 0;
}
```

> **⚠️ 最容易错的地方**：弹栈顺序。栈里是 `[a, b]`（a 先压入），弹出时先出 b 再出 a，所以 `a - b` 里 a 是**后弹出**的那个。写错就变成 `b - a`，减法除法结果全反。

**为什么用后缀**：**没有括号，不需要优先级规则**。编译器/计算器内部就是这么算的。

### 3.3 中缀转后缀（调度场算法，了解）

```c
/* 简化版：只处理 + - * / 和数字，不处理括号优先级细节 */
void infix_to_postfix(const char *in, char *out)
```

思路：

| 遇到 | 动作 |
|---|---|
| 数字 | 直接输出 |
| 运算符 | 弹出栈中优先级 ≥ 它的运算符输出，然后自己压栈 |
| `(` | 压栈 |
| `)` | 弹出到 `(` 为止 |

**这是编译原理的第一个实战**。理解了它，你就明白为什么"表达式求值"在机器里要做两次遍历（转后缀 + 求值）。

### 3.4 函数调用栈（最重要的"栈"）

**你写的每个函数调用，底层都是一个栈**：

```c
int f(int x) { return x * 2; }
int g(int x) { return f(x) + 1; }
int main(void) { return g(3); }
```

**栈帧变化**：

```
main 调用 g:
  ┌──────────────┐
  │ main 的栈帧   │  ← 局部变量、返回地址
  ├──────────────┤
  │ g 的栈帧      │  ← 参数 x=3、返回地址
  └──────────────┘  ← 栈顶

g 调用 f:
  ┌──────────────┐
  │ main 的栈帧   │
  ├──────────────┤
  │ g 的栈帧      │
  ├──────────────┤
  │ f 的栈帧      │  ← x=3
  └──────────────┘  ← 栈顶

f 返回 → f 栈帧弹出
g 返回 → g 栈帧弹出
```

**这就是"栈溢出"（Stack Overflow）的来源**：

```c
void recurse(void) { recurse(); }    /* 无限递归 → 栈帧无限堆叠 → 崩溃 */
```

**嵌入式里的实际后果**：STM32F103C8T6 的栈默认 1KB（链接脚本里 `_Min_Stack_Size = 0x400`）。**递归超过约 30 层就爆栈**，表现为 HardFault 或莫名其妙的重启。

> **这就是为什么嵌入式代码几乎不用递归**——**深度不可控的递归在 MCU 上等于定时炸弹**。

---

## 4. 栈的应用清单

| 场景 | 为什么用栈 |
|---|---|
| 括号匹配 | 嵌套结构，最近打开的先关 |
| 表达式求值/转换 | 运算符优先级是嵌套的 |
| 函数调用 | 返回地址、局部变量要"后进先出"地恢复 |
| **撤销（Undo）** | 最后做的操作最先撤销 |
| 浏览器后退 | 最后访问的页面最先返回 |
| **深度优先搜索（DFS）** | 回溯时回到上一层 |
| **中断嵌套** | 高优先级中断可打断低优先级，返回时按相反顺序 |
| **协议数据解析** | 嵌套的 TLV 结构 |

**嵌入式里的高频应用**：**中断嵌套**。

```
主程序运行
  ↓ 中断 A 触发
A 的上下文压栈
  ↓ 中断 B（优先级更高）触发
B 的上下文压栈
  ↓ B 处理完，出栈
回到 A 继续
  ↓ A 处理完，出栈
回到主程序
```

**这个"上下文压栈/出栈"就是硬件自动完成的**（Cortex-M 在进入中断时自动把 R0-R3、R12、LR、PC、xPSR 压栈），你写的 `while(1)` 才能不被打乱。

---

# 第十部分　队列

## 1. 什么是队列（FIFO）

**定义**：先进先出（First In First Out）。**队尾入队，队头出队**。

**生活类比**：**排队买饭**。先来的先买，后来的排在队尾。

```
  出队 ←  ┌───┬───┬───┬───┐  ← 入队
  (front) │ 1 │ 2 │ 3 │ 4 │  (rear)
          └───┴───┴───┴───┘
```

**四个基本操作**：

| 操作 | 含义 |
|---|---|
| `enqueue(x)` | 入队：加到队尾 |
| `dequeue()` | 出队：从队头取出 |
| `front()` | 看队头（不取出） |
| `is_empty()` | 判空 |

**和栈的唯一区别**：栈在一端进出，队列在两端的**同一侧进、另一侧出**。

---

## 2. 顺序队列的"假溢出"问题

**朴素实现**：

```c
int q[5];
int front = 0, rear = 0;      /* rear 指向"下一个空位" */

void enqueue(int v) { q[rear++] = v; }
int  dequeue(void)  { return q[front++]; }
```

**问题演示**（容量 5）：

```
初始:     [ ][ ][ ][ ][ ]     front=0 rear=0

入队 5 个: [1][2][3][4][5]     front=0 rear=5

出队 3 个: [ ][ ][ ][4][5]     front=3 rear=5
                ↑ 前 3 格空了

再入队 1 个: rear 已经到 5，越界！
```

**明明有 3 个空位，却入不了队**——这就是"**假溢出**"。

**解法**：让 rear 走到末尾后**绕回开头** —— 这就是**循环队列**。

---

## 3. 循环队列（环形缓冲区）

### 3.1 核心思想

```
容量 N=5 的环形队列:

        0   1   2   3   4
      ┌───┬───┬───┬───┬───┐
      │   │   │   │   │   │   ← 数组首尾相接
      └───┴───┴───┴───┴───┘
        ↑               ↑
      front           rear

front/rear 移动时： rear = (rear + 1) % N
```

**关键公式**：

```c
rear  = (rear + 1) % N;
front = (front + 1) % N;
```

### 3.2 判空与判满（重要！）

**问题**：如果只用 `front == rear` 判空，那"队满"时 front 也等于 rear，无法区分。

**两种解法**：

| 解法 | 判空 | 判满 | 牺牲 |
|---|---|---|---|
| **① 浪费一个格子** | `front == rear` | `(rear + 1) % N == front` | **容量只能用 N-1** |
| ② 额外计数变量 | `count == 0` | `count == N` | 多 4 字节 |
| ③ 额外标志位 | `front == rear && !full` | `front == rear && full` | 多 1 字节，逻辑绕 |

**工程上最常用 ①**——牺牲一个格子换代码简洁。

### 3.3 完整实现

```c
#ifndef RINGBUF_H
#define RINGBUF_H

#include <stddef.h>
#include <stdint.h>

typedef struct {
    uint8_t *buf;
    size_t   cap;        /* 实际可用容量 = 分配大小 - 1 */
    size_t   head;       /* 出队位置 */
    size_t   tail;       /* 入队位置 */
} RingBuf;

void   rb_init(RingBuf *rb, uint8_t *storage, size_t size);
void   rb_reset(RingBuf *rb);
size_t rb_capacity(const RingBuf *rb);
size_t rb_count(const RingBuf *rb);
int    rb_is_empty(const RingBuf *rb);
int    rb_is_full(const RingBuf *rb);

int    rb_put(RingBuf *rb, uint8_t byte);              /* 入队一个字节 */
int    rb_get(RingBuf *rb, uint8_t *byte);             /* 出队一个字节 */
size_t rb_write(RingBuf *rb, const uint8_t *src, size_t n);   /* 批量写 */
size_t rb_read(RingBuf *rb, uint8_t *dst, size_t n);          /* 批量读 */

#endif
```

```c
#include "ringbuf.h"
#include <string.h>

void rb_init(RingBuf *rb, uint8_t *storage, size_t size)
{
    rb->buf  = storage;
    rb->cap  = size - 1;        /* 浪费一个格子 */
    rb->head = 0;
    rb->tail = 0;
}

void rb_reset(RingBuf *rb) { rb->head = rb->tail = 0; }

size_t rb_capacity(const RingBuf *rb) { return rb->cap; }

size_t rb_count(const RingBuf *rb)
{
    return (rb->tail + rb->cap + 1 - rb->head) % (rb->cap + 1);
}

int rb_is_empty(const RingBuf *rb) { return rb->head == rb->tail; }
int rb_is_full(const RingBuf *rb)  { return (rb->tail + 1) % (rb->cap + 1) == rb->head; }

int rb_put(RingBuf *rb, uint8_t byte)
{
    size_t next = (rb->tail + 1) % (rb->cap + 1);
    if (next == rb->head) return -1;        /* 满 */

    rb->buf[rb->tail] = byte;
    rb->tail = next;
    return 0;
}

int rb_get(RingBuf *rb, uint8_t *byte)
{
    if (rb->head == rb->tail) return -1;    /* 空 */

    *byte = rb->buf[rb->head];
    rb->head = (rb->head + 1) % (rb->cap + 1);
    return 0;
}

size_t rb_write(RingBuf *rb, const uint8_t *src, size_t n)
{
    size_t written = 0;
    while (written < n && rb_put(rb, src[written]) == 0) {
        written++;
    }
    return written;                          /* 返回实际写入量 */
}

size_t rb_read(RingBuf *rb, uint8_t *dst, size_t n)
{
    size_t read = 0;
    while (read < n && rb_get(rb, &dst[read]) == 0) {
        read++;
    }
    return read;
}
```

**测试**：

```c
#include "ringbuf.h"
#include <stdio.h>

int main(void)
{
    uint8_t storage[8];
    RingBuf rb;
    rb_init(&rb, storage, sizeof(storage));

    printf("容量: %zu\n", rb_capacity(&rb));    /* 7 */

    /* 写满 */
    for (int i = 1; i <= 10; i++) {
        if (rb_put(&rb, (uint8_t)i) == 0) {
            printf("写入 %d\n", i);
        } else {
            printf("满了，%d 写入失败\n", i);
        }
    }

    printf("当前元素数: %zu\n", rb_count(&rb));

    /* 读 3 个 */
    uint8_t v;
    for (int i = 0; i < 3; i++) {
        if (rb_get(&rb, &v) == 0) printf("读出 %d\n", v);
    }

    printf("剩余元素数: %zu\n", rb_count(&rb));

    /* 再写 5 个，验证环形复用 */
    for (int i = 100; i < 105; i++) {
        printf("写入 %d: %s\n", i, rb_put(&rb, (uint8_t)i) == 0 ? "OK" : "满");
    }

    return 0;
}
```

---

## 4. ⭐ 环形缓冲区在 STM32 串口上的真实用法

**这是嵌入式里队列最重要的应用，没有之一。**

### 4.1 问题：串口接收会丢数据

**朴素写法**：

```c
uint8_t buf[256];
int idx = 0;

void USART1_IRQHandler(void)
{
    uint8_t b = USART1->DR;
    buf[idx++] = b;          /* 如果主循环处理慢，idx 会溢出 */
}
```

**问题**：
1. 主循环还没处理完，新数据就覆盖了旧数据
2. 不知道"哪些是新的"

### 4.2 解法：中断写、主循环读，用环形缓冲隔离

```c
/* ---------- 环形缓冲（上面实现的那套） ---------- */
static uint8_t  g_uart_rx_storage[256];
static RingBuf  g_uart_rx;

void UART_Init(void)
{
    rb_init(&g_uart_rx, g_uart_rx_storage, sizeof(g_uart_rx_storage));
    /* 使能 USART1 接收中断 ... */
}

/* ---------- 中断服务函数：只负责"塞进去" ---------- */
void USART1_IRQHandler(void)
{
    if (USART1->SR & USART_SR_RXNE) {
        uint8_t b = (uint8_t)(USART1->DR & 0xFF);
        rb_put(&g_uart_rx, b);        /* 满了就丢，中断里绝不等 */
    }
}

/* ---------- 主循环：慢慢处理 ---------- */
void process(void)
{
    uint8_t b;
    while (rb_get(&g_uart_rx, &b) == 0) {
        /* 处理一个字节，比如解析协议 */
    }
}
```

**这个结构为什么重要**：

| 特性 | 说明 |
|---|---|
| **解耦** | 中断只做"存"，主循环只做"取"，互不阻塞 |
| **抗抖动** | 主循环偶尔卡一下，数据还在缓冲里不会丢 |
| **无锁** | 单生产者（中断）+ 单消费者（主循环），**天然不需要关中断** |
| **定长** | 静态数组，**不用 malloc**，实时性可预测 |

> **注意**：真正的无锁需要 `head`/`tail` 是**原子读写的类型**（8/16/32 位对齐的自然宽度）。在 Cortex-M3 上，`uint32_t` 的读写是原子的，所以 32 位索引安全。

### 4.3 两个常见面试/实战问题

**Q1：缓冲满了怎么办？**

| 策略 | 做法 | 适用 |
|---|---|---|
| **丢新数据** | `rb_put` 返回 -1，中断里忽略 | 实时流（旧数据更重要） |
| 丢旧数据 | 覆盖最老的（head 前进一格） | 日志（最新数据更重要） |
| 拉高流控 | 通知发送方暂停（RTS/CTS） | 大数据块传输 |

**Q2：怎么知道"收到一帧完整数据"？**

两种做法：

1. **超时判帧**：超过 3.5 个字符时间没新数据 → 认为一帧结束（Modbus RTU 的做法）
2. **空闲中断**：STM32 的 `IDLE` 中断在总线空闲时触发，一次读走整帧

```c
/* 用 IDLE 中断判帧（HAL 库形式） */
void USART1_IRQHandler(void)
{
    if (__HAL_UART_GET_FLAG(&huart1, UART_FLAG_IDLE)) {
        __HAL_UART_CLEAR_IDLEFLAG(&huart1);
        g_frame_ready = 1;           /* 通知主循环：一帧到齐了 */
    }
}
```

---

## 5. 队列的其他实现

### 5.1 链队列（无容量上限）

```c
typedef struct QNode {
    int           data;
    struct QNode *next;
} QNode;

typedef struct {
    QNode *front;      /* 出队端 */
    QNode *rear;       /* 入队端 */
} LinkedQueue;

void lq_init(LinkedQueue *q) { q->front = q->rear = NULL; }

int lq_enqueue(LinkedQueue *q, int v)
{
    QNode *n = malloc(sizeof(QNode));
    if (!n) return -1;
    n->data = v;
    n->next = NULL;

    if (q->rear) q->rear->next = n;
    else         q->front = n;       /* 第一个节点 */
    q->rear = n;
    return 0;
}

int lq_dequeue(LinkedQueue *q, int *out)
{
    if (!q->front) return -1;

    QNode *victim = q->front;
    if (out) *out = victim->data;
    q->front = victim->next;
    if (!q->front) q->rear = NULL;   /* 队列空了，rear 也要置空 */
    free(victim);
    return 0;
}
```

> **易错点**：出队后如果队列变空，**必须把 rear 也置 NULL**，否则 rear 指向已释放的内存。下次 enqueue 时会写野指针。

### 5.2 用两个栈实现队列（面试常考）

```c
typedef struct {
    Stack in;      /* 入队用 */
    Stack out;     /* 出队用 */
} QueueByTwoStacks;

int q2s_enqueue(QueueByTwoStacks *q, int v)
{
    return stack_push(&q->in, v);
}

int q2s_dequeue(QueueByTwoStacks *q, int *out)
{
    if (stack_is_empty(&q->out)) {
        /* 把 in 全部倒到 out（顺序就反过来了） */
        int v;
        while (stack_pop(&q->in, &v) == 0) {
            stack_push(&q->out, v);
        }
    }
    return stack_pop(&q->out, out);
}
```

**为什么这样对**：`in` 里是 `[1,2,3]`（3 在顶），倒进 `out` 变成 `[3,2,1]`（1 在顶），正好按 1、2、3 出队。

**摊还复杂度 O(1)**：每个元素最多被搬两次（in→out），总操作 O(n)，摊到每次 O(1)。

---

## 6. 栈 vs 队列：一张表说清

| | 栈 Stack | 队列 Queue |
|---|---|---|
| 规则 | **后进先出** LIFO | **先进先出** FIFO |
| 操作端 | **同一端**（栈顶） | **两端**（队头出、队尾进） |
| 数组实现关键 | `top` 一个指针 | `front` + `rear` 两个指针，**要循环** |
| 典型应用 | 括号匹配、函数调用、DFS、撤销 | 缓冲、BFS、任务调度、打印队列 |
| 嵌入式应用 | 中断嵌套上下文 | **串口收发缓冲、消息队列** |

**记忆**：

> **栈是"一摞盘子"，队列是"一条队伍"。**
> 盘子只能从上面拿；队伍从前面走、后面来。

---

# 第十一部分　把一切串起来：一个完整的练手项目

## 任务：串口命令解析器

**需求**：

1. 收到一行命令（以 `\n` 结尾），解析并执行
2. 命令表用**函数指针数组**
3. 接收用**环形缓冲**
4. 参数用**指针数组**存
5. 日志写到**文件**（PC 端测试）

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdint.h>

/* ============ 1. 环形缓冲（略，用第 10 部分的实现） ============ */
/* ============ 2. 命令处理函数 ============ */

static int cmd_led(int argc, char **argv)
{
    if (argc < 2) { printf("用法: led on|off\n"); return -1; }
    printf("[LED] %s\n", argv[1]);
    return 0;
}

static int cmd_baud(int argc, char **argv)
{
    if (argc < 2) { printf("用法: baud <rate>\n"); return -1; }
    int rate = atoi(argv[1]);
    printf("[BAUD] set to %d\n", rate);
    return 0;
}

static int cmd_help(int argc, char **argv);

/* ============ 3. 命令表（函数指针数组 + 指针数组） ============ */

typedef int (*cmd_fn_t)(int argc, char **argv);

static const struct {
    const char *name;
    cmd_fn_t    fn;
    const char *desc;
} g_cmd_table[] = {
    { "led",  cmd_led,  "led on|off   控制 LED" },
    { "baud", cmd_baud, "baud <rate>  设置波特率" },
    { "help", cmd_help, "help         显示帮助" },
};
#define NCMD  (sizeof(g_cmd_table) / sizeof(g_cmd_table[0]))

static int cmd_help(int argc, char **argv)
{
    (void)argc; (void)argv;
    for (size_t i = 0; i < NCMD; i++) {
        printf("  %s\n", g_cmd_table[i].desc);
    }
    return 0;
}

/* ============ 4. 解析与分发 ============ */

#define MAX_ARGS  8

static int exec_line(char *line)
{
    char *argv[MAX_ARGS];        /* 指针数组：存参数指针 */
    int   argc = 0;

    /* 按空格切分，原地修改 line */
    char *tok = strtok(line, " \t\r\n");
    while (tok && argc < MAX_ARGS) {
        argv[argc++] = tok;
        tok = strtok(NULL, " \t\r\n");
    }
    if (argc == 0) return 0;      /* 空行 */

    /* 查表分发 */
    for (size_t i = 0; i < NCMD; i++) {
        if (strcmp(argv[0], g_cmd_table[i].name) == 0) {
            return g_cmd_table[i].fn(argc, argv);      /* 函数指针调用 */
        }
    }
    printf("未知命令: %s（输入 help 查看）\n", argv[0]);
    return -1;
}

/* ============ 5. 主程序：从文件读命令（模拟串口） ============ */

int main(int argc, char **argv)
{
    if (argc < 2) {
        printf("用法: %s <命令文件>\n", argv[0]);
        return 1;
    }

    FILE *fp = fopen(argv[1], "r");
    if (!fp) { perror("fopen"); return 1; }

    char line[256];
    int lineno = 0;

    /* fgets 读行 → 解析 → 执行 */
    while (fgets(line, sizeof(line), fp)) {
        lineno++;
        printf("> %s", line);                 /* 回显 */
        exec_line(line);
    }

    fclose(fp);
    printf("共处理 %d 行\n", lineno);
    return 0;
}
```

**测试文件 `cmds.txt`**：

```
help
led on
led off
baud 115200
unknown_cmd
```

**运行**：

```bash
gcc -Wall -Wextra -g -O0 cmd.c -o cmd && ./cmd cmds.txt
```

**预期输出**：

```
> help
  led on|off   控制 LED
  baud <rate>  设置波特率
  help         显示帮助
> led on
[LED] on
> led off
[LED] off
> baud 115200
[BAUD] set to 115200
> unknown_cmd
未知命令: unknown_cmd（输入 help 查看）
共处理 5 行
```

**这个项目用到了本文所有知识点**：

| 知识点 | 在项目里的位置 |
|---|---|
| 指针数组 | `char *argv[MAX_ARGS]` |
| 函数指针 | `cmd_fn_t fn`，`g_cmd_table[i].fn(...)` |
| 函数指针数组 | `g_cmd_table[]` |
| 文件 | `fopen` / `fgets` / `fclose` |
| 字符串处理 | `strtok` / `strcmp` / `atoi` |
| 结构体 | 命令表每一项 |
| 队列（可扩展） | 把文件换成环形缓冲，就是串口版 |

**改成真正的串口版**：把 `while (fgets(...))` 换成"从环形缓冲取出完整行"，其余代码**一行不用改**。这就是**分层设计的好处**——解析逻辑和输入源解耦。

---

# 结语：三条学习路径

## 路径一：想把 C 学透（推荐先走这条）

```
指针四兄弟 → 文件 → 排序 + 随机数 → 顺序表 → 链表 → 栈 → 队列
     ↑
  每天 1 个主题，每个主题手敲一遍代码，用 ASAN 验证
```

**验收标准**：能不看资料手写出

- `qsort` 的比较函数（整数、字符串、结构体三种）
- 顺序表的 `insert` 和 `remove_at`
- 链表的逆置、找中点、判环
- 循环队列的判空判满

## 路径二：想对付 408 数据结构（考试向）

```
线性表（顺序表 + 链表）→ 栈 → 队列 → 串 → 树 → 图 → 查找 → 排序
```

**和上面不同的地方**：

| | 工程向（路径一） | 考试向（路径二） |
|---|---|---|
| 链表 | 能写、能跑 | **纸上能手写**，会算复杂度 |
| 排序 | 会用 `qsort` | **每个算法都要手写**，会分析稳定性 |
| 重点 | 内存管理、边界处理 | **概念辨析、复杂度分析** |
| 树/图 | 用得到才学 | **必考大头** |

**考试向必须额外练**：在纸上写代码（没有 IDE 补全、没有编译器报错），一次写对。

## 路径三：想马上用起来（项目向）

```
直接抄"命令解析器"项目 → 改成串口版 → 烧到 STM32 上 → 用串口助手发命令
```

**最快的正反馈**。但**基础不牢会卡在奇怪的地方**（比如 `strtok` 会修改原字符串，你没意识到就出诡异 bug）。

---

## 最后三条建议

**① 每个数据结构，先写"最笨的版本"，再优化**

顺序表先写固定容量的数组版，跑通了再加扩容；链表先写不带头结点的，再加哨兵。**一次性写"完美版本"，你会在 20 个地方同时出错，且不知道从哪查起。**

**② 用 ASAN 当"第二双眼睛"**

```bash
gcc -fsanitize=address -g -O0 yourfile.c -o test && ./test
```

它会抓：越界读写、use-after-free、重复 free、内存泄漏。**自己肉眼看指针，永远会漏。**

**③ 每个数据结构都要写"边界测试"**

```c
/* 每个函数都测这四个：空、单个、满、非法 */
test_empty();
test_single();
test_full();
test_invalid_index();
```

**90% 的 bug 出在边界**：空链表删节点、满栈 push、下标 -1、`size_t` 减到 0 变成巨大值。

> `for (size_t i = n - 1; i >= 0; i--)` —— 这个循环**永远不会结束**，因为 `size_t` 是无符号的，`0 - 1` 会变成 `SIZE_MAX`。
> **必须写成 `for (size_t i = n; i-- > 0; )` 或改用 `int`。** 这种 bug 编译器不报错，运行时直接死循环或越界。

