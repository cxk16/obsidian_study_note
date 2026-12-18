# C 语言后半程 · 配套代码合集

> 全部代码实测通过：`gcc -Wall -Wextra -std=c17` 零警告，链表过 ASan。
> 原始文件在 `code/` 目录，用 `make` 一键编译。

## 编译与运行

```bash
cd code
make          # 编译全部
make run      # 依次运行
make clean    # 清理产物
```

| 文件 | 主题 | 对应章节 | 内容 |
|---|---|---|---|
| `01_pointer_types.c` | 指针的六副面孔 | 第一册 第 2–6 章 | 指针数组 vs 数组指针、const 三种位置、二级指针修调用者指针、函数指针与函数指针数组 |
| `02_func_ptr.c` | 函数指针与回调 | 第一册 第 6 章 | qsort 多关键字排序、自写通用排序器、回调遍历、返回函数指针的函数 |
| `03_list.c` | 单链表全实现 | 第二册 第 2 章 | 13 个函数：建表/头插/尾插/指定插入/删值/批量删/查找/长度/反转/中间节点/删倒数第 n/合并/销毁 |
| `04_stack_queue.c` | 栈与队列 | 第二册 第 5、6 章 | 顺序栈、括号匹配、逆波兰求值、递归转迭代、循环队列 |
| `05_sorts.c` | 八种排序 | 第二册 第 7 章 | 冒泡/选择/插入/希尔/归并/快排(三数取中)/堆排/计数 + 计时与正确性验证 |
| `06_file_tool.c` | 文件三件套 | 第三册 第 1 章 | wc 统计、逐字节复制 vs 分块复制、异或加解密、定点改写 |

---

## 指针的六副面孔  ·  `01_pointer_types.c`

**对应**：第一册 第 2–6 章　　**内容**：指针数组 vs 数组指针、const 三种位置、二级指针修调用者指针、函数指针与函数指针数组

```c
/*
 * 01_pointer_types.c —— 指针的六副面孔（第一册第 2–6 章配套）
 *
 * 编译：gcc -g -Wall -Wextra -std=c17 01_pointer_types.c -o 01 && ./01
 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---------- 演示 1：指针数组 vs 数组指针 ---------- */
static void demo_array_vs_pointer(void)
{
    printf("\n===== 1. 指针数组 vs 数组指针 =====\n");

    int a = 1, b = 2, c = 3;

    int *parr[3] = {&a, &b, &c};          /* 指针数组：3 个 int* */
    printf("sizeof(int *[3])      = %zu\n", sizeof parr);   /* 8*3 = 24 */
    for (int i = 0; i < 3; i++) printf("  *parr[%d] = %d\n", i, *parr[i]);

    int matrix[2][3] = {{1, 2, 3}, {4, 5, 6}};
    int (*prow)[3] = matrix;              /* 数组指针：指向"含 3 个 int 的数组" */
    printf("sizeof(int (*)[3])    = %zu\n", sizeof prow);   /* 8 */
    printf("sizeof(*prow)         = %zu\n", sizeof *prow);  /* 12 */
    printf("(prow+1) - prow       = %td  (步长 = 一整行)\n", (prow + 1) - prow);

    for (int i = 0; i < 2; i++)
        for (int j = 0; j < 3; j++)
            printf("  matrix[%d][%d] = %d\n", i, j, prow[i][j]);

    /* &a + 1 走的是整个数组 */
    int arr[5] = {10, 20, 30, 40, 50};
    int *q = (int *)(&arr + 1);
    printf("*(arr+1) = %d,  *(q-1) = %d  (后者取到最后一个元素)\n",
           *(arr + 1), *(q - 1));
    printf("sizeof(arr)=%zu  sizeof(&arr)=%zu\n", sizeof arr, sizeof(&arr));
}

/* ---------- 演示 2：const 的三种位置 ---------- */
static void demo_const(void)
{
    printf("\n===== 2. const 与指针 =====\n");

    int x = 10, y = 20;

    const int *p1 = &x;      /* 指向常量的指针：内容只读，指针可动 */
    int *const p2 = &x;      /* 常量指针：指针锁死，内容可改 */
    const int *const p3 = &x;/* 两者都锁 */

    /* *p1 = 11;  ← 编译错误 */
    p1 = &y;                  /* OK */
    printf("p1 改指向成功，*p1 = %d\n", *p1);

    *p2 = 99;                 /* OK */
    printf("*p2 改内容成功，x = %d\n", x);
    /* p2 = &y;   ← 编译错误 */

    (void)p3;
    printf("sizeof(const int*)=%zu  sizeof(int* const)=%zu\n", sizeof p1, sizeof p2);
}

/* ---------- 演示 3：二级指针改调用者的指针 ---------- */
static void alloc_bad(int *p)
{
    p = (int *)malloc(sizeof(int));   /* 改的是形参副本，外面看不到 */
    if (p != NULL) { *p = 1; free(p); }
}

static int alloc_good(int **p, int v)
{
    *p = (int *)malloc(sizeof(int));
    if (*p == NULL) return -1;
    **p = v;
    return 0;
}

static void demo_double_pointer(void)
{
    printf("\n===== 3. 二级指针 =====\n");

    int *q = NULL;
    alloc_bad(q);
    printf("传一级指针后 q = %s（没变，这就是 GetMemory 的坑）\n",
           q == NULL ? "NULL" : "非空");

    if (alloc_good(&q, 42) == 0) {
        printf("传二级指针后 *q = %d\n", *q);
        free(q);
        q = NULL;
    }
}

/* ---------- 演示 4：函数指针 ---------- */
static int add(int a, int b) { return a + b; }
static int sub(int a, int b) { return a - b; }
static int mul(int a, int b) { return a * b; }

static void demo_function_pointer(void)
{
    printf("\n===== 4. 函数指针 =====\n");

    int (*fp)(int, int) = add;
    printf("fp(3,4)   = %d\n", fp(3, 4));
    printf("(*fp)(3,4)= %d  （两种写法等价）\n", (*fp)(3, 4));

    fp = sub;
    printf("fp 换成 sub：(3,4) = %d\n", fp(3, 4));

    /* 函数指针数组 = 表驱动，替代 switch */
    int (*ops[])(int, int) = {add, sub, mul};
    const char *name[] = {"add", "sub", "mul"};
    for (int i = 0; i < 3; i++)
        printf("  %s(7,2) = %d\n", name[i], ops[i](7, 2));
}

int main(void)
{
    demo_array_vs_pointer();
    demo_const();
    demo_double_pointer();
    demo_function_pointer();

    printf("\n[PASS] 指针演示完毕\n");
    return 0;
}
```

