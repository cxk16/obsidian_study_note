---
title: CSS：布局与样式
chapter: 2
tags: [前端, CSS, Flexbox, Grid, 响应式]
预计学时: 5h
难度: ★★★☆☆
前置: "[[01-HTML：语义与结构]]"
延伸: "[[03-JavaScript：语言核心]]"
---

# 02 · CSS：布局与样式

> [!abstract] 本章你会得到什么
> - 给第 01 章的简历页写 120 行 CSS，做成"手机单列、桌面双列"的卡片式页面，不借助任何框架。
> - 三句话之内把任何元素水平垂直居中，并说清为什么 `margin: auto` 有时不管用。
> - 看到一段"写了不生效"的 CSS，能按权重、层叠、父元素参照系三步定位原因。
> - 用 Flexbox 写导航栏和左右分栏，用 Grid 写自适应卡片网格，知道各自该在什么时候出场。

## 0. 先破一个误区

你以前对 CSS 的理解大概是"改颜色、改字号、加个边框"。真正让人卡住的从来不是颜色，是**布局**：为什么两个块并排不了、为什么设了高度它还是塌的、为什么绝对定位的元素飞到屏幕左上角。这些都不是"CSS 玄学"，每一条都有确定的规则，只是没人给你讲规则。

第二个误区：以为 CSS 是"装饰层"，随便写乱点没关系。CSS 是**声明式的约束系统**——你描述"我希望这样排"，浏览器在这个约束下算出位置。同一份 HTML，CSS 写错会让你以为 HTML 写错了。所以从这一章开始，你要建立"结构归 HTML，布局与外观全归 CSS"的纪律。

第三个误区最要命：**用 2008 年的手法写 2026 年的布局**。`float` 做栅格、`table` 做分栏、`position: absolute` 硬算像素、`clearfix` 清浮动——这些今天全都有更短的答案（Flexbox 和 Grid）。本章只讲现在该用的写法，老写法只在你读老项目源码时提一句。

## 1. 三种引入方式，为什么行内样式是坏习惯

```html
<!-- 三种写法，推荐第三种 -->
<!-- 1. 行内样式（inline style）：直接写在标签上 -->
<p style="color: red; font-size: 18px;">行内</p>

<!-- 2. 内部样式表（internal）：写在 head 里的 style 标签 -->
<head>
  <style>
    p { color: red; }
  </style>
</head>

<!-- 3. 外部样式表（external）：单独 .css 文件 + link 引入（推荐） -->
<head>
  <link rel="stylesheet" href="./css/style.css">
</head>
```

行内样式的问题，逐条都是实打实的：

1. **没法复用**：页面上 30 个按钮，你复制 30 遍 `style="..."`，改一个颜色要改 30 处。
2. **优先级高得离谱**：行内样式的权重（1000）压过任何选择器，你后面想用 `.btn--primary` 统一样式时发现改不动，只能写 `!important`，然后进入 `!important` 军备竞赛。
3. **伪类、媒体查询、`@keyframes` 全写不了**：`style` 属性里没法写 `:hover`，也没法写 `@media`。响应式直接死路。
4. **缓存失效**：外部 CSS 文件能被浏览器缓存，行内样式每次随 HTML 重新下载。

唯一的合理场景：JS 在运行时算出来的动态值（比如拖拽时的 `transform: translateX(137px)`），这时候只能写行内。这是**运行时数据**，不是样式规则。

## 2. 选择器全家桶与优先级

### 2.1 选择器清单

| 写法 | 名字 | 例子 | 权重 |
|---|---|---|---|
| `p` | 类型/标签选择器 | `h1 { }` | 1 |
| `.card` | 类选择器 | `.card { }` | 10 |
| `#app` | id 选择器 | `#skills { }` | 100 |
| `*` | 通配 | `* { box-sizing: border-box }` | 0 |
| `a:hover` | 伪类（pseudo-class） | `li:nth-child(2)` | 10 |
| `p::before` | 伪元素（pseudo-element） | `.card::after` | 1 |
| `[type="email"]` | 属性选择器 | `input[required]` | 10 |
| `nav a` | 后代（空格） | 选 nav 里所有 a | 相加 |
| `ul > li` | 子代（`>`） | 只选直接子元素 | 相加 |
| `h2 + p` | 相邻兄弟（`+`） | 紧跟着 h2 的那个 p | 相加 |
| `h2 ~ p` | 通用兄弟（`~`） | h2 后面所有同级 p | 相加 |
| `.a, .b` | 分组（`,`） | 逗号是"或"，不叠加权重 | 各自算 |

三个容易忽略的：`.a.b`（同一个元素同时有两个 class，不是"或"）、`.a .b`（后代，中间有空格）、`.a > .b`（只一层）。这三种写法选中的元素完全不同。

### 2.2 优先级：算权重分数

把选择器拆成三个数字 `(id 数, class 数, 标签数)`，按位比较，高位大的直接赢，**不存在进位**：

```css
/* 权重 (0,1,1) → 11 */
p.note { color: gray; }

/* 权重 (1,0,1) → 101，赢 */
#main p { color: black; }

/* 权重 (0,2,1) → 21 */
main .note.strong { color: red; }
```

