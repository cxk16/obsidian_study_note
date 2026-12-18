---
title: JavaScript：语言核心
chapter: 3
tags: [前端, JavaScript, 异步]
预计学时: 5h
难度: ★★★☆☆
前置: "[[02-CSS：布局与样式]]"
延伸: "[[04-JavaScript：DOM 与浏览器]]"
---

# 03 · JavaScript：语言核心

> [!abstract] 本章你会得到什么
> - 写一个 100 行的"学习任务管理"纯逻辑模块，能增删改查、算统计、导出 JSON——不碰 DOM，第 04 章直接接上界面。
> - 看到 `map/filter/reduce` 能立刻翻译成等价的 `for` 循环，反过来也行，从此不再靠猜。
> - 说清 `1 4 3 2` 这种输出顺序是怎么来的（事件循环 + 微任务），并能用 `async/await` 写出串行和并行两种请求。
> - 用闭包写出私有计数器，并知道为什么 `for` 循环里绑事件会全部打印同一个值。

## 0. 先破一个误区

你有 C 的基础，这既是优势也是最大的坑。优势：变量、循环、函数、作用域这些概念你不用重新学。坑：**你会下意识用 C 的规则预测 JS 的行为**，然后被结果打脸。

三个必须提前纠正的 C 思维：

1. **"变量有类型"** → JS 的变量没有类型，**值才有类型**。`let x = 1; x = "一";` 完全合法。你在 C 里写 `int x = "一"` 直接编译不过，JS 里它在运行时才炸，甚至不炸。
2. **"函数就是个代码块地址"** → JS 里函数是**一等公民（first-class function）**：能赋给变量、能当参数传、能当返回值。这直接生出闭包、回调、`map(fn)`、Vue 的 hooks 一整套东西。你在 C 里传函数指针能做到，但语法成本高得多。
3. **"单线程 = 不能并发"** → JS 主线程确实只有一个，但它靠**事件循环（event loop）**把"等待"这件事交出去（网络、定时器、文件在浏览器/Node 的别的线程里做），所以页面不会卡死，同时 10 个请求也不冲突。这是"单线程 + 异步非阻塞"，不是"单线程 = 一次只能干一件事"。

## 1. JS 是什么、跑在哪、和 C 最大的差异

JavaScript（ECMAScript 是它的语言标准，JS 是标准 + 宿主环境提供的 API）是一门动态类型、解释执行（现代引擎会 JIT 编译）、单线程的解释型语言。

- **跑在浏览器里**：能操作 DOM（第 04 章）、发 `fetch` 请求、用 `localStorage`。
- **跑在 Node.js 里**：能读文件、开 HTTP 服务、跑脚本。`node app.js` 就行。
- **同一门语言，两套 API**：`console.log` 都有，`document` 只有浏览器有，`fs` 只有 Node 有。这个区分能解释你 90% 的"这段代码复制过来就报错"。

和 C 的核心差异，记住这张表就够了：

| 维度 | C | JavaScript |
|---|---|---|
| 类型 | 静态、强类型，编译期检查 | 动态、弱类型，运行时才检查 |
| 变量声明 | 必须先声明类型 | `let`/`const`，不写类型 |
| 内存 | `malloc`/`free` 手动管 | 垃圾回收（GC）自动管，不用 `free` |
| 函数 | 函数指针 | 一等公民：可传可返回可闭包 |
| 并发 | 多线程 + 锁 | 单线程 + 事件循环，没有锁 |
| 数值 | `int`/`float`/`double` 分开 | 只有一种 `number`（IEEE 754 双精度浮点） |
| 报错时机 | 编译期 | 运行时（跑到了才炸） |

最后一行最影响你调试习惯：C 的 bug 编译期就露头，JS 的 bug 可能只在某个分支才出现，所以**测试和 `console.log` 在 JS 里是主力工具**，不是"偷懒"。

> [!note] 环境
> 本章所有代码都能在两种地方跑：① 浏览器 F12 → Console 直接粘贴；② 存成 `demo.js` 后 `node demo.js`。带 `import/export` 的模块代码需要 `.mjs` 后缀或 `package.json` 里 `"type": "module"`，第 06 章会讲工程化配置。

## 2. 变量：var / let / const，以及 TDZ

```js
// var-basic.js
var a = 1;      // 老写法，函数作用域，有变量提升
let b = 2;      // ES2015+，块级作用域，可重新赋值
const c = 3;    // 块级作用域，不能重新赋值（但对象内容可以改）

// 块级作用域：花括号就是一个作用域
{
  let inner = "只在块里";
  console.log(inner);  // 只在块里
}
// console.log(inner); // ReferenceError: inner is not defined

// const 的"不能改"指的是绑定不能改，不是内容不能改
const task = { title: "写第 3 章" };
task.title = "改成第 4 章";   // 合法
// task = {};                 // TypeError: Assignment to constant variable

// 冻结内容才能真禁止修改
const frozen = Object.freeze({ title: "只读" });
frozen.title = "改不动";       // 严格模式下抛错，非严格模式静默失败
```

**结论**：默认用 `const`，需要重新赋值才用 `let`，`var` 一律不用。理由不是"新语法更潮"，是 `var` 是函数作用域，会穿透 `if`/`for` 的花括号，引发第 10 节那个"循环里绑事件全部打印同一个值"的经典 bug。

**TDZ（temporal dead zone，暂时性死区）**一句话：`let`/`const` 声明的变量在"进入作用域"到"声明那一行执行完"之间，存在但**不能访问**，碰了就 `ReferenceError`。而 `var` 在同样阶段是 `undefined`。

```js
// tdz.js
console.log(x);  // undefined —— var 提升，只提升声明不提升赋值
var x = 1;

console.log(y);  // ReferenceError —— let 在 TDZ 里
let y = 1;
```

这个差别在第 3 章的自测题里会再考一遍，因为它是"输出预测题"最爱的素材。

## 3. 数据类型：7 种原始类型 + Object