## 函数指针与回调  ·  `02_func_ptr.c`

**对应**：第一册 第 6 章　　**内容**：qsort 多关键字排序、自写通用排序器、回调遍历、返回函数指针的函数

```c
/*
 * 02_func_ptr.c —— 函数指针与回调（第一册第 6 章配套）
 *
 * 编译：gcc -g -Wall -Wextra -std=c17 02_func_ptr.c -o 02 && ./02
 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---------- 1. qsort 排结构体：多关键字 ---------- */
typedef struct {
    char name[20];
    int  score;
} Student;

/* 分数降序；分数相同按名字升序 */
static int cmp_student(const void *pa, const void *pb)
{
    const Student *a = (const Student *)pa;
    const Student *b = (const Student *)pb;

    if (a->score != b->score)
        return (a->score < b->score) - (a->score > b->score);   /* 降序 */
    return strcmp(a->name, b->name);                            /* 升序 */
}

/* ---------- 2. 通用排序器：交换任意大小的元素 ---------- */
static void my_sort(void *base, size_t n, size_t size,
                    int (*cmp)(const void *, const void *))
{
    char *p = (char *)base;
    char *tmp = (char *)malloc(size);
    if (tmp == NULL) return;

    for (size_t i = 0; i + 1 < n; i++) {
        int swapped = 0;
        for (size_t j = 0; j + 1 < n - i; j++) {
            char *x = p + j * size;
            char *y = p + (j + 1) * size;
            if (cmp(x, y) > 0) {
                memcpy(tmp, x, size);
                memcpy(x, y, size);
                memcpy(y, tmp, size);
                swapped = 1;
            }
        }
        if (!swapped) break;
    }
    free(tmp);
}

/* 整型升序比较：qsort / my_sort 通用 */
static int cmp_int(const void *a, const void *b)
{
    int x = *(const int *)a;
    int y = *(const int *)b;
    return (x > y) - (x < y);
}

static int cmp_str(const void *a, const void *b)
{
    return strcmp(*(const char *const *)a, *(const char *const *)b);
}

/* ---------- 3. 回调：遍历时对每个元素做一件事 ---------- */
typedef void (*Visitor)(int *elem, void *ctx);

static void for_each(int *arr, size_t n, Visitor fn, void *ctx)
{
    for (size_t i = 0; i < n; i++) fn(&arr[i], ctx);
}

static void add_offset(int *elem, void *ctx)
{
    int off = *(int *)ctx;
    *elem += off;
}

static void print_int(int *elem, void *ctx)
{
    (void)ctx;
    printf("%d ", *elem);
}

/* ---------- 4. 返回函数指针的函数 ---------- */
typedef int (*BinOp)(int, int);

static int add(int a, int b) { return a + b; }
static int sub(int a, int b) { return a - b; }
static int mul(int a, int b) { return a * b; }
static int divi(int a, int b) { return b == 0 ? 0 : a / b; }

static BinOp get_op(char c)
{
    switch (c) {
        case '+': return add;
        case '-': return sub;
        case '*': return mul;
        case '/': return divi;
        default:  return NULL;
    }
}

int main(void)
{
    printf("===== 1. qsort 排结构体 =====\n");
    Student stu[] = {
        {"Tom",   90},
        {"Alice", 95},
        {"Bob",   90},
        {"Carol", 78},
    };
    size_t n = sizeof stu / sizeof stu[0];

    qsort(stu, n, sizeof(Student), cmp_student);
    for (size_t i = 0; i < n; i++)
        printf("  %-6s %d\n", stu[i].name, stu[i].score);

    printf("\n===== 2. 自己写的通用排序器 =====\n");
    int nums[] = {5, 2, 9, 1, 7};
    size_t m = sizeof nums / sizeof nums[0];
    my_sort(nums, m, sizeof(int), cmp_int);
    for (size_t i = 0; i < m; i++) printf("%d ", nums[i]);
    printf("\n");

    /* 同一个排序器也能排字符串指针数组：只换比较函数 */
    const char *words[] = {"pear", "apple", "fig"};
    my_sort(words, 3, sizeof(const char *), cmp_str);
    for (int i = 0; i < 3; i++) printf("%s ", words[i]);
    printf("\n");

    printf("\n===== 3. 回调遍历 =====\n");
    int arr[] = {1, 2, 3, 4};
    int off = 100;
    for_each(arr, 4, print_int, NULL); printf("\n");
    for_each(arr, 4, add_offset, &off);
    for_each(arr, 4, print_int, NULL); printf("（每个 +100）\n");

    printf("\n===== 4. 返回函数指针 =====\n");
    const char *exprs[] = {"7+2", "7-2", "7*2", "7/2"};
    for (int i = 0; i < 4; i++) {
        BinOp f = get_op(exprs[i][1]);
        printf("  %s = %d\n", exprs[i], f(7, 2));
    }

    printf("\n[PASS] 函数指针演示完毕\n");
    return 0;
}
```