记忆口径：**id = 100，class / 属性 / 伪类 = 10，标签 / 伪元素 = 1**。行内 `style` 属性 = 1000。`!important` 直接掀桌子：它在最高层，只有后面的 `!important` 能盖它，而且它会让"为什么我的样式不生效"变成一个没法推理的问题。

> [!warning] `!important` 是核弹，别当常规武器
> 你写 `!important` 的那一刻，说明选择器设计有问题。正确解法是降低对方权重（少用 id 选择器、缩短选择器链）或者调整顺序。真正合理的用途只有一处：覆盖第三方库里确实改不动的样式。全项目 `!important` 最好不超过 3 处。

### 2.3 为什么样式"没生效"——三步排查法

写完这章的 CSS，你一定会遇到"我明明写了"。按顺序查：

1. **选择器真的选中了吗？** F12 → 选中元素 → Styles 面板看这条规则存不存在。不存在 = 选择器写错（拼错 class、层级写错、大小写不一致）。存在但被划掉了 = 权重问题。
2. **被谁盖了？** 划掉的规则上面会显示赢家的选择器和所在文件行号，直接跳过去。
3. **是不是压根没加载？** Network 面板看 `.css` 是否 404；或者 `link` 的 `href` 路径写错（第 01 章第 9 节）。

## 3. 层叠与继承

**层叠（cascade）**：同一个元素上多条规则都命中时，按这个顺序决出胜负——先比来源（浏览器默认 < 用户样式 < 作者样式），再比权重，权重相同则**后写的赢**（同一个文件里靠下的赢，后加载的文件赢）。这就是"层叠样式表"（Cascading Style Sheets）名字的来历。

**继承（inheritance）**：某些属性会自动传给子元素，某些不会。规律很好记：

- **会继承的**：文字相关的一切——`color`、`font-family`、`font-size`、`font-weight`、`line-height`、`letter-spacing`、`text-align`、`visibility`。
- **不会继承的**：盒子相关的一切——`width`/`height`、`margin`、`padding`、`border`、`background`、`display`、`position`。

所以你在 `body` 上设 `font-family` 全页生效，但 `body` 上设 `border` 不会让每个元素都有边框，只在 body 盒子上有一圈。

三个关键字能打断继承：`inherit`（强制继承父级计算值）、`initial`（重置为规范默认值，注意不是浏览器默认值）、`unset`（可继承属性当 `inherit`，否则当 `initial`）。

## 4. 盒模型：`box-sizing: border-box` 是第一行代码

每个元素都是一个矩形盒子，从里到外四层：**content（内容）→ padding（内边距）→ border（边框）→ margin（外边距）**。

关键分歧在于 `width` 到底算到哪一层：

```css
/* model.css */
.box-a {
  width: 200px;
  padding: 20px;
  border: 5px solid #333;
  box-sizing: content-box;   /* 默认值：width 只算内容区 */
  /* 实际占用横向空间 = 200 + 20*2 + 5*2 = 250px */
}

.box-b {
  width: 200px;
  padding: 20px;
  border: 5px solid #333;
  box-sizing: border-box;    /* width 包含 padding 和 border */
  /* 实际占用横向空间 = 200px，内容区被压成 150px */
}
```

`content-box`（内容盒）就是 1998 年的默认行为：你设 200px，加了 padding 之后它变成 250px，于是"三栏各 33.33%"永远排不下一行。

`border-box`（边框盒）才是你需要的心智模型：**width 就是它最终占多宽**，padding 和 border 往里挤。

所以每个项目的第一段 CSS 固定是这个：

```css
/* reset.css */
/* 让所有元素（含伪元素）统一用边框盒模型 */
*,
*::before,
*::after {
  box-sizing: border-box;
}

/* 常用配套：去掉浏览器默认 margin，图片默认是行内会让底边留缝 */
body {
  margin: 0;
  font-family: system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif;
  line-height: 1.6;
}

img {
  display: block;
  max-width: 100%;   /* 图片不撑破容器，这一行能省掉无数手机端溢出问题 */
  height: auto;
}
```

> [!tip] margin 的两个"不正常"行为，其实是特性
> ① **上下 margin 会合并**（margin collapsing）：两个相邻块的 `margin-bottom: 20px` 和 `margin-top: 30px` 之间只有 30px，不是 50px。② **行内元素的上下 margin 不占空间**（第 01 章第 4 节）。想彻底避开合并，用 flex 容器的 `gap`——这也是 `gap` 比 margin 更值得推荐的原因之一。

## 5. display：先分清"怎么显示"和"内部怎么排"

`display` 有两层含义，混在一起是新手最大的困惑来源：

- **外层显示类型**：这个元素自己占整行（block）还是跟别人挤一行（inline）。
- **内层布局模式**：它里面的子元素按什么规则排列。

```css
/* display.css */
.a { display: block; }         /* 块级，独占一行，宽高生效 */
.b { display: inline; }        /* 行内，宽高无效，上下 margin 无效 */
.c { display: inline-block; }  /* 行内排列，但宽高 margin 全生效（按钮、标签常用） */
.d { display: none; }          /* 从渲染树里彻底移除，不占位、不可交互 */
.e { display: flex; }          /* 块级 + 内部按 flex 规则排子元素 */
.f { display: grid; }          /* 块级 + 内部按 grid 规则排子元素 */
.g { display: inline-flex; }   /* 行内 + 内部 flex（做一排按钮时有用） */
```