```js
// types.js
// 7 种原始类型（primitive）：不可变、按值比较
typeof 1;              // "number"     注意：整数和小数都是 number
typeof "hi";           // "string"
typeof true;           // "boolean"
typeof undefined;      // "undefined"  声明了没赋值
typeof 123n;           // "bigint"     大整数，1n + 2n = 3n，不能和 number 混算
typeof Symbol("id");   // "symbol"     唯一标识，做对象私有键
typeof null;           // "object"     ← 历史 bug，记住就完了

// 1 种引用类型：Object（含 Array / Function / Date / Map / RegExp...）
typeof {};             // "object"
typeof [];             // "object"     ← 数组也是 object，用 Array.isArray([]) 判断
typeof function () {}; // "function"   函数特殊对待，虽然它是对象
```

三条必须记牢的：

1. **`typeof null === "object"`** 是 1995 年实现时的 bug，为了兼容永远不改。判断 null 只能用 `x === null`。
2. **`typeof [] === "object"`**，区分数组用 `Array.isArray(x)`。
3. **`number` 只有一种**，没有 `int`/`float` 之分。所以 `1 === 1.0` 为 true，而 `0.1 + 0.2` 不等于 `0.3`（第 15 节）。

原始类型和引用类型的差别等价于 C 的"值传递 vs 指针传递"：

```js
// copy.js
let a = 1, b = a;  b = 2;   console.log(a);       // 1    值复制，互不影响
let o1 = { n: 1 }, o2 = o1; o2.n = 2; console.log(o1.n); // 2  引用复制，同一块内存
```

## 4. 类型转换与 `==` vs `===`

```js
// convert.js
// 显式转换（推荐）
Number("42");      // 42
Number("42px");    // NaN   有一个非数字字符就整个是 NaN
parseInt("42px");  // 42    从头解析到不能解析为止
Number("");        // 0     注意这个坑
String(42);        // "42"
Boolean("");       // false

// 隐式转换（危险）
"5" + 1;    // "51"    + 号只要有一边是字符串就拼接
"5" - 1;    // 4       - 号强制转数字
"5" * "2";  // 10
1 + true;   // 2       true → 1
[] + {};    // "[object Object]"

// 宽松相等 == 会做类型转换，规则多到没人记得全
0 == "";        // true
0 == "0";       // true
"" == false;    // true
null == undefined; // true
null == 0;      // false    ← 这条最反直觉

// 严格相等 ===：类型不同直接 false，不做任何转换
0 === "";       // false
0 === "0";      // false
null === undefined; // false
```

**结论：永远用 `===` 和 `!==`，把 `==` 当不存在。** 唯一例外是 `x == null` 这个惯用法，能同时判掉 `null` 和 `undefined`——但现在有 `??` 和 `?.`，连这个例外都可以不要。

## 5. 真值与假值：只有六个假值

JS 里任何值放进 `if` 都会被转成布尔。**只有六个值转成 `false`**，其余全是 `true`：

```text
false
0        （以及 -0、0n）
""       （空字符串，注意 " " 和 "0" 都是真值）
null
undefined
NaN
```

由此派生几个反直觉结论，写代码时天天遇到：

```js
// truthy.js
if ("0") console.log("空字符串以外的字符串都是真值");   // 会打印
if ([]) console.log("空数组是真值");                    // 会打印！
if ({}) console.log("空对象也是真值");                   // 会打印！
if (0) {} else console.log("0 是假值");                  // 会打印

// 所以"数组空了没"不能这么判
const list = [];
if (!list) { /* 永远进不来 */ }
if (list.length === 0) { /* 正确 */ }
```

这个表直接决定 `||`、`??`、`?:` 的行为，第 6 节马上用到。

## 6. `??`、`?.` 和模板字符串

```js
// modern.js
const conf = { port: 0, host: null, debug: undefined };

// || 会把 0、""、false 也当成"没有值"，一律替换 —— 配 0 端口时出事
conf.port || 8080;          // 8080  ← 错！用户明确要 0

// ?? 只在 null / undefined 时替换，0 和 "" 保留
conf.port ?? 8080;          // 0     ← 对
conf.host ?? "localhost";   // "localhost"
conf.debug ?? false;        // false

// ?. 可选链：中途是 null/undefined 就整体返回 undefined，不报错
const user = { profile: { name: "张明" } };
user.profile.name;            // "张明"
user.settings.theme;          // TypeError: Cannot read properties of undefined
user.settings?.theme;         // undefined  ← 安全
user.getName?.();             // undefined  ← 方法不存在也不炸，存在就调用

// ?. 只防"前面的不存在"，不防"结果是 undefined 再往下用"
// user.settings?.theme.value  // 仍然 TypeError

// 模板字符串：反引号，${} 里可以放任意表达式
const n = 3;
const msg = `共 ${n} 个任务，还剩 ${n - 1} 个未完成`;
const multi = `第一行
第二行`;   // 反引号里的换行是真的换行，不用 \n
```

`??` 和 `||` 的区别是面试高频题，一句话：**`||` 看"假值"，`??` 看"是不是 null/undefined"**。配置项、分页参数、分数统计这类 0 有意义的地方，必须用 `??`。

## 7. 数组：map / filter / reduce 三件套

```js
// array-basic.js
const arr = [3, 1, 4, 1, 5];

arr.push(9);        // 末尾加，返回新长度    [3,1,4,1,5,9]  ← 原地改
arr.pop();          // 末尾删，返回被删的值   [3,1,4,1,5]
arr.unshift(0);     // 头部加                [0,3,1,4,1,5]
arr.shift();        // 头部删                [3,1,4,1,5]

arr.slice(1, 3);    // [1,4]     截取，不改原数组（含头不含尾）
arr.splice(1, 2);   // 返回被删的 [1,4]，原数组变 [3,1,5]  ← 原地改，名字只差一个字母

arr.indexOf(5);     // 4
arr.includes(4);    // true
[...arr].sort((a, b) => a - b);  // 升序，必须给比较函数！默认按字符串排 → [1,10,2]
arr.join("-");      // "3-1-4-1-5"
```

`slice` 和 `splice` 的区别是新手第一大坑：**slice 不改原数组，splice 改**。`sort` 默认按字符串比较，所以 `[10, 2, 1].sort()` 得到 `[1, 10, 2]`——必须自己传 `(a, b) => a - b`。`sort` 也会原地改，不想改就先用 `[...arr]` 拷一份。

### 7.1 map：一对一变形