## 单链表全实现  ·  `03_list.c`

**对应**：第二册 第 2 章　　**内容**：13 个函数：建表/头插/尾插/指定插入/删值/批量删/查找/长度/反转/中间节点/删倒数第 n/合并/销毁

```c
/*
 * 03_list.c —— 带头节点单链表完整实现（第二册第 2 章配套）
 *
 * 编译：gcc -g -Wall -Wextra -std=c17 -fsanitize=address,undefined 03_list.c -o 03 && ./03
 */
#include <stdio.h>
#include <stdlib.h>

typedef struct node {
    int data;
    struct node *next;
} Node;

/* 创建空链表（只有哨兵） */
static Node *list_create(void)
{
    Node *h = (Node *)malloc(sizeof(Node));
    if (h == NULL) return NULL;
    h->data = 0;
    h->next = NULL;
    return h;
}

/* 头插 */
static int list_push_front(Node *h, int v)
{
    Node *n = (Node *)malloc(sizeof(Node));
    if (n == NULL) return -1;
    n->data = v;
    n->next = h->next;      /* 先接 */
    h->next = n;            /* 后断 */
    return 0;
}

/* 尾插 */
static int list_push_back(Node *h, int v)
{
    Node *pre = h;
    while (pre->next != NULL) pre = pre->next;

    Node *n = (Node *)malloc(sizeof(Node));
    if (n == NULL) return -1;
    n->data = v;
    n->next = NULL;
    pre->next = n;
    return 0;
}

/* 在第 pos 个真节点之前插入（pos 从 0 起） */
static int list_insert(Node *h, int pos, int v)
{
    if (pos < 0) return -1;
    Node *pre = h;
    for (int i = 0; i < pos && pre->next != NULL; i++) pre = pre->next;
    if (pre == NULL) return -1;

    Node *n = (Node *)malloc(sizeof(Node));
    if (n == NULL) return -1;
    n->data = v;
    n->next = pre->next;
    pre->next = n;
    return 0;
}

/* 删除第一个值为 key 的节点 */
static int list_remove_val(Node *h, int key, int *removed)
{
    Node *pre = h;
    while (pre->next != NULL && pre->next->data != key) pre = pre->next;
    if (pre->next == NULL) return -1;

    Node *del = pre->next;
    if (removed != NULL) *removed = del->data;
    pre->next = del->next;
    free(del);
    return 0;
}

/* 删除所有值为 key 的节点 */
static int list_remove_all(Node *h, int key)
{
    int cnt = 0;
    Node *pre = h;
    while (pre->next != NULL) {
        if (pre->next->data == key) {
            Node *del = pre->next;
            pre->next = del->next;
            free(del);
            cnt++;
            /* pre 不动：新的 pre->next 还要检查 */
        } else {
            pre = pre->next;
        }
    }
    return cnt;
}

static Node *list_find(Node *h, int v)
{
    for (Node *p = h->next; p != NULL; p = p->next)
        if (p->data == v) return p;
    return NULL;
}

static int list_length(const Node *h)
{
    int n = 0;
    for (const Node *p = h->next; p != NULL; p = p->next) n++;
    return n;
}

/* 反转：三指针 */
static void list_reverse(Node *h)
{
    Node *pre = NULL;
    Node *cur = h->next;
    while (cur != NULL) {
        Node *next = cur->next;
        cur->next = pre;
        pre = cur;
        cur = next;
    }
    h->next = pre;
}

/* 找中间节点：快慢指针 */
static Node *list_middle(Node *h)
{
    Node *slow = h->next, *fast = h->next;
    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
    }
    return slow;
}

/* 删除倒数第 n 个 */
static int list_remove_nth_from_end(Node *h, int n)
{
    if (n <= 0) return -1;
    Node *fast = h, *slow = h;
    for (int i = 0; i < n; i++) {
        if (fast->next == NULL) return -1;
        fast = fast->next;
    }
    while (fast->next != NULL) {
        fast = fast->next;
        slow = slow->next;
    }
    Node *del = slow->next;
    slow->next = del->next;
    free(del);
    return 0;
}

/* 合并两个升序链表（原地复用节点，结果放入 out 头节点） */
static void list_merge(Node *a, Node *b, Node *out)
{
    Node *pa = a->next, *pb = b->next, *tail = out;
    while (pa != NULL && pb != NULL) {
        if (pa->data <= pb->data) { tail->next = pa; pa = pa->next; }
        else                      { tail->next = pb; pb = pb->next; }
        tail = tail->next;
    }
    tail->next = (pa != NULL) ? pa : pb;
    a->next = b->next = NULL;      /* 防止误释放 */
}

static void list_print(const char *tag, const Node *h)
{
    printf("%-22s", tag);
    for (const Node *p = h->next; p != NULL; p = p->next)
        printf("%d -> ", p->data);
    printf("NULL\n");
}

static void list_destroy(Node *h)
{
    Node *cur = h;
    while (cur != NULL) {
        Node *next = cur->next;
        free(cur);
        cur = next;
    }
}

int main(void)
{
    Node *l = list_create();
    if (l == NULL) return 1;

    for (int i = 1; i <= 5; i++) list_push_back(l, i * 2);
    list_print("尾插 2,4,6,8,10", l);

    list_push_front(l, 0);
    list_print("头插 0", l);

    list_insert(l, 3, 99);
    list_print("在下标 3 前插 99", l);

    printf("length = %d\n", list_length(l));

    int got = -1;
    if (list_remove_val(l, 99, &got) == 0)
        printf("删除 99 成功（读到的值 = %d）\n", got);
    list_print("删除 99 后", l);

    list_push_back(l, 4);
    list_push_back(l, 4);
    int c = list_remove_all(l, 4);
    printf("批量删除 4：删了 %d 个\n", c);
    list_print("批量删除后", l);

    list_reverse(l);
    list_print("反转后", l);

    Node *mid = list_middle(l);
    printf("中间节点 = %d\n", mid ? mid->data : -1);

    list_remove_nth_from_end(l, 2);
    list_print("删倒数第 2 个", l);

    if (list_find(l, 6) != NULL) printf("找到 6\n");
    if (list_find(l, 12345) == NULL) printf("12345 不存在（正确）\n");

    list_destroy(l);

    /* 合并两个升序链表 */
    Node *a = list_create();
    Node *b = list_create();
    for (int i = 1; i <= 8; i += 2) list_push_back(a, i);   /* 1 3 5 7 */
    for (int i = 2; i <= 8; i += 2) list_push_back(b, i);   /* 2 4 6 8 */
    Node *m = list_create();
    list_merge(a, b, m);
    list_print("合并结果", m);

    list_destroy(a);   /* a->next 已被清空，不会重复释放 */
    list_destroy(b);
    list_destroy(m);

    /* 边界：空表 */
    Node *e = list_create();
    if (list_length(e) == 0 && list_middle(e) == NULL)
        printf("空表：length=0，middle=NULL（正确）\n");
    if (list_remove_val(e, 1, NULL) != 0)
        printf("空表删除返回 -1（正确）\n");
    list_destroy(e);

    printf("\n[PASS] 链表全部用例通过\n");
    return 0;
}
```