这里要纠正一个常见说法：**"flex 和 grid 不是 display 的值"这句话是错的**。`display: flex` 就是 `display` 属性的合法值，你写它完全正确。真正该记住的是它**干了两件事**：把元素自己变成块级，同时把自己变成"flex 容器"（flex container），让**子元素**成为 flex item 并按主轴排列。所以布局模式确实由 `display` 切换——这一点别搞反，看到别人说"flex 是布局方式不是 display 值"，你知道他在表达"别以为 display 只有四个值"。

`display: none` vs `visibility: hidden` 的区别要记：前者不占位（像从 DOM 里拿掉，但节点还在，第 04 章你会用它做"显示/隐藏"），后者占位但看不见。做移动端折叠菜单用 `display: none`，做"占位但禁用"用 `visibility`。

## 6. Flexbox：一维排列的首选

### 6.1 两根轴

打开 `display: flex` 之后，容器里出现两根轴：

- **主轴（main axis）**：默认水平向右。`flex-direction` 能改：`row`（默认）/ `row-reverse` / `column`（竖直）/ `column-reverse`。
- **交叉轴（cross axis）**：永远垂直于主轴。

**`justify-content` 管主轴，`align-items` 管交叉轴。** 这一句能解决 80% 的"为什么居中的是另一个方向"的困惑。如果你把 `flex-direction` 改成 `column`，主轴变成竖直，那么"水平居中"就该用 `align-items: center` 了——这就是很多人改方向后居中失效的原因。

### 6.2 最常用的属性

```css
/* flex-basic.css */
.container {
  display: flex;
  flex-direction: row;        /* 主轴方向 */
  flex-wrap: wrap;            /* 一行放不下就换行，默认 nowrap 会硬压 */
  justify-content: space-between; /* 主轴：flex-start/center/flex-end/space-between/space-around/space-evenly */
  align-items: center;        /* 交叉轴：stretch(默认)/flex-start/center/flex-end/baseline */
  gap: 16px;                  /* 子元素间距，取代给子元素加 margin */
}

.item {
  flex: 1;                    /* = flex-grow:1 + flex-shrink:1 + flex-basis:0% */
  min-width: 0;               /* 防止长文本把 flex 子项撑爆，很常见的坑 */
}
```

`flex: 1` 是"把剩余空间平分"，三个子项都写 `flex: 1` 就是等宽三栏。`flex: 0 0 200px` 是"不放大不缩小，固定 200px"，做侧边栏。`flex: 1 1 200px` 是"基准 200px，可伸可缩"。

### 6.3 三个必会场景

```css
/* scene.css */

/* 场景一：水平垂直居中（容器必须有高度，否则交叉轴没得居中） */
.center {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;   /* 视口高度的 100%，vh = viewport height */
}

/* 场景二：导航栏 —— 左边 logo 右边菜单，垂直居中 */
.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 24px;
  height: 64px;
}
.nav ul {
  display: flex;
  gap: 24px;
  list-style: none;   /* 去掉列表圆点 */
  margin: 0;
  padding: 0;
}

/* 场景三：圣杯布局 —— 左右固定宽，中间自适应 */
.layout {
  display: flex;
  gap: 24px;
}
.layout__side {
  flex: 0 0 220px;    /* 不伸不缩，220px */
}
.layout__main {
  flex: 1;            /* 吃掉剩下的全部空间 */
  min-width: 0;
}
```

场景一还有个经典替代：`display: grid; place-items: center;`（`place-items` 是 `align-items` + `justify-items` 的简写）。两行搞定，比 flex 更短。

> [!note] 为什么 `margin: 0 auto` 只解决水平
> 块级元素左右 `margin` 设 `auto` 会平分剩余空间，所以水平居中；但上下 `auto` 在普通流里一律算 0，所以垂直不居中。想垂直居中，要么 flex/grid，要么绝对定位 + `transform`。

## 7. Grid：二维布局，卡片网格的标准答案

Flexbox 管一条线（一行或一列），Grid 管一张网（行和列同时）。

```css
/* grid-basic.css */
.grid {
  display: grid;
  /* 三列等宽：1fr 是"一份自由空间" */
  grid-template-columns: 1fr 1fr 1fr;

  /* 等价且更好维护的写法 */
  /* grid-template-columns: repeat(3, 1fr); */

  gap: 24px;              /* 行间距与列间距都 24px，也可写 gap: 24px 32px（行 列） */
}

/* 自适应卡片网格：不写死几列，宽度够就多排几张 */
.auto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 24px;
}
```

`repeat(auto-fit, minmax(260px, 1fr))` 这一行值得单独背下来：**每列至少 260px，最多平分剩余空间，一行能塞几列就塞几列**。手机上自动变一列，桌面上自动变三列，不用写一行媒体查询。改 `auto-fit` 为 `auto-fill` 的区别：容器很宽但卡片很少时，`auto-fit` 会把卡片拉伸占满，`auto-fill` 会保留空轨道（卡片还是原宽度）。

命名区域做整页布局（够用了）：