```js
// map.js
const scores = [88, 92, 79, 95];

// 用 for
const withBonusFor = [];
for (let i = 0; i < scores.length; i++) {
  withBonusFor.push(scores[i] + 5);
}

// 用 map
const withBonusMap = scores.map((s) => s + 5);   // [93, 97, 84, 100]

console.log(withBonusFor, withBonusMap);  // 一样
```

`map` 的意思：**长度不变，每个元素换一个**。回调收到 `(元素, 索引, 原数组)`。它返回**新数组**，不改原数组。

### 7.2 filter：按条件筛

```js
// filter.js
// 用 for
const passFor = [];
for (const s of scores) {
  if (s >= 90) passFor.push(s);
}

// 用 filter
const passFilter = scores.filter((s) => s >= 90);   // [92, 95]
```

`filter` 的回调返回真值就留、假值就丢。长度可变，元素本身不变。

### 7.3 reduce：把数组压成一个值

这是三件套里唯一需要想一下的。`reduce(回调, 初始值)`，回调签名 `(累计值 acc, 当前元素 cur, 索引, 数组)`，返回的 `acc` 传给下一轮。

```js
// reduce.js
// 用 for 求和
let sumFor = 0;
for (const s of scores) sumFor += s;

// 用 reduce
const sumReduce = scores.reduce((acc, s) => acc + s, 0);   // 354

// 求平均
const avg = scores.reduce((acc, s) => acc + s, 0) / scores.length;  // 88.5

// 求最大值（不用 Math.max(...arr)，数组大时会爆栈）
const max = scores.reduce((acc, s) => (s > acc ? s : acc), scores[0]);

// 按条件分组：统计及格/不及格人数
const stat = scores.reduce(
  (acc, s) => {
    s >= 90 ? acc.excellent.push(s) : acc.normal.push(s);
    return acc;
  },
  { excellent: [], normal: [] }
);
console.log(stat);   // { excellent: [92,95], normal: [88,79] }

// 统计词频：最典型的 reduce 用法
const words = ["vue", "js", "vue", "css", "js", "vue"];
const freq = words.reduce((acc, w) => {
  acc[w] = (acc[w] ?? 0) + 1;   // ?? 而不是 ||，虽然这里都是正数
  return acc;
}, {});
console.log(freq);   // { vue: 3, js: 2, css: 1 }
```

**必须传初始值**。不传的话第一轮 `acc` 是数组第一个元素、从第二个开始遍历；空数组不传初始值直接抛 `TypeError`。养成"永远传 `0` / `{}` / `[]`"的习惯。

### 7.4 剩下的四个：find / some / every / sort

```js
// find.js
const tasks = [
  { id: 1, title: "写 HTML", done: true },
  { id: 2, title: "写 CSS", done: false },
  { id: 3, title: "写 JS", done: false },
];

tasks.find((t) => t.id === 2);           // { id:2, ... }  找到第一个就返回，找不到 undefined
tasks.findIndex((t) => t.id === 2);      // 1
tasks.some((t) => t.done);               // true   只要有一个满足
tasks.every((t) => t.done);              // false  全部满足才 true
tasks.filter((t) => !t.done).length;     // 2      统计未完成数量

// 按某字段排序（不改原数组）
const byId = [...tasks].sort((a, b) => b.id - a.id);   // 降序
```

`some` / `every` 都有短路：`some` 找到第一个 true 就停，`every` 找到第一个 false 就停。所以它们比 `filter(...).length > 0` 高效——后者会把整个数组走完还建一个新数组。

> [!warning] 链式调用别写太长
> `arr.filter().map().reduce()` 这种链很爽，但三层以上基本没人能一眼读懂，还每次遍历都建一个新数组。超过三层就拆成中间变量并起名，可读性比"短"重要。

## 8. 对象：字面量、解构、展开

```js
// object.js
// 字面量 + 简写
const title = "写第 3 章";
const task = {
  id: 1,
  title,                    // 属性名和变量名相同时可简写，等价 title: title
  done: false,
  tags: ["js"],
  toggle() {                // 方法简写，等价 toggle: function () {}
    this.done = !this.done;
  },
};

// 两种访问方式
task.title;        // 点：属性名是固定的
task["title"];     // 方括号：属性名可以是变量
const key = "done";
task[key];         // false

// 增删
task.priority = 1;
delete task.priority;

// 解构（destructuring）：一次取出多个，改名用冒号，默认值用等号
const { id, title: name, priority = 0 } = task;
const [first, second = "默认"] = task.tags;

// 嵌套解构
const res = { data: { list: [1, 2] }, code: 0 };
const { data: { list }, code } = res;

// 函数参数直接解构（Vue 的 props 里天天见）
function render({ title, done = false }) {
  return `${title} - ${done ? "已完成" : "未完成"}`;
}
render(task);
```

**展开运算符（spread）`...`** 做的是**浅拷贝（shallow copy）**：

```js
// spread.js
const base = { id: 1, title: "原任务", meta: { owner: "张明" } };

const copy = { ...base, done: true };   // 浅拷贝 + 覆盖/新增属性
const shallow = { ...base };

shallow.meta.owner = "李四";
console.log(base.meta.owner);   // "李四"  ← 坑！嵌套对象还是同一块内存

// 真深拷贝：结构化克隆（现代浏览器 + Node 17+ 都有）
const deep = structuredClone(base);
deep.meta.owner = "王五";
console.log(base.meta.owner);   // "李四"  没被影响

// 数组也同理
const a1 = [1, 2];
const a2 = [...a1, 3];          // [1,2,3] 新数组
const a3 = [...a1, ...a2];      // 合并

// 展开还能把类数组/可迭代对象转成真数组
[...document.querySelectorAll("li")];   // 第 04 章会用到
```

浅拷贝的坑在第 05 章 Vue 的响应式里会变成真 bug：你以为改的是副本，实际改的是共享的嵌套对象。现在记住一句话：**`...` 只复制第一层，嵌套对象复制的是引用**。

## 9. 函数：声明、表达式、箭头函数与 this