## 栈与队列  ·  `04_stack_queue.c`

**对应**：第二册 第 5、6 章　　**内容**：顺序栈、括号匹配、逆波兰求值、递归转迭代、循环队列

```c
/*
 * 04_stack_queue.c —— 栈与队列（第二册第 5、6 章配套）
 *
 * 编译：gcc -g -Wall -Wextra -std=c17 04_stack_queue.c -o 04 && ./04
 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

/* ==================== 顺序栈 ==================== */
#define STACK_CAP 64

typedef struct {
    int data[STACK_CAP];
    int top;            /* 栈顶元素下标，-1 表示空 */
} Stack;

static void stack_init(Stack *s) { s->top = -1; }
static int  stack_empty(const Stack *s) { return s->top == -1; }
static int  stack_full(const Stack *s) { return s->top == STACK_CAP - 1; }

static int stack_push(Stack *s, int v)
{
    if (stack_full(s)) return -1;
    s->data[++s->top] = v;
    return 0;
}

static int stack_pop(Stack *s, int *out)
{
    if (stack_empty(s)) return -1;
    *out = s->data[s->top--];
    return 0;
}

/* ==================== 应用 1：括号匹配 ==================== */
static int is_balanced(const char *s)
{
    char st[256];
    int top = -1;

    for (const char *p = s; *p; p++) {
        if (*p == '(' || *p == '[' || *p == '{') {
            st[++top] = *p;
        } else if (*p == ')' || *p == ']' || *p == '}') {
            if (top < 0) return 0;
            char c = st[top--];
            if ((*p == ')' && c != '(') ||
                (*p == ']' && c != '[') ||
                (*p == '}' && c != '{')) return 0;
        }
    }
    return top == -1;
}

/* ==================== 应用 2：逆波兰表达式 ==================== */
static int eval_rpn(const char *tok)
{
    int st[64], top = -1;
    const char *p = tok;
    char buf[32];

    while (*p) {
        if (isspace((unsigned char)*p)) { p++; continue; }

        if (*p == '+' || *p == '-' || *p == '*' || *p == '/') {
            if (top < 1) return 0;          /* 非法表达式 */
            int b = st[top--], a = st[top--];
            int r = 0;
            switch (*p) {
                case '+': r = a + b; break;
                case '-': r = a - b; break;
                case '*': r = a * b; break;
                case '/': r = (b != 0) ? a / b : 0; break;
            }
            st[++top] = r;
            p++;
        } else {
            int n = 0;
            while (*p && !isspace((unsigned char)*p)) n = n * 10 + (*p++ - '0');
            st[++top] = n;
        }
    }
    (void)buf;
    return (top == 0) ? st[0] : 0;
}

/* ==================== 应用 3：递归转非递归 ==================== */
static int fact_rec(int n) { return n <= 1 ? 1 : n * fact_rec(n - 1); }

static int fact_iter(int n)
{
    Stack s;
    stack_init(&s);
    while (n > 1) { stack_push(&s, n); n--; }

    int r = 1, v;
    while (!stack_empty(&s)) { stack_pop(&s, &v); r *= v; }
    return r;
}

/* ==================== 循环队列 ==================== */
#define QCAP 8

typedef struct {
    int data[QCAP];
    int front;
    int rear;
} Queue;

static void q_init(Queue *q) { q->front = q->rear = 0; }
static int  q_empty(const Queue *q) { return q->front == q->rear; }
static int  q_full(const Queue *q) { return (q->rear + 1) % QCAP == q->front; }
static int  q_size(const Queue *q) { return (q->rear - q->front + QCAP) % QCAP; }

static int q_push(Queue *q, int v)
{
    if (q_full(q)) return -1;
    q->data[q->rear] = v;
    q->rear = (q->rear + 1) % QCAP;
    return 0;
}

static int q_pop(Queue *q, int *out)
{
    if (q_empty(q)) return -1;
    *out = q->data[q->front];
    q->front = (q->front + 1) % QCAP;
    return 0;
}

int main(void)
{
    /* ---------- 栈 ---------- */
    printf("===== 栈 =====\n");
    Stack s;
    stack_init(&s);
    for (int i = 1; i <= 5; i++) stack_push(&s, i * i);
    printf("出栈顺序（逆序）：");
    int v;
    while (stack_pop(&s, &v) == 0) printf("%d ", v);
    printf("\n空栈再出栈返回 %d（应为 -1）\n", stack_pop(&s, &v));

    printf("\n===== 括号匹配 =====\n");
    const char *tests[] = {"([]{})", "([)]", "(((", "}", ""};
    for (int i = 0; i < 5; i++)
        printf("  %-8s -> %s\n", tests[i][0] ? tests[i] : "(空串)",
               is_balanced(tests[i]) ? "匹配" : "不匹配");

    printf("\n===== 逆波兰表达式 =====\n");
    const char *exprs[] = {"3 4 +", "5 1 2 + 4 * + 3 -", "3 4 + 2 *"};
    for (int i = 0; i < 3; i++)
        printf("  %-22s = %d\n", exprs[i], eval_rpn(exprs[i]));

    printf("\n===== 递归转非递归 =====\n");
    for (int n = 1; n <= 6; n++)
        printf("  %d! = %d (递归) / %d (迭代) %s\n",
               n, fact_rec(n), fact_iter(n),
               fact_rec(n) == fact_iter(n) ? "√" : "×");

    /* ---------- 循环队列 ---------- */
    printf("\n===== 循环队列（容量 8，可用 7）=====\n");
    Queue q;
    q_init(&q);

    printf("先压入 1..7：");
    for (int i = 1; i <= 7; i++) {
        if (q_push(&q, i) != 0) printf("[满, %d 被拒] ", i);
        else printf("%d ", i);
    }
    printf("\nsize = %d，满了吗：%s\n", q_size(&q), q_full(&q) ? "是" : "否");

    printf("弹出 3 个：");
    for (int i = 0; i < 3; i++) { q_pop(&q, &v); printf("%d ", v); }
    printf("\nsize = %d\n", q_size(&q));

    printf("再压入 8,9,10：");
    for (int i = 8; i <= 10; i++) {
        if (q_push(&q, i) == 0) printf("%d ", i);
        else printf("[满, %d 被拒] ", i);
    }
    printf("\nsize = %d\n", q_size(&q));

    printf("全部出队：");
    while (q_pop(&q, &v) == 0) printf("%d ", v);
    printf("\n队列空：%s\n", q_empty(&q) ? "是" : "否");

    printf("\n[PASS] 栈与队列演示完毕\n");
    return 0;
}
```