```css
/* grid-area.css */
.page {
  display: grid;
  grid-template-columns: 240px 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
  min-height: 100vh;
  gap: 16px;
}
.page > header  { grid-area: header; }
.page > aside   { grid-area: sidebar; }
.page > main    { grid-area: main; }
.page > footer  { grid-area: footer; }
```

`grid-template-areas` 的好处是你在 CSS 里"画"出了页面结构，和 HTML 的语义结构一一对应，改布局只改这几行字符串。手机上把它改成 `"header" "main" "sidebar" "footer"` 就变单列。

那 Flexbox 和 Grid 怎么选？一句话：**一维（排一排/排一列，或者"左右分栏"）用 flex，二维（要同时控制行列）用 grid**。导航栏、按钮组、垂直居中偏 flex；卡片列表、整页框架偏 grid。混用完全正常。

## 8. position：五个值和一个参照系

```css
/* position.css */
.a { position: static; }    /* 默认值。所有偏移属性（top/right/bottom/left）对它无效 */
.b { position: relative; }  /* 相对"自己原来的位置"偏移，原位置仍占着地方 */
.c { position: absolute; }  /* 脱离文档流，参照"最近的 position 不是 static 的祖先" */
.d { position: fixed; }     /* 脱离文档流，参照视口（viewport），滚动不动 */
.e { position: sticky; }    /* 正常流里待着，滚到阈值就"粘住" */
```

**绝对定位的参照系规则**（这一条必须记住，几乎所有"位置跑飞"的问题都是它）：`absolute` 元素会往上找祖先，**第一个 `position` 不是 `static` 的祖先**就是它的坐标系原点；如果一路到 `html` 都没有，就参照初始包含块（约等于视口）。

所以标准套路是"子绝父相"：

```css
/* card-badge.css */
.card {
  position: relative;    /* 只为了给下面那个角标当参照物，自己不偏移 */
}
.card__badge {
  position: absolute;
  top: 8px;
  right: 8px;            /* 相对 .card 的右上角 */
}
```

如果你忘了给 `.card` 写 `position: relative`，角标会跑到整个页面右上角——这就是"绝对定位老往左上角飞"的真正原因。

`sticky` 有两个必要条件：至少写一个 `top`（或 `bottom`/`left`/`right`），并且**父容器的高度要足够**让它有地方"粘"。做吸顶导航栏、表格首行固定时用它，比 `fixed` 好，因为不脱离文档流、不用给 body 补 padding。

`z-index` 只在定位元素（或 flex/grid 子项）上生效，值大的盖住值小的。别乱给 9999，按层规划：内容 1、卡片 10、下拉菜单 100、弹窗 1000、toast 2000。

## 9. 响应式：三个工具，一个原则

**原则是移动优先（mobile first）**：先写手机样式（默认样式就是手机），再用 `min-width` 媒体查询往上加。反过来（桌面优先 + `max-width`）也能用，但覆盖逻辑更乱，而且手机用户下载了整套桌面 CSS。今天手机流量占比过半，移动优先是默认答案。

**工具一：媒体查询（media query）**

```css
/* responsive.css */
/* 默认 = 手机：卡片网格一列 */
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

/* 平板：宽度 ≥ 640px 时变两列 */
@media (min-width: 640px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}

/* 桌面：宽度 ≥ 1024px 时变三列，并让主内容区两侧留白 */
@media (min-width: 1024px) {
  .grid { grid-template-columns: repeat(3, 1fr); gap: 24px; }
  .container { max-width: 1080px; margin: 0 auto; }
}
```

断点（breakpoint）不要抄别人的 768/992/1200，也不要按机型写（iPhone 有多少型号你追不完）。**按内容断**：把窗口拉窄，看到你的卡片挤得难看时，那个宽度就是断点。

**工具二：`clamp()` 做流体字号**

```css
/* fluid.css */
h1 {
  /* 最小 1.75rem，理想值 4vw，最大 2.75rem */
  font-size: clamp(1.75rem, 4vw, 2.75rem);
}

/* min() 取更小值：容器和 90vw 谁小用谁，防止小屏溢出 */
.container {
  width: min(1080px, 92vw);
  margin: 0 auto;
}

/* max() 取更大值：保证至少 200px */
.sidebar {
  flex: 0 0 max(200px, 20%);
}
```

`clamp(最小值, 理想值, 最大值)` 是移动优先的好搭档：一行替代三个断点，字号在手机上不会小到看不清，在超宽屏上不会大到荒谬。`vw` = 视口宽度的 1%。

**工具三：容器查询（container query）**，`@container`。媒体查询看的是"视口宽度"，容器查询看的是"**父容器**宽度"——这解决了一个长期痛点：同一个卡片组件放在侧栏（300px 宽）和主区（700px 宽）时，它应该长得不一样，但媒体查询只能看到视口，做不到。

```css
/* container.css */
.card-list {
  container-type: inline-size;   /* 声明"我是个容器，按我的宽度算" */
  container-name: cards;
}

.card { display: grid; gap: 8px; }

/* 注意是 @container，不是 @media */
@container cards (min-width: 420px) {
  .card {
    grid-template-columns: 160px 1fr;  /* 宽了之后图文左右排 */
    align-items: center;
  }
}
```

`@container` 在 2023 年进入所有主流浏览器，属于 Baseline 可用（Baseline = 三大引擎都稳定支持的特性标记）。现在用它不算超前，但要知道它是"组件级"工具，整页布局还是媒体查询。