```js
// function.js
// 函数声明：会被提升，可以在定义之前调用
function add(a, b) { return a + b; }

// 函数表达式：赋给变量，不提升（TDZ 规则同上）
const sub = function (a, b) { return a - b; };

// 箭头函数：更短，没有自己的 this / arguments
const mul = (a, b) => a * b;
const double = (x) => x * 2;      // 只有一个参数可省括号
const obj = () => ({ ok: true }); // 返回对象字面量要包一层小括号，否则 {} 被当函数体

// 默认参数：不传或传 undefined 时生效（传 null 不生效）
function greet(name = "同学", greeting = `你好，${name}`) {
  return greeting;
}
greet();            // "你好，同学"
greet(null);        // "你好，null"

// 剩余参数：必须是最后一个，收集成真数组
function sum(...nums) {
  return nums.reduce((acc, n) => acc + n, 0);
}
sum(1, 2, 3);       // 6

// 参数是按值传递；传对象时"值"就是引用
function change(o) { o.n = 99; }
const obj2 = { n: 1 };
change(obj2);
console.log(obj2.n);   // 99
```

**箭头函数和 `this`** 是最容易错的一处，规则只有一句：**箭头函数没有自己的 `this`，它用外层作用域的 `this`**（词法作用域）。普通函数的 `this` 取决于"怎么被调用"。

```js
// this.js
const counter = {
  count: 0,

  // 普通函数：this 指向调用者（counter），所以能用
  inc() { this.count++; },

  // 错误写法：setTimeout 的回调用普通函数，this 变成 window/undefined
  incLaterWrong() {
    setTimeout(function () {
      this.count++;          // this 不是 counter
    }, 100);
  },

  // 正确写法：箭头函数继承 incLater 的 this，也就是 counter
  incLaterRight() {
    setTimeout(() => {
      this.count++;          // 正确
    }, 100);
  },
};

counter.incLaterRight();
```

记忆口诀：**要 `this` 就用普通函数（对象方法），不需要 `this` 就用箭头函数（回调、数组方法）**。`map(x => x * 2)`、`addEventListener("click", () => {...})` 这类回调基本都写箭头。

## 10. 作用域链与闭包

**作用域链（scope chain）**：函数在**定义时**就确定了能访问哪些变量的链条——自己 → 外层函数 → 更外层 → 全局。注意是"定义时"不是"调用时"，这叫**词法作用域**。

**闭包（closure）**：函数引用了外层函数的变量，并且活得比外层函数还久，那些变量就被"关"在函数里不释放。听起来抽象，看例子就懂。

```js
// closure.js
// 例 1：私有计数器 —— 外部无法直接改 count，只能通过方法
function createCounter() {
  let count = 0;                  // 外部访问不到
  return {
    inc() { count++; return count; },
    dec() { count--; return count; },
    get value() { return count; },  // getter，用 c.value 读
  };
}

const c1 = createCounter();
c1.inc();       // 1
c1.inc();       // 2
console.log(c1.value);   // 2
console.log(c1.count);   // undefined —— 真的访问不到

const c2 = createCounter();   // 每次调用都造一份新的 count，实例间互不影响
c2.inc();       // 1

// 例 2：闭包的实用形态 —— 缓存
function memoize(fn) {
  const cache = new Map();      // 被闭包保住
  return function (n) {
    if (cache.has(n)) return cache.get(n);
    const r = fn(n);
    cache.set(n, r);
    return r;
  };
}
const slowSquare = (n) => n * n;
const fastSquare = memoize(slowSquare);
fastSquare(9);   // 81，第二次直接命中缓存
```

### 10.1 循环里绑事件：为什么全是最后一个

这是闭包和 `var` 作用域联手造的经典 bug：

```js
// loop-closure.js
// 错误版：var 是函数作用域，三个回调共用一个 i，循环结束时 i = 3
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log("var:", i), 0);
}
// 输出：var: 3   var: 3   var: 3

// 正确版一：let 每次迭代都造一个新的绑定
for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log("let:", j), 0);
}
// 输出：let: 0   let: 1   let: 2

// 正确版二：用 IIFE 手动造一层作用域（老代码里长这样）
for (var k = 0; k < 3; k++) {
  (function (n) {
    setTimeout(() => console.log("iife:", n), 0);
  })(k);
}
```

看懂这个例子，你就同时懂了闭包、`var`/`let` 的区别、`setTimeout` 的回调延迟执行。**答案的关键是：回调执行时循环早就跑完了**，能拿到什么值取决于变量被谁共享。

## 11. 原型与 class：够看懂一层就行

JS 没有"类"这个概念的原生实现，它的对象继承靠**原型链（prototype chain）**：每个对象有一个内部链接指向另一个对象（原型），找不到的属性就往原型上找，再找不到就 `undefined`。

```js
// prototype.js
// 构造函数（老写法）
function Task(title) {
  this.title = title;          // 每个实例各自一份
}
Task.prototype.done = function () {   // 挂在原型上，所有实例共享一份
  this.title = `[已完成] ${this.title}`;
};

const t = new Task("写代码");
t.done();

// class 只是原型的语法糖（ES2015+，推荐）
class Task2 {
  #count = 0;                  // 私有字段（# 开头），外部访问直接报错
  constructor(title) {
    this.title = title;
  }
  finish() {                   // 方法定义在 Task2.prototype 上
    this.#count++;
    return this;
  }
  static create(title) {       // 静态方法挂在类上，不用 new
    return new Task2(title);
  }
  get summary() {
    return `${this.title}（完成 ${this.#count} 次）`;
  }
}

const t2 = Task2.create("写第 3 章");
t2.finish().finish();          // 链式调用：return this
console.log(t2.summary);       // 写第 3 章（完成 2 次）
```

你读 Vue 3 源码时会遇到的三样东西，其实就是这些：`Object.create(null)` 造无原型对象、`instanceof` 沿原型链判断、`xxx.prototype.yyy` 挂方法。**`new` 干四件事**：建一个空对象 → 把它的原型指向 `构造函数.prototype` → 用它当 `this` 执行构造函数 → 构造函数没返回对象就返回这个新对象。这就是全部，不需要更深。

## 12. 异步：回调 → Promise → async/await

### 12.1 为什么需要异步

```js
// sync-async.js
// 同步：一行一行执行，上一行没完下一行等着（C 的默认行为）
console.log("A");
console.log("B");   // A B 顺序确定