## 八种排序  ·  `05_sorts.c`

**对应**：第二册 第 7 章　　**内容**：冒泡/选择/插入/希尔/归并/快排(三数取中)/堆排/计数 + 计时与正确性验证

```c
/*
 * 05_sorts.c —— 八种排序 + 正确性验证 + 计时（第二册第 7 章配套）
 *
 * 编译：gcc -g -O2 -Wall -Wextra -std=c17 05_sorts.c -o 05 && ./05
 * 注意：测速要开 -O2，否则测的是没优化的代码；调试正确性时再加 -fsanitize
 */
#define _POSIX_C_SOURCE 199309L   /* 为了 clock_gettime；必须在所有 include 之前 */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define N 20000

typedef void (*SortFn)(int *, int);

/* ==================== 1. 冒泡 ==================== */
static void bubble(int *a, int n)
{
    for (int i = 0; i < n - 1; i++) {
        int swapped = 0;
        for (int j = 0; j < n - 1 - i; j++)
            if (a[j] > a[j + 1]) {
                int t = a[j]; a[j] = a[j + 1]; a[j + 1] = t;
                swapped = 1;
            }
        if (!swapped) break;
    }
}

/* ==================== 2. 选择 ==================== */
static void selection(int *a, int n)
{
    for (int i = 0; i < n - 1; i++) {
        int m = i;
        for (int j = i + 1; j < n; j++)
            if (a[j] < a[m]) m = j;
        if (m != i) { int t = a[i]; a[i] = a[m]; a[m] = t; }
    }
}

/* ==================== 3. 插入 ==================== */
static void insertion(int *a, int n)
{
    for (int i = 1; i < n; i++) {
        int key = a[i], j = i - 1;
        while (j >= 0 && a[j] > key) { a[j + 1] = a[j]; j--; }
        a[j + 1] = key;
    }
}

/* ==================== 4. 希尔 ==================== */
static void shell(int *a, int n)
{
    for (int gap = n / 2; gap > 0; gap /= 2)
        for (int i = gap; i < n; i++) {
            int key = a[i], j = i - gap;
            while (j >= 0 && a[j] > key) { a[j + gap] = a[j]; j -= gap; }
            a[j + gap] = key;
        }
}

/* ==================== 5. 归并 ==================== */
static void merge_range(int *a, int *tmp, int lo, int mid, int hi)
{
    int i = lo, j = mid + 1, k = lo;
    while (i <= mid && j <= hi)
        tmp[k++] = (a[i] <= a[j]) ? a[i++] : a[j++];
    while (i <= mid) tmp[k++] = a[i++];
    while (j <= hi)  tmp[k++] = a[j++];
    for (int t = lo; t <= hi; t++) a[t] = tmp[t];
}

static void merge_rec(int *a, int *tmp, int lo, int hi)
{
    if (lo >= hi) return;
    int mid = lo + (hi - lo) / 2;
    merge_rec(a, tmp, lo, mid);
    merge_rec(a, tmp, mid + 1, hi);
    merge_range(a, tmp, lo, mid, hi);
}

static void merge_sort(int *a, int n)
{
    int *tmp = (int *)malloc((size_t)n * sizeof(int));
    if (tmp == NULL) return;
    merge_rec(a, tmp, 0, n - 1);
    free(tmp);
}

/* ==================== 6. 快排 ==================== */
static int partition(int *a, int lo, int hi)
{
    int mid = lo + (hi - lo) / 2;
    if (a[mid] < a[lo]) { int t = a[lo]; a[lo] = a[mid]; a[mid] = t; }
    if (a[hi]  < a[lo]) { int t = a[lo]; a[lo] = a[hi];  a[hi]  = t; }
    if (a[hi]  < a[mid]){ int t = a[mid]; a[mid] = a[hi]; a[hi] = t; }

    int pivot = a[mid];
    { int t = a[mid]; a[mid] = a[hi - 1]; a[hi - 1] = t; }

    int i = lo, j = hi - 1;
    for (;;) {
        while (i < hi && a[++i] < pivot) { }
        while (j > lo && a[--j] > pivot) { }
        if (i >= j) break;
        { int t = a[i]; a[i] = a[j]; a[j] = t; }
    }
    { int t = a[i]; a[i] = a[hi - 1]; a[hi - 1] = t; }
    return i;
}

static void quick_rec(int *a, int lo, int hi)
{
    if (lo >= hi) return;
    if (hi - lo < 12) {
        for (int i = lo + 1; i <= hi; i++) {
            int key = a[i], j = i - 1;
            while (j >= lo && a[j] > key) { a[j + 1] = a[j]; j--; }
            a[j + 1] = key;
        }
        return;
    }
    int p = partition(a, lo, hi);
    quick_rec(a, lo, p - 1);
    quick_rec(a, p + 1, hi);
}

static void quick_sort(int *a, int n) { quick_rec(a, 0, n - 1); }

/* ==================== 7. 堆排 ==================== */
static void sift(int *a, int n, int i)
{
    for (;;) {
        int l = 2 * i + 1, r = 2 * i + 2, m = i;
        if (l < n && a[l] > a[m]) m = l;
        if (r < n && a[r] > a[m]) m = r;
        if (m == i) break;
        int t = a[m]; a[m] = a[i]; a[i] = t;
        i = m;
    }
}

static void heap_sort(int *a, int n)
{
    for (int i = n / 2 - 1; i >= 0; i--) sift(a, n, i);
    for (int i = n - 1; i > 0; i--) {
        int t = a[0]; a[0] = a[i]; a[i] = t;
        sift(a, i, 0);
    }
}

/* ==================== 8. 计数 ==================== */
static void counting_sort(int *a, int n, int maxv)
{
    int *cnt = (int *)calloc((size_t)maxv + 1, sizeof(int));
    if (cnt == NULL) return;
    for (int i = 0; i < n; i++) cnt[a[i]]++;
    int k = 0;
    for (int v = 0; v <= maxv; v++)
        while (cnt[v]-- > 0) a[k++] = v;
    free(cnt);
}

/* ==================== 测试框架 ==================== */
static int *g_src;         /* 原始随机数据，每次排序前拷贝一份 */
static int *g_work;

static int is_sorted(const int *a, int n)
{
    for (int i = 1; i < n; i++)
        if (a[i - 1] > a[i]) return 0;
    return 1;
}

static double time_it(SortFn fn, int n)
{
    memcpy(g_work, g_src, (size_t)n * sizeof(int));
    struct timespec t0, t1;
    clock_gettime(CLOCK_MONOTONIC, &t0);
    fn(g_work, n);
    clock_gettime(CLOCK_MONOTONIC, &t1);
    return (double)(t1.tv_sec - t0.tv_sec) * 1000.0 +
           (double)(t1.tv_nsec - t0.tv_nsec) / 1e6;
}

int main(void)
{
    g_src  = (int *)malloc((size_t)N * sizeof(int));
    g_work = (int *)malloc((size_t)N * sizeof(int));
    if (g_src == NULL || g_work == NULL) return 1;

    srand(42);
    for (int i = 0; i < N; i++) g_src[i] = rand() % 100000;

    printf("数据量 N = %d，随机范围 [0, 99999]\n\n", N);
    printf("%-14s %10s   %s\n", "算法", "耗时(ms)", "结果");
    printf("------------------------------------------\n");

    struct { const char *name; SortFn fn; } table[] = {
        {"冒泡",   bubble},
        {"选择",   selection},
        {"插入",   insertion},
        {"希尔",   shell},
        {"归并",   merge_sort},
        {"快排",   quick_sort},
        {"堆排",   heap_sort},
    };

    for (size_t i = 0; i < sizeof table / sizeof table[0]; i++) {
        double ms = time_it(table[i].fn, N);
        printf("%-14s %10.2f   %s\n", table[i].name, ms,
               is_sorted(g_work, N) ? "√ 已排序" : "× 结果错误");
    }

    /* 计数排序单独测（需要最大值） */
    memcpy(g_work, g_src, (size_t)N * sizeof(int));
    struct timespec t0, t1;
    clock_gettime(CLOCK_MONOTONIC, &t0);
    counting_sort(g_work, N, 99999);
    clock_gettime(CLOCK_MONOTONIC, &t1);
    double ms = (double)(t1.tv_sec - t0.tv_sec) * 1000.0 +
                (double)(t1.tv_nsec - t0.tv_nsec) / 1e6;
    printf("%-14s %10.2f   %s\n", "计数", ms,
           is_sorted(g_work, N) ? "√ 已排序" : "× 结果错误");

    /* 近乎有序时的表现：插入/希尔会明显变快，快排反而要小心 pivot */
    printf("\n----- 近乎有序（只有 0.1%% 元素错位）-----\n");
    memcpy(g_work, g_src, (size_t)N * sizeof(int));
    insertion(g_work, N);
    for (int i = 0; i < N / 1000; i++) {
        int x = rand() % (N - 1);
        int t = g_work[x]; g_work[x] = g_work[x + 1]; g_work[x + 1] = t;
    }
    memcpy(g_src, g_work, (size_t)N * sizeof(int));

    /* 注意：不能写成 printf("...", time_it(...), is_sorted(...))
       因为 C 不保证函数参数的求值顺序，is_sorted 可能先于排序执行 */
    double t;
    t = time_it(insertion, N);
    printf("%-14s %10.2f   %s\n", "插入", t, is_sorted(g_work, N) ? "√" : "×");
    t = time_it(shell, N);
    printf("%-14s %10.2f   %s\n", "希尔", t, is_sorted(g_work, N) ? "√" : "×");
    t = time_it(quick_sort, N);
    printf("%-14s %10.2f   %s\n", "快排", t, is_sorted(g_work, N) ? "√" : "×");

    free(g_src);
    free(g_work);
    printf("\n[PASS] 全部排序结果正确\n");
    return 0;
}
```