> [!example] 动手 2-5（选做，提前剧透）
> 写完第 13 节的简历页 CSS 之后回来做这个：把 `@media (min-width: 640px)` 那一段删掉，全部换成 `@container` 写在 `main` 上。观察窗口从窄拉宽时行为有什么不同（答案：`@container` 只看 `main` 的宽度，所以你自己拖窗口和侧栏变宽是两回事）。

## 10. CSS 变量：为什么比 Sass 变量强

```css
/* variables.css */
:root {
  /* 全局设计变量，命名用 -- 开头 */
  --brand: #2563eb;
  --brand-dark: #1d4ed8;
  --text: #1f2937;
  --text-muted: #6b7280;
  --bg: #ffffff;
  --bg-soft: #f5f7fa;
  --radius: 12px;
  --space: 16px;
  --shadow: 0 1px 3px rgb(0 0 0 / 0.08), 0 8px 24px rgb(0 0 0 / 0.06);
}

.btn {
  background: var(--brand);
  color: #fff;
  border-radius: var(--radius);
  padding: calc(var(--space) * 0.5) var(--space);
}

/* var() 支持回退值：变量不存在时用第二个参数 */
.btn--ghost {
  background: transparent;
  color: var(--brand, #2563eb);
  border: 1px solid var(--brand);
}

/* 变量可以局部覆盖：只在 .card 子树里生效 */
.card {
  --radius: 16px;
}
```

比 Sass/Less 变量强在哪，一句话：**Sass 变量在编译期就被替换成字面值，浏览器根本不知道它存在；CSS 变量是运行时生效的，能被 JS 实时改，也能继承**。

```js
// 运行时改主题，三行，不需要重新编译
document.documentElement.style.setProperty('--brand', '#e11d48');
```

这就是"暗色模式切换""主题换色"不重新打包的实现方式。另外变量能参与 `calc()`、能在媒体查询/容器查询里覆盖，这些都只有运行时的变量才做得到。

用法纪律：**变量定义在 `:root`，用 `var()` 引用；不要在变量里塞整套样式片段**（比如 `--btn: { ... }` 那种写法），变量只存值。

## 11. 过渡与变换：动画只碰 transform 和 opacity

```css
/* transition.css */
.btn {
  transition: background-color 0.2s ease, transform 0.2s ease;
}
.btn:hover {
  background-color: var(--brand-dark);
  transform: translateY(-2px);   /* 悬停时轻微上浮 */
}

.card {
  transition: box-shadow 0.25s ease, transform 0.25s ease;
}
.card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow);
}
```

`transition: 属性 时长 缓动 延迟`。缓动（timing function）常用 `ease`（默认，两端慢）、`ease-out`（收尾减速，用于进入）、`linear`（匀速）、`cubic-bezier()`（自定义）。注意 `transition` 要写在**基础规则**里，不能写在 `:hover` 里，否则鼠标移出时没有过渡（因为移出时这条规则已经失效了）。这是极高频的坑。

`transform` 的四个常用函数：`translate(x, y)` 平移、`scale(n)` 缩放、`rotate(deg)` 旋转、`skew()` 倾斜。它们**不会影响其他元素的位置**（不触发重排），这是它能做动画的根本原因。

性能这件事要讲清，因为它决定你写不写得出流畅的页面。浏览器渲染一帧分四步：

```text
样式计算 → 布局 layout → 绘制 paint → 合成 composite
```

- 改 `width`、`height`、`margin`、`top/left`、`font-size` → 触发 layout，整页重新算位置，最贵。
- 改 `color`、`background`、`box-shadow` → 触发 paint，重画像素，中等。
- 改 `transform`、`opacity` → **只走合成线程（compositor），不碰 layout 和 paint**，最便宜，能跑 60fps。

所以规矩是：**做动画只动 `transform` 和 `opacity`**。想移动元素，用 `transform: translateX(100px)` 而不是 `left: 100px`；想做淡入淡出，用 `opacity` 而不是 `visibility`。`will-change: transform` 可以提示浏览器提前提层，但别滥用（每层都吃显存）。

## 12. 三个现代选择器：`:has()`、`:is()`、`:where()`

```css
/* modern.css */
/* :has() —— "父选择器"，按子元素反选父元素 */
.card:has(img) {
  grid-template-columns: 160px 1fr;   /* 有图的卡片变左右布局 */
}
.form:has(input:invalid) {
  border-color: #dc2626;              /* 有校验失败项时整个表单描红 */
}

/* :is() —— 分组简写，取括号里最高的权重 */
:is(h1, h2, h3) + p {
  margin-top: 0;    /* 标题后面那段不要上边距 */
}

/* :where() —— 和 :is() 一样，但权重恒为 0，方便被覆盖 */
:where(ul, ol) {
  padding-left: 1.2em;
}
```

`:has()` 在 2023 年底三大引擎全部支持，是 Baseline 可用特性。它最大的价值是把"父元素取决于子元素状态"这类需求从 JS 手里拿回来了——以前"卡片里有图就变布局"必须写 JS 加 class，现在一行 CSS。