// 异步：交给别人干，先往下走，干完了再回调
console.log("开始");
setTimeout(() => console.log("2 秒后"), 2000);
console.log("结束");
// 输出：开始 → 结束 → 2 秒后
```

如果是 C，你想"等 2 秒"，`sleep(2)` 就把整个线程挂住了。浏览器里主线程挂住 = 页面卡死不能点，所以 JS 的 I/O 一律异步。

### 12.2 回调地狱

```js
// callback-hell.js
// 三级依赖：先拿用户，再拿订单，再拿订单详情
getUser(1, (err, user) => {
  if (err) return handle(err);
  getOrders(user.id, (err, orders) => {
    if (err) return handle(err);
    getOrderDetail(orders[0].id, (err, detail) => {
      if (err) return handle(err);
      console.log(detail);   // 三层缩进 + 三份重复的错误处理
    });
  });
});
```

问题不是"丑"，是**错误处理分散、无法组合、无法用 `try/catch` 统一捕获**。

### 12.3 Promise：把"将来会有值"变成对象

```js
// promise.js
// 三种状态：pending（等）→ fulfilled（成功）/ rejected（失败），一旦定局就不可变
const p = new Promise((resolve, reject) => {
  setTimeout(() => resolve(42), 100);   // 成功调 resolve，失败调 reject
});

p.then((v) => {
  console.log("拿到", v);      // 拿到 42
  return v + 1;                // 返回值会传给下一个 then
})
  .then((v) => console.log("链式", v))   // 链式 43
  .catch((e) => console.error("出错", e))
  .finally(() => console.log("不管成败都执行"));

// 并行三个请求：Promise.all 全部成功才成功，有一个失败就整体失败
const all = Promise.all([fetch("/a"), fetch("/b"), fetch("/c")]);
// 想"不管成败都要结果"（比如批量上传报告）：allSettled
const settled = Promise.allSettled([fetch("/a"), fetch("/b")]);
// 只要最快的那个：race（超时控制常用）
```

`fetch` 返回的就是 Promise，所以 `fetch(url).then(r => r.json()).then(data => ...)` 是标准写法（第 04 章会用）。

### 12.4 async/await：让异步代码看起来像同步

```js
// async-await.js
// 串行：第二步依赖第一步的结果，只能一个一个等
async function getUserOrders(id) {
  try {
    const userRes = await fetch(`/api/users/${id}`);   // await 等这一步真的完成
    if (!userRes.ok) throw new Error(`HTTP ${userRes.status}`);
    const user = await userRes.json();
    const orderRes = await fetch(`/api/orders?uid=${user.id}`);
    return await orderRes.json();
  } catch (e) {
    console.error("请求失败：", e.message);
    return [];                // 兜底，别让调用方拿到 undefined
  } finally {
    console.log("请求流程结束");
  }
}

// 并行：两个请求互不依赖，必须同时发，否则时间翻倍
async function getDashboard() {
  const [user, stats] = await Promise.all([fetch("/api/user"), fetch("/api/stats")]);
  return { user, stats };
}

// 错误写法：串行等待互不依赖的请求
async function slow() {
  const a = await fetch("/api/user");    // 等完
  const b = await fetch("/api/stats");   // 才发第二个 → 总耗时 = 两者相加
  return [a, b];
}
```

`async` 函数**永远返回 Promise**；`await` 只能用在 `async` 函数里（模块顶层也行）。`try/catch` 只能捕获 `await` 的拒绝，捕获不到"没 await 的 Promise"的错——这是新手最常见的漏网之鱼。

### 12.5 事件循环：宏任务与微任务

```js
// event-loop.js
console.log("1 同步");
setTimeout(() => console.log("5 宏任务"), 0);
Promise.resolve().then(() => console.log("3 微任务"));
queueMicrotask(() => console.log("4 微任务2"));
console.log("2 同步");
// 输出顺序：1 2 3 4 5
```

时序图（文字版，按执行先后从上到下）：

```text
[调用栈]                 [微任务队列 microtask]      [宏任务队列 macrotask]
console.log("1")   →
setTimeout(...)    →                              setTimeout 回调 入队
.then(...)         →    入队
queueMicrotask     →    入队
console.log("2")   →
栈空 ↓
  └─ 清空微任务队列：3 → 4        （清空期间新产生的微任务也一起做完）
  └─ 渲染（如果需要）
  └─ 取出一个宏任务：5
  └─ 再清空微任务 …（循环往复）
```

规则三句话：

1. 同步代码永远先跑完（在调用栈里）。
2. 然后**清空所有微任务**（Promise 的 `then`、`queueMicrotask`、`MutationObserver`），一个不留，期间新加的也继续做。
3. 再取**一个**宏任务（`setTimeout`、`setInterval`、I/O、事件回调）执行，执行完再清微任务，如此循环。

`setTimeout(fn, 0)` 不是"立刻执行"，是"至少 0ms 后进宏任务队列排队"。所以它永远排在微任务后面。这个知识点是前端面试必考，也是你排查"为什么我的数据还没到页面就渲染了"的关键。

## 13. 模块：import / export

```js
// math.js —— 导出方
export const PI = 3.14159;                       // 具名导出
export function add(a, b) { return a + b; }

export default function multiply(a, b) {         // 默认导出，一个文件只能有一个
  return a * b;
}

// main.js —— 导入方
import multiply from "./math.js";                // 默认导入，名字随便起
import { add, PI } from "./math.js";             // 具名导入，名字必须一致
import { add as plus } from "./math.js";         // 改名
import * as math from "./math.js";               // 全部收进一个命名空间对象
```

差别一句话：**`export default` 一个文件只有一个、导入时名字自由；具名导出可以多个、导入必须对得上名字**。工程里推荐用**具名导出**——名字固定，IDE 能重命名、能自动补全、重构安全。默认导出常见于"一个文件就是一个组件"的场合（`.vue` 文件不算，它有自己语法）。

浏览器里用模块，`<script>` 必须写 `type="module"`，且必须通过 HTTP 访问（`file://` 打开会报 CORS 错）——这条在第 06 章 Vite 里会变得不成问题。另外，**模块自动是严格模式**，顶级 `this` 是 `undefined`。

## 14. JSON：和服务器说话的唯一通用格式