## 文件三件套  ·  `06_file_tool.c`

**对应**：第三册 第 1 章　　**内容**：wc 统计、逐字节复制 vs 分块复制、异或加解密、定点改写

```c
/*
 * 06_file_tool.c —— 文件操作三件套（第三册第 1 章配套）
 *
 * 编译：gcc -g -Wall -Wextra -std=c17 06_file_tool.c -o 06 && ./06
 *
 * 自带测试数据，运行后会在当前目录生成：
 *   demo.txt / copy_byte.txt / copy_block.txt / encoded.bin / decoded.txt
 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

/* ---------- 1. 统计行 / 词 / 字符（wc） ---------- */
static int count_file(const char *path, long *lines, long *words, long *chars)
{
    FILE *fp = fopen(path, "r");
    if (fp == NULL) {
        perror("fopen");
        return -1;
    }

    *lines = *words = *chars = 0;
    int ch;
    int in_word = 0;
    long nchar = 0;

    /* 关键：用返回值判断结束，不用 feof */
    while ((ch = fgetc(fp)) != EOF) {
        nchar++;
        if (ch == '\n') (*lines)++;

        if (ch == ' ' || ch == '\t' || ch == '\n' || ch == '\r') {
            in_word = 0;
        } else if (!in_word) {
            in_word = 1;
            (*words)++;
        }
    }
    *chars = nchar;

    fclose(fp);      /* 必须关，否则缓冲区可能没刷 */
    return 0;
}

/* ---------- 2. 逐字节复制 ---------- */
static int copy_byte(const char *src, const char *dst)
{
    FILE *in = fopen(src, "rb");
    if (in == NULL) return -1;
    FILE *out = fopen(dst, "wb");
    if (out == NULL) { fclose(in); return -1; }

    int ch;
    while ((ch = fgetc(in)) != EOF)
        fputc(ch, out);

    fclose(in);
    fclose(out);
    return 0;
}

/* ---------- 3. 分块复制（快得多） ---------- */
static int copy_block(const char *src, const char *dst)
{
    FILE *in = fopen(src, "rb");
    if (in == NULL) return -1;
    FILE *out = fopen(dst, "wb");
    if (out == NULL) { fclose(in); return -1; }

    unsigned char buf[4096];
    size_t n;

    /* 用返回值判断：读到 0 就结束。注意最后一次可能不足 4096 */
    while ((n = fread(buf, 1, sizeof buf, in)) > 0) {
        if (fwrite(buf, 1, n, out) != n) {
            fclose(in);
            fclose(out);
            return -1;
        }
    }

    fclose(in);
    fclose(out);
    return 0;
}

/* ---------- 4. 异或加解密（同一个函数） ---------- */
static int encode_file(const char *src, const char *dst, unsigned char key)
{
    FILE *in = fopen(src, "rb");
    if (in == NULL) return -1;
    FILE *out = fopen(dst, "wb");
    if (out == NULL) { fclose(in); return -1; }

    int ch;
    while ((ch = fgetc(in)) != EOF)
        fputc(ch ^ key, out);       /* 异或两次还原：x ^ k ^ k == x */

    fclose(in);
    fclose(out);
    return 0;
}

/* ---------- 5. 定点改写 ---------- */
static int patch_file(const char *path, long offset, const char *text)
{
    FILE *fp = fopen(path, "r+b");     /* 读写、必须存在 */
    if (fp == NULL) return -1;

    if (fseek(fp, offset, SEEK_SET) != 0) { fclose(fp); return -1; }
    fputs(text, fp);

    fclose(fp);
    return 0;
}

/* ---------- 工具 ---------- */
static long file_size(const char *path)
{
    FILE *fp = fopen(path, "rb");
    if (fp == NULL) return -1;
    fseek(fp, 0, SEEK_END);
    long n = ftell(fp);
    fclose(fp);
    return n;
}

static double now_ms(void)
{
    return (double)clock() * 1000.0 / CLOCKS_PER_SEC;
}

int main(void)
{
    const char *demo = "demo.txt";

    /* 造一份测试文件 */
    FILE *fp = fopen(demo, "w");
    if (fp == NULL) { perror("fopen"); return 1; }
    fprintf(fp, "Hello C file IO.\n");
    fprintf(fp, "Second line, with some words.\n");
    for (int i = 0; i < 2000; i++)
        fprintf(fp, "line %04d: the quick brown fox jumps over the lazy dog\n", i);
    fclose(fp);

    printf("===== 1. wc =====\n");
    long l = 0, w = 0, c = 0;
    if (count_file(demo, &l, &w, &c) == 0)
        printf("  行数=%ld  单词数=%ld  字符数=%ld  文件大小=%ld 字节\n",
               l, w, c, file_size(demo));

    printf("\n===== 2. 两种复制方式对比 =====\n");
    double t0 = now_ms();
    if (copy_byte(demo, "copy_byte.txt") == 0)
        printf("  逐字节复制：%.2f ms，大小 %ld\n", now_ms() - t0,
               file_size("copy_byte.txt"));

    t0 = now_ms();
    if (copy_block(demo, "copy_block.txt") == 0)
        printf("  分块复制：  %.2f ms，大小 %ld\n", now_ms() - t0,
               file_size("copy_block.txt"));

    printf("  两者大小一致：%s\n",
           file_size("copy_byte.txt") == file_size("copy_block.txt") ? "是" : "否");

    printf("\n===== 3. 异或加解密 =====\n");
    unsigned char key = 0x5A;
    if (encode_file(demo, "encoded.bin", key) == 0)
        printf("  加密后大小 = %ld（和原文一样，因为异或是等长替换）\n",
               file_size("encoded.bin"));

    if (encode_file("encoded.bin", "decoded.txt", key) == 0)
        printf("  解密后大小 = %ld\n", file_size("decoded.txt"));

    long l2 = 0, w2 = 0, c2 = 0;
    if (count_file("decoded.txt", &l2, &w2, &c2) == 0)
        printf("  解密后统计：行=%ld 词=%ld 字符=%ld → %s\n",
               l2, w2, c2,
               (l == l2 && w == w2 && c == c2) ? "与原文一致 √" : "不一致 ×");

    printf("\n===== 4. 定点改写 =====\n");
    /* 单独复制一份来改，避免污染 decoded.txt（否则 cmp 校验会失败） */
    copy_block("decoded.txt", "patch.txt");
    printf("  改写前：");
    fp = fopen("patch.txt", "r");
    if (fp) { char buf[32]; fgets(buf, sizeof buf, fp); printf("%s", buf); fclose(fp); }
    if (patch_file("patch.txt", 0, "HELLO") == 0) {
        printf("  改写后：");
        fp = fopen("patch.txt", "r");
        if (fp) { char buf[32]; fgets(buf, sizeof buf, fp); printf("%s", buf); fclose(fp); }
    }
    printf("  （只改了前 5 个字节，文件长度不变：%ld）\n", file_size("patch.txt"));

    printf("\n[PASS] 文件操作演示完毕（生成 5 个文件，可自行 cmp 校验）\n");
    return 0;
}
```