`:is()` 和 `:where()` 的区别只在权重：`:is()` 取内部最高权重（`is(#id, p)` = 100），`:where()` 永远是 0。写基础样式重置（reset）用 `:where()`，因为权重为 0，任何后续规则都能轻松覆盖。

## 13. 完整实例：响应式卡片式简历页

拿第 01 章的 `resume.html` 直接用。**HTML 只需加 5 个 class**（其余靠元素选择器和 `id` 就够了）：

```html
<!-- resume.html 需要改动的 5 行 -->
<body class="page">
  <header class="site-header">          <!-- 原来就是 <header>，加 class -->
    <div class="identity"> ... </div>   <!-- 新增一层，包住 h1 + p + img -->
  </header>
  <nav class="site-nav"> ... </nav>     <!-- 加 class -->
  <div class="layout">                  <!-- 新增：把 main 和 aside 包起来 -->
    <main> ... </main>
    <aside class="side"> ... </aside>
  </div>
  <footer class="site-footer"> ... </footer>
</body>
```

CSS 全文（约 130 行）：

```css
/* resume.css */

/* ===== 1. 基础重置 ===== */
*,
*::before,
*::after {
  box-sizing: border-box;          /* 第一行：盒模型统一 */
}

:root {
  --brand: #2563eb;
  --text: #1f2937;
  --muted: #6b7280;
  --bg-soft: #f5f7fa;
  --radius: 14px;
  --shadow: 0 1px 2px rgb(0 0 0 / 0.06), 0 10px 24px rgb(0 0 0 / 0.07);
}

body {
  margin: 0;
  font-family: system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif;
  line-height: 1.7;
  color: var(--text);
  background: #fafbfc;
}

img {
  display: block;
  max-width: 100%;                 /* 图片永不撑破容器 */
  height: auto;
  border-radius: 8px;
}

h1, h2, h3 { line-height: 1.25; margin: 0 0 0.5em; }
h1 { font-size: clamp(1.75rem, 4vw, 2.5rem); }
h2 { font-size: clamp(1.25rem, 2.5vw, 1.6rem); }
h3 { font-size: 1.15rem; }
p  { margin: 0 0 1em; }

a {
  color: var(--brand);
  text-decoration: none;
  transition: color 0.2s ease;
}
a:hover { text-decoration: underline; }

/* ===== 2. 页头：手机纵向堆叠 ===== */
.site-header {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 24px 20px;
  background: #fff;
  border-bottom: 1px solid #e5e7eb;
}

.identity { display: flex; align-items: center; gap: 16px; }
.identity h1 { margin: 0; }
.identity p  { margin: 4px 0 0; color: var(--muted); font-size: 0.95rem; }
.identity img { flex: 0 0 72px; width: 72px; height: 96px; object-fit: cover; }

/* ===== 3. 导航：横向 flex，手机上可换行 ===== */
.site-nav ul {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 20px;                   /* 行间距 8px，列间距 20px */
  list-style: none;
  margin: 0;
  padding: 0;
}
.site-nav a {
  display: inline-block;
  padding: 6px 2px;
  color: var(--muted);
  font-size: 0.95rem;
  border-bottom: 2px solid transparent;
}
.site-nav a:hover { color: var(--brand); border-bottom-color: var(--brand); text-decoration: none; }

/* ===== 4. 主体：默认单列（移动优先） ===== */
.layout {
  display: flex;
  flex-direction: column;          /* 手机上 main 在上、aside 在下 */
  gap: 24px;
  padding: 24px 20px;
  width: min(1080px, 100%);
  margin: 0 auto;
}

main { display: flex; flex-direction: column; gap: 20px; min-width: 0; }

/* 每个 section 变成白卡片 */
main > section {
  background: #fff;
  border-radius: var(--radius);
  padding: 20px;
  box-shadow: var(--shadow);
  scroll-margin-top: 80px;         /* 锚点跳转时给顶部留出空间 */
}

/* 去掉列表默认样式，改成带圆点的自定义列表 */
main > section ul { padding-left: 1.2em; margin: 0; color: var(--text); }
main > section li + li { margin-top: 6px; }

/* 项目经历：每个 article 是一个带左边框的块 */
main article {
  padding: 12px 0 4px 14px;
  border-left: 3px solid var(--brand);
}
main article + article { margin-top: 16px; }

/* 定义列表（联系方式）两列对齐 */
dl { display: grid; grid-template-columns: auto 1fr; gap: 8px 16px; margin: 0; }
dt { color: var(--muted); }
dd { margin: 0; }

/* ===== 5. 侧栏 ===== */
.side {
  background: var(--bg-soft);
  border-radius: var(--radius);
  padding: 20px;
}
.side h2 { font-size: 1.05rem; }

/* ===== 6. 页脚 ===== */
.site-footer {
  padding: 20px;
  text-align: center;
  color: var(--muted);
  font-size: 0.85rem;
  border-top: 1px solid #e5e7eb;
}

/* ===== 7. 平板以上：主体变双列 ===== */
@media (min-width: 768px) {
  .site-header {
    flex-direction: row;           /* logo 与导航左右排 */
    justify-content: space-between;
    align-items: center;
    padding: 20px 32px;
  }
  .layout {
    flex-direction: row;           /* main 与 aside 左右排 */
    align-items: flex-start;       /* 侧栏不跟着拉高 */
    padding: 32px 24px;
  }
  main { flex: 1; }
  .side { flex: 0 0 260px; position: sticky; top: 24px; }  /* 侧栏吸顶 */
}

/* ===== 8. 桌面：字号与留白再放大一档 ===== */
@media (min-width: 1200px) {
  .layout { gap: 32px; }
  main > section { padding: 28px; }
  .side { flex: 0 0 300px; }
}

/* ===== 9. 尊重系统"减少动效"偏好 ===== */
@media (prefers-reduced-motion: reduce) {
  * { transition: none !important; animation: none !important; }
}
```