```js
// json.js
const task = { id: 1, title: "写第 3 章", tags: ["js"], done: false };

// 序列化成字符串（发给服务器前）
const str = JSON.stringify(task);
// '{"id":1,"title":"写第3章","tags":["js"],"done":false}'

// 美化输出，第 2 参数是缩进
JSON.stringify(task, null, 2);

// 解析成对象
const back = JSON.parse(str);

// 按需挑字段：第 2 参数是"白名单"数组
JSON.stringify(task, ["id", "title"]);   // '{"id":1,"title":"写第3章"}'
```

三个坑：

1. **`undefined`、函数、`Symbol` 会被静默丢掉**；`NaN`/`Infinity` 变成 `null`；`Date` 变成 ISO 字符串（解析回来是字符串，不是 Date）。
2. **循环引用直接抛错**（`TypeError: Converting circular structure to JSON`）。对象里有 `parent` 指回自己时常见。
3. `JSON.parse` 遇到非法字符串抛 `SyntaxError`，从 `localStorage` 读数据前必须 `try/catch`。

## 15. 严格模式与四个常见坑

**严格模式（strict mode）**：文件或函数顶部写 `"use strict";`（ES 模块里自动开启）。它把一堆"静默失败"改成"直接报错"：给未声明变量赋值报错、`delete` 不可删属性报错、函数参数重名报错、`this` 在普通函数调用时是 `undefined` 而不是 `window`。**永远开着**，别关。

四个必背坑：

```js
// pitfalls.js
// 1. 浮点数：只有 number 一种类型，IEEE 754 双精度，0.1 二进制表示不精确
console.log(0.1 + 0.2);                 // 0.30000000000000004
console.log(0.1 + 0.2 === 0.3);         // false
// 解法：整数化（金额按分算）或用误差比较
console.log(Math.abs(0.1 + 0.2 - 0.3) < 1e-9);   // true  ← 1e-9 是 0.000000001

// 2. NaN 不等于自己
console.log(NaN === NaN);        // false
console.log(Number.isNaN(NaN));  // true   ← 只能这么判（isNaN("abc") 也是 true，会误判）

// 3. 隐式全局变量（非严格模式）：漏了声明就等于往全局挂
function bad() {
  total = 100;      // 没写 let/const！严格模式下抛 ReferenceError
}

// 4. 引用比较
console.log({} === {});          // false  两个不同对象
console.log([] === []);          // false
const x = {};
console.log(x === x);            // true
```

再补一个：`+` 号的隐式拼接。`1 + "2"` 是 `"12"`，`"3" - 1` 是 `2`。从表单/`localStorage` 拿到的值**永远是字符串**，算数前先 `Number()`，这是第 04 章最常犯的错误。

## 16. 完整实例：学习任务管理模块

纯逻辑，不碰 DOM。第 04 章会直接 `import` 它来接界面。

```js
// task-store.js
// 学习任务管理：增删改查 + 统计 + 导出 JSON

/** 内存里的任务表，结构固定，方便后面接界面 */
let tasks = [];
let nextId = 1;

/** 新增任务，返回新建的任务对象 */
export function addTask({ title, subject = "通用", minutes = 30 }) {
  if (!title || !title.trim()) {
    throw new Error("任务标题不能为空");
  }
  const task = {
    id: nextId++,
    title: title.trim(),
    subject,                 // 科目：前端 / 视觉 / 英语…
    minutes,                 // 预计时长（分钟）
    done: false,
    createdAt: new Date().toISOString(),
  };
  tasks.push(task);
  return task;
}

/** 按 id 查一个任务，找不到返回 undefined */
export function findTask(id) {
  return tasks.find((t) => t.id === id);
}

/** 局部更新，只改传进来的字段 */
export function updateTask(id, patch) {
  const task = findTask(id);
  if (!task) return null;
  // 不覆盖 id 和 createdAt，防止外部改坏主键
  const { id: _ignoredId, createdAt: _ignoredAt, ...safePatch } = patch;
  Object.assign(task, safePatch);
  return task;
}

/** 删除，返回是否删成功 */
export function removeTask(id) {
  const index = tasks.findIndex((t) => t.id === id);
  if (index === -1) return false;
  tasks.splice(index, 1);    // splice 会原地改数组
  return true;
}

/** 标记完成 / 取消完成 */
export function toggleDone(id) {
  const task = findTask(id);
  if (!task) return null;
  task.done = !task.done;
  return task;
}

/** 列表查询：按完成状态、科目筛选，按创建时间倒序 */
export function listTasks({ done, subject } = {}) {
  return tasks
    .filter((t) => (done === undefined ? true : t.done === done))
    .filter((t) => (subject === undefined ? true : t.subject === subject))
    .sort((a, b) => b.createdAt.localeCompare(a.createdAt));
}

/** 统计：总数、已完成、完成率、总时长、按科目分组 */
export function stats() {
  const total = tasks.length;
  const doneCount = tasks.filter((t) => t.done).length;

  // reduce 同时算总时长和按科目汇总
  const agg = tasks.reduce(
    (acc, t) => {
      acc.totalMinutes += t.minutes;
      acc.bySubject[t.subject] = (acc.bySubject[t.subject] ?? 0) + t.minutes;
      return acc;
    },
    { totalMinutes: 0, bySubject: {} }
  );

  return {
    total,
    done: doneCount,
    undone: total - doneCount,
    // 完成率保留一位小数的百分比；total 为 0 时直接给 0，避免 0/0 = NaN
    rate: total === 0 ? 0 : Math.round((doneCount / total) * 1000) / 10,
    ...agg,
  };
}

/** 导出 JSON 字符串，可选缩进 */
export function exportJSON(pretty = true) {
  return JSON.stringify({ tasks, exportedAt: new Date().toISOString() }, null, pretty ? 2 : 0);
}

/** 从 JSON 字符串恢复（会整体替换内存数据） */
export function importJSON(text) {
  const data = JSON.parse(text);          // 非法 JSON 会抛 SyntaxError，调用方自己 try/catch
  if (!Array.isArray(data.tasks)) {
    throw new Error("数据格式不对：缺少 tasks 数组");
  }
  tasks = data.tasks;
  // 恢复后 nextId 要接着最大 id 往下走，否则新增会撞 id
  nextId = tasks.reduce((max, t) => (t.id > max ? t.id : max), 0) + 1;
  return tasks.length;
}

/** 清空（测试用） */
export function reset() {
  tasks = [];
  nextId = 1;
}
```