写完打开看三件事：手机宽度（F12 切设备）下是单列，`768px` 以上变成"左内容 + 右侧栏"，滚到下面侧栏粘在顶部。如果侧栏没粘住，检查 `.layout` 是不是 `align-items: flex-start`——默认的 `stretch` 会把 `.side` 拉整列高，`sticky` 就没有可移动的空间了。

> [!example] 动手 2-1：居中三件套
> 建 `center.html`，写三个 200×200 的方块，分别用三种方式水平垂直居中：① flex（`justify-content + align-items`）；② grid（`place-items: center`）；③ absolute + `transform: translate(-50%, -50%)`。
>
> **验收标准**：
> - [ ] 三种都真居中（用 F12 量上下左右间距相等）
> - [ ] 第三种能说清 `top: 50%` 和 `translate(-50%)` 各解决什么（一个定位左上角，一个回退自身一半）
> - [ ] 缩窄窗口，三个方块都不跑偏

> [!example] 动手 2-2：导航栏
> 写一个吸顶导航：左边 logo 文字，右边 4 个菜单项，悬停有下划线过渡，滚动时固定在顶部。手机宽度下菜单折成两行不溢出。
>
> **验收标准**：
> - [ ] 用 `position: sticky; top: 0;` 实现吸顶，滚动时不闪
> - [ ] 菜单用 `nav > ul > li > a` 结构，`list-style: none`
> - [ ] 悬停时下划线颜色有 `0.2s` 过渡，鼠标移出也平滑（说明 transition 写在基础规则里）
> - [ ] `375px` 宽度下无横向滚动条

> [!example] 动手 2-3：卡片网格
> 用 `repeat(auto-fit, minmax(260px, 1fr))` 做一屏 6 张卡片，每张卡片右上角有一个绝对定位的"NEW"角标。
>
> **验收标准**：
> - [ ] 拖动窗口宽度，列数自动从 1 变到 2、3、4，不用媒体查询
> - [ ] 角标贴住卡片右上角（说明 `.card` 有 `position: relative`）
> - [ ] 卡片悬停时上浮 4px + 阴影加深，过渡 `0.25s`
> - [ ] 把 `auto-fit` 改成 `auto-fill`，说清画面差别

> [!example] 动手 2-4：响应式断点改造
> 把第 13 节的 `resume.css` 改成"桌面优先"（默认桌面 + `max-width` 媒体查询往下收），然后对比两者：哪一个的覆盖规则更少、更容易读懂。
>
> **验收标准**：
> - [ ] 两版最终视觉效果一致
> - [ ] 能说出移动优先省掉了哪些重复声明
> - [ ] 笔记里写下你自己的结论（推荐移动优先，理由是默认样式即手机样式，覆盖是"加"而不是"退"）

## 14. 本章小结

| 要点 | 一句话 |
|---|---|
| 引入 | 外部 `.css` + `<link>`；行内样式只用于 JS 算出的动态值 |
| 权重 | id 100 / class 10 / 标签 1，按位比较不进位；`!important` 别用 |
| 盒模型 | 第一行永远写 `* { box-sizing: border-box }` |
| display | block/inline/inline-block/none；`display: flex` 同时切换"外层块级 + 内层 flex 布局" |
| Flex | 一维；`justify-content` 主轴、`align-items` 交叉轴、`gap` 隔开、`flex: 1` 吃剩余 |
| Grid | 二维；`repeat(auto-fit, minmax(260px, 1fr))` 是自适应网格万能公式 |
| position | absolute 找最近的非 static 祖先；sticky 要 `top` + 父容器够高 |
| 响应式 | 移动优先 + `min-width` 断点 + `clamp()`；组件级用 `@container` |
| 变量 | `--x` + `var()`，运行时可变（Sass 变量编译期就没了） |
| 动画 | 只动 `transform` / `opacity`，才走合成层不重排 |

## 15. 自测题（8 题，含 2 道排错题）

**1.** 下面哪个选择器权重最高？
A. `#main p`　B. `.note.note--bold`　C. `main .note p`　D. `p + p`

**2.** 元素设了 `width: 300px; padding: 20px; border: 1px solid`，默认盒模型下它横向占多少？
A. 300px　B. 320px　C. 342px　D. 302px

**3.** 容器 `display: flex; flex-direction: column;` 时，水平居中用哪个属性？
A. `justify-content: center`　B. `align-items: center`　C. `text-align: center`　D. `margin: auto` 就行

**4.** 绝对定位元素的参照系是？
A. 永远是视口
B. 永远是父元素
C. 最近的 `position` 不为 `static` 的祖先
D. 最近的 `position: relative` 的祖先

**5.**（排错）下面的 CSS 为什么没让 span 变高？