跑一遍看效果：

```js
// demo.js（Node：node --input-type=module < demo.js，或存成 .mjs）
import { addTask, updateTask, toggleDone, removeTask, listTasks, stats, exportJSON } from "./task-store.js";

addTask({ title: "读完 HTML 那章", subject: "前端", minutes: 60 });
addTask({ title: "背 30 个四级词", subject: "英语", minutes: 25 });
const t3 = addTask({ title: "跑通 YOLO 推理", subject: "视觉", minutes: 90 });

toggleDone(1);
updateTask(t3.id, { minutes: 120 });

console.log(stats());
// 输出（Node 会分行打印，这里压成一行方便对照）：
// { total: 3, done: 1, undone: 2, rate: 33.3,
//   totalMinutes: 205, bySubject: { 前端: 60, 英语: 25, 视觉: 120 } }

console.log(listTasks({ done: false }).map((t) => t.title));
// [ '背 30 个四级词', '跑通 YOLO 推理' ]
// 注：这三个任务是同一毫秒里创建的，createdAt 完全相同，
// sort 判定相等时保持插入顺序。真实使用中间隔较长，新任务会排在最前。

console.log(removeTask(2));   // true
console.log(exportJSON(false).slice(0, 60));
```

> [!example] 动手 3-1：用 reduce 做成绩统计
> 给定 `scores = [{ name: "高数", score: 88 }, { name: "C 语言", score: 92 }, { name: "英语", score: 61 }, { name: "线代", score: 45 }]`，用**一次 reduce** 算出：总分、平均分、最高分科目、及格人数、按"及格/不及格"分组的两个数组。
>
> **验收标准**：
> - [ ] 只允许一次 `reduce`，不允许中途出现 `for`
> - [ ] 结果是一个对象，字段名自己起，能 `console.log` 出来对照
> - [ ] 再写一个 `for` 循环版本，两版输出完全一致
> - [ ] 空数组时输出平均分为 0（不是 NaN）

> [!example] 动手 3-2：闭包计数器
> 写 `createCounter(start = 0, step = 1)`，返回 `{ inc, dec, reset, value }`；`value` 用 getter 暴露。再写一个 `createIdGenerator()`，每次调用返回自增 id，且外部无法篡改当前值。
>
> **验收标准**：
> - [ ] 两个计数器实例互不影响（各 `inc()` 三次，`value` 都是 3）
> - [ ] 外部 `c.count = 999` 改不动真正的值
> - [ ] `reset()` 能回到初始 `start`
> - [ ] 能口述"为什么 `count` 在 `createCounter` 执行完之后还活着"

> [!example] 动手 3-3：Promise 串行与并行
> 用 `fetch` 请求 `https://jsonplaceholder.typicode.com/posts/1`、`/2`、`/3` 三个接口。分别实现：① 串行（一个等一个）；② 并行（`Promise.all`）。用 `console.time` 打印两种耗时。
>
> **验收标准**：
> - [ ] 串行版能说出为什么慢（三次往返相加）
> - [ ] 并行版耗时应接近单次请求耗时
> - [ ] 三个请求任一失败时都有兜底（`try/catch` 或 `.catch`），不出现未捕获的 rejection
> - [ ] 打印出三个 post 的 title，顺序与请求顺序一致

> [!example] 动手 3-4：写一个 debounce
> `debounce(fn, delay)`：连续触发时只在停止触发 `delay` 毫秒后执行一次。用它包一个"输入停止 500ms 后打印关键词"的函数。
>
> **验收标准**：
> - [ ] 连续快速调用 10 次，`fn` 只执行 1 次
> - [ ] 用闭包保存定时器 id，能说清为什么必须用闭包
> - [ ] 附加挑战：实现 `leading = true` 时"第一次立即执行，之后按间隔节流"
> - [ ] 在浏览器里给 `input` 加 `addEventListener("input", debounce(...))`，打字时控制台不乱刷

## 17. 本章小结

| 要点 | 一句话 |
|---|---|
| 声明 | 默认 `const`，需要重新赋值用 `let`，`var` 不用；`let` 有 TDZ |
| 类型 | 7 种原始类型 + Object；`typeof null === "object"`、数组用 `Array.isArray` |
| 相等 | 永远 `===`；只有 6 个假值：`false 0 "" null undefined NaN` |
| 取值 | `??` 只挡 null/undefined，`?.` 防中途不存在 |
| 数组 | `map` 变形、`filter` 筛选、`reduce` 归约（必须给初始值）；`splice` 改原数组 |
| 对象 | 解构 + 默认值；`...` 是浅拷贝，深拷贝用 `structuredClone` |
| 函数 | 回调用箭头函数；对象方法用普通函数，因为箭头没有自己的 `this` |
| 闭包 | 内层函数引用外层变量并活得更久；循环里用 `let` 或 IIFE |
| 异步 | 回调地狱 → Promise → `async/await`；互不依赖的请求用 `Promise.all` |
| 事件循环 | 同步 → 清空微任务 → 一个宏任务 → 再清微任务 |
| 模块 | 具名导出优先；浏览器里 `<script type="module">`，模块自动严格模式 |

## 18. 自测题（10 题，含 3 道输出预测题）

**1.** `const arr = [1, 2, 3]; arr.push(4);` 会怎样？
A. 报错，const 不能改
B. 正常，数组变成 `[1,2,3,4]`
C. 静默失败
D. 返回新数组

**2.** 下面哪个**不是**假值？
A. `0`　B. `""`　C. `[]`　D. `NaN`

**3.**（输出预测）打印什么？

```js
var a = 1;
function f() {
  console.log(a);
  var a = 2;
}
f();
```

A. `1`　B. `2`　C. `undefined`　D. 报错

**4.**（输出预测）打印什么？

```js
const r = [1, 2, 3, 4]
  .map((x) => x * 2)
  .filter((x) => x > 4)
  .reduce((acc, x) => acc + x, 0);
console.log(r);
```

A. `20`　B. `14`　C. `10`　D. `6`

**5.**（输出预测）打印顺序是？