```css
.box span {
  width: 200px;
  height: 100px;
  background: #eee;
}
```

A. 选择器权重不够
B. `span` 是行内元素，宽高无效，需要 `display: inline-block` 或 `block`
C. 少了 `!important`
D. `background` 会覆盖高度

**6.**（排错）`.card__badge` 设了 `position: absolute; top: 8px; right: 8px;`，结果它跑到了页面右上角而不是卡片右上角。原因是？
A. `top`/`right` 写反了
B. `.card` 没有 `position: relative`，于是参照系变成了视口/初始包含块
C. `.card` 需要 `overflow: hidden`
D. 角标需要 `z-index`

**7.** 想让一个 `.btn` 悬停时变色的过渡平滑，`transition` 应该写在哪？
A. `:hover` 规则里
B. 基础 `.btn` 规则里
C. 两处都要写
D. 只能用 `@keyframes`

**8.**（开放题）你有 6 张卡片，希望"手机上 1 列、平板 2 列、桌面 3 列"。给出两种实现（一种用媒体查询，一种不用），并说明各自适合什么情况。

<details>
<summary>点击查看答案</summary>

1. **A** —— A = (1,0,1) = 101；B = (0,2,0) = 20；C = (0,1,2) = 12；D = (0,0,2) = 2。id 高位直接赢。
2. **C** —— `content-box` 下实际宽度 = 300 + 20×2 + 1×2 = 342px。这就是 `border-box` 该成为第一行的原因。
3. **B** —— `flex-direction: column` 把主轴变成竖直，交叉轴变成水平，所以水平居中归 `align-items`。
4. **C** —— 注意 D 错在"必须是 `relative`"：`absolute`、`fixed`、`sticky` 也会成为参照系。常见误区是把"子绝父相"当成语法要求，它只是习惯做法。
5. **B** —— 行内元素宽高无效。改 `display: inline-block`（保留行内排列）或 `block`（独占一行）。
6. **B** —— 忘了给父元素建立参照系。补 `.card { position: relative; }`，且 `relative` 不写偏移量时自己不动。
7. **B** —— 写在基础规则里。写在 `:hover` 里只能"进入"时过渡，"移出"时 `:hover` 失效，过渡也跟着消失，会看到生硬跳变。
8. **开放题** —— ① 媒体查询：默认 1 列，`@media (min-width: 640px)` 改 2 列，`@media (min-width: 1024px)` 改 3 列；适合"列数需要精确控制、和整体页面版式绑定"的场景。② `grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));` 一行搞定；适合卡片数量不定、希望容器多宽就自动排几列的组件库式写法。差别在于：媒体查询看视口、结果可预测；`auto-fit` 看容器，更灵活但列数不由你说了算（要精确控制就用媒体查询）。

</details>

## 16. 卡住了怎么办

| 现象 | 原因 | 解法 |
|---|---|---|
| CSS 一行都没生效 | `link` 的 `href` 路径错 / 文件名大小写不一致 / 忘了 `rel="stylesheet"` | F12 → Network 看 `.css` 是否 404；确认 `<link rel="stylesheet" href="./css/resume.css">` |
| 某条规则被划掉了 | 权重更低，或被后面的同权重规则覆盖 | Styles 面板看赢家在哪一行，别急着加 `!important` |
| 三栏排不下一行，总是掉下去 | `box-sizing` 是 `content-box`，padding 撑宽了；或子项有 margin | 第一行加 `box-sizing: border-box`，并用父容器 `gap` 代替子项 margin |
| 盒子高度塌成 0 | 子元素全浮动了或全是绝对定位，父元素没有内容撑高 | 换 flex/grid 布局，别用 float；或给父元素 `display: flow-root` |
| 绝对定位飞到页面左上/右上角 | 祖先没有非 static 定位 | 给参照父元素加 `position: relative` |
| 手机上出现横向滚动条 | 某元素超宽（图片、`100vw`、长英文单词、padding 撑破） | `img { max-width: 100% }`；`body { overflow-x: hidden }` 只能遮住问题，优先查元素宽度 |
| `position: sticky` 不粘 | 没写 `top`；或父容器高度等于元素高度；或父级有 `overflow: hidden` | 补 `top: 0`，检查祖先链上的 `overflow` 和高度 |
| 过渡动画一顿一顿 | 动了 `width`/`top`/`margin`，触发 layout | 换成 `transform` 和 `opacity` |

## 17. 延伸

1. 下一章：[[03-JavaScript：语言核心]] —— 页面结构（01）和样式（02）都有了，接下来让页面能算、能响应。
2. Flexbox Froggy：一个把 flex 属性做成关卡的小游戏，20 分钟能过完，比看文档快。
3. MDN 的 "CSS layout" 与 "Container queries" 章节，遇到 `@container`、`subgrid`、`aspect-ratio` 这类新特性时以它为准。
   > [!tip] 英语学习顺带
   > `flex`, `grid`, `gap`, `inline`, `inherit`, `cascade`, `container` 这些词在四级阅读里都不算生词，但放到 CSS 语境里意思会偏。读英文文档时注意 "declaration"（声明，指 `color: red;` 这一整条）和 "property"（属性，指 `color`）的区别，这两个词在规范里严格区分。