```js
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
console.log("D");
```

A. `A B C D`　B. `A D B C`　C. `A D C B`　D. `A C D B`

**6.** `0 || 10` 和 `0 ?? 10` 分别是？
A. `10` 和 `10`
B. `10` 和 `0`
C. `0` 和 `0`
D. `0` 和 `10`

**7.** 下面哪个说法对箭头函数是**错的**？
A. 不能用作构造函数
B. 没有自己的 `this`，用外层的
C. 没有自己的 `arguments`
D. 有自己独立的 `this`，指向调用者

**8.** `slice` 和 `splice` 的区别是？
A. 名字不同，行为一样
B. `slice` 不改原数组，`splice` 改
C. `splice` 不改原数组，`slice` 改
D. 都只用于字符串

**9.**（开放题）`for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 0)` 打印三个 3；改成 `let` 就打印 0 1 2。请完整解释这两个现象，并说出第三种不改 `var` 的修法。

**10.**（开放题）你要同时请求 `/api/user` 和 `/api/stats`，两个接口互不依赖。下面写法为什么慢？怎么改？

```js
async function load() {
  const user = await fetch("/api/user");
  const stats = await fetch("/api/stats");
  return { user, stats };
}
```

<details>
<summary>点击查看答案</summary>

1. **B** —— `const` 约束的是"绑定不能换对象"，不是"对象内容不能变"。要真禁止修改得 `Object.freeze`（且只冻结第一层）。
2. **C** —— 空数组是**真值**（对象都是真值）。所以判断数组空不空必须用 `length === 0`。六个假值：`false / 0 / "" / null / undefined / NaN`。
3. **C** —— `var a` 在函数内被提升到函数顶部，但赋值 `= 2` 留在原位。`console.log(a)` 执行时局部 `a` 已存在、值还是 `undefined`，所以不会读到外层的 `1`。
4. **B** —— `map` → `[2,4,6,8]`；`filter` → `[6,8]`；`reduce` → `14`。
5. **C** —— 同步 `A`、`D` 先跑完；然后清空微任务 `C`；最后执行宏任务 `B`。`setTimeout(..., 0)` 也要等下一轮宏任务。
6. **B** —— `||` 遇到假值 `0` 就替换，得 `10`；`??` 只在 `null`/`undefined` 时替换，`0` 保留，得 `0`。这就是配置项要用 `??` 的原因。
7. **D** —— 箭头函数没有自己的 `this`，它的 `this` 在定义时就定死为外层作用域的值，与"谁调用它"无关。A、B、C 都对（也因此不能 `new`）。
8. **B** —— `slice(1,3)` 截取返回新数组；`splice(1,2)` 直接在原数组上删/插。
9. **开放题** —— `var` 是函数作用域，整个循环只有**一个** `i`；三个箭头函数通过闭包共享这同一个 `i`。`setTimeout` 的回调是异步的，等它们真正执行时循环已结束、`i` 已变成 3，所以打印三个 3。换成 `let`，`for` 循环的每一轮迭代都会创建一个新的 `i` 绑定（规范里叫 per-iteration binding），三个回调各自闭包住自己那份，得到 0、1、2。第三种修法：用 IIFE 手动造作用域 `(function (n) { setTimeout(() => console.log(n), 0); })(i)`，或者 `setTimeout(console.log, 0, i)` 直接传参。
10. **开放题** —— 两个 `await` 串行执行：第一个请求**完全结束**后才发第二个，总耗时 ≈ 两次往返之和（各含 DNS、TLS、服务端处理）。改成先发请求、再一起等：`const [user, stats] = await Promise.all([fetch("/api/user"), fetch("/api/stats")]);`，总耗时 ≈ 较慢的那个。原则：**有依赖才串行，无依赖必须并行**。

</details>

## 19. 卡住了怎么办

| 现象 | 原因 | 解法 |
|---|---|---|
| `Cannot read properties of undefined (reading 'x')` | 前面的对象是 `undefined` | 打印上一层确认；访问可空路径用 `?.`；接口数据先判空 |
| `x is not defined` vs `x is not a function` | 前者变量不存在（拼错/作用域）；后者值存在但不是函数（常见于把对象当函数调） | 先 `console.log(typeof x)` |
| `TypeError: Assignment to constant variable` | 对 `const` 重新赋值 | 改 `let`，或只改其属性 |
| 循环里 `await` 特别慢 | 串行等待本来能并行的请求 | 收进数组，`Promise.all` |
| `await` 的结果是 `undefined` | 函数没 `return`，或返回的 Promise 没 resolve 值 | 检查 `return`；确认 `resolve(x)` 有传参 |
| 计算结果变成字符串拼接 | 从表单/`localStorage` 拿到的是字符串，`+` 变成拼接 | `Number(x)` 或 `+x`，并检查是否 `NaN` |
| `0.1 + 0.2 !== 0.3` | `number` 是 IEEE 754 双精度浮点 | 金额按整数分算，或 `Math.abs(a-b) < 1e-9` |
| `Unexpected token 'export'` | 用 `import/export` 但没走模块 | `node` 用 `.mjs` 或 `"type":"module"`；浏览器 `<script type="module">` 且走 HTTP |
| `JSON.parse` 报 `SyntaxError` | 字符串不是合法 JSON（单引号、尾逗号、`undefined`） | 用 `JSON.stringify` 生成；解析外包 `try/catch` |

## 20. 延伸

1. 下一章：[[04-JavaScript：DOM 与浏览器]] —— 把本章的 `task-store.js` 直接 `import` 进去，接上真实界面、事件、`fetch` 和 `localStorage`。
2. MDN 的 "JavaScript 指南"（中文版质量很高），遇到 `reduce`、`Promise.allSettled` 这类细节以它为准。
3. javascript.info（现代 JavaScript 教程），事件循环、原型链这两块讲得比大多数中文博客清楚。
   > [!tip] 英语学习顺带
   > `resolve`/`reject`、`mutable`/`immutable`、`primitive`、`scope`、`closure`、`hoisting`、`shallow copy` 这几个词在英文文档里反复出现，也常出现在四级阅读的科技类文章里。遇到 `hoisting`（提升）别按字面理解成"移动代码"，它指的是"声明在进入作用域时就被处理"。
