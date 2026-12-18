---
title: HTML：语义与结构
chapter: 1
tags: [前端, HTML, 语义化]
预计学时: 4h
难度: ★☆☆☆☆
前置: [[00-环境准备与学习方法]]
延伸: "[[02-CSS：布局与样式]]"
---

# 01 · HTML：语义与结构

> [!abstract] 本章你会得到什么
> - 手写一份 70 行左右、不带一行 CSS 也结构清楚的个人简历页，浏览器解析零警告。
> - 看到任意网页，能大致画出它的 DOM 树——这是第 04 章用 JS 操作页面的地基。
> - 把一堆 `<div class="box1">` 改写成 `header/nav/main/article/aside/footer`，让代码自己说明结构。
> - 写出一份带 `label` 关联、能真正提交的表单，并知道什么场景下绝对不能用 `table` 做布局。

## 0. 先破一个误区

你以前写 HTML 大概是这样：能显示就行，全靠 `<div>` 加 class 堆，字号用 `<h1>` 硬顶，间距靠 `<br>` 敲。这个习惯不会让你"暂时跑得通"，它会在三个地方持续收利息：读屏软件念不出结构，搜索引擎抓不到重点，你自己两周后回来重构时对着 40 个 `div` 找不着北。

HTML 不是"给样式打标签"，是**给内容标注角色**。浏览器、读屏器、搜索引擎、AI 抓取器，全都只认这个角色，不认你的 class 叫 `red-title` 还是 `title-red`。

第二个误区更常见：以为 HTML 是"简单版编程语言"。不是——它没有变量、没有循环、没有 if，**只描述结构**，逻辑在第 03 章。

另外，`section`、`article`、`aside` 这些词在英文文档和四级阅读里出现的频率很高，本章的术语第一次出现都给了中英对照，顺手记下来。

## 1. HTML 是什么，浏览器怎么消化它

HTML（HyperText Markup Language，超文本标记语言）就是一份纯文本，用尖括号里的**标签（tag）**给文本分段、定性。标签基本成对：开始标签 `<p>`、结束标签 `</p>`，中间是内容。少数是自闭合的（`<img>`、`<br>`、`<hr>`、`<input>`）。

浏览器从服务器拿到 `.html` 文件之后的动作，和你用 C 读一个文本文件再按行解析，本质是同一条流水线，只是最后一步不一样：

1. 字节 → 按 `charset` 解码成字符（这一步选错编码就是乱码，等价于你用 `fread` 读到 GBK 却按 UTF-8 打印）。
2. 词法分析，切成一个个 token（开始标签、属性、文本、结束标签）。
3. 每个 token 变成一个节点（node）。
4. 按嵌套关系把节点拼成一棵树——**DOM 树**（Document Object Model，文档对象模型）。

给个具体例子。你写：

```html
<!-- tree.html -->
<body>
  <h1>我的简历</h1>
  <p>嵌入式方向</p>
  <ul>
    <li>C 语言</li>
    <li>Linux</li>
  </ul>
</body>
```

浏览器内存里长这样（缩进表示父子）：

```text
document
└── html
    ├── head
    └── body
        ├── h1
        │   └── "我的简历"        ← 文本节点
        ├── p
        │   └── "嵌入式方向"
        └── ul
            ├── li
            │   └── "C 语言"
            └── li
                └── "Linux"
```

注意两件事：一是 `<head>` 你没写，浏览器也会自动补上；二是文本本身也是节点。这棵树的每个节点都有父子兄弟关系，第 04 章的 `document.querySelector('.card')`、`el.parentElement`、`el.appendChild()` 全是在这棵树上做"查找"和"插入"，难度和你写链表插入差不多，只是 API 换了名字。

> [!tip] 现在就做（2 分钟）
> 随便打开一个网页，按 F12 → 选 Elements 面板。看到的就是解析后的 DOM 树。
> 再右键 → "查看网页源代码"。这两者**经常不一样**：源码是你写的原文，Elements 里是 JS 跑完、浏览器修正过的结果（比如 `<table>` 里漏了 `<tbody>`，浏览器会自动补一个）。这个差异在第 03、04 章会反复出现。

## 2. 文档骨架：这五个东西一个都别省

任何页面从这份骨架开始。逐行解释在代码后面。

```html
<!-- skeleton.html -->
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>我的简历</title>
</head>
<body>
  <h1>这里放给人看的内容</h1>
</body>
</html>
```

`<!DOCTYPE html>`：告诉浏览器"用标准模式（standards mode）渲染"。漏了它，浏览器会退回**怪异模式（quirks mode）**，那里面藏着 1998 年的盒模型规则——第 02 章你会看到，`width` 到底含不含 padding 会因为这个开关而变。所以这行不是装饰，它决定了后面所有布局的算法基线。

`<html lang="zh-CN">`：整个文档的根节点。`lang` 是给机器的提示：读屏软件用它选中文发音引擎，浏览器用它决定要不要弹翻译条，搜索引擎用它判断语种。中文页面不写 `lang`，读屏器可能用英文音库念你的中文。

`<head>`：不显示在页面上的部分，装的是"关于这个文档的元信息（metadata）"。里面最关键的三行：
- `<meta charset="UTF-8">`：编码声明，且必须出现在前 1024 字节内。写成 `<meta charset="gbk">` 而文件实际是 UTF-8，中文就变乱码——和你在 Linux 上 `iconv` 转错方向是同一类事故。
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">`：告诉手机浏览器"布局宽度等于设备宽度，不要缩放"。**没有这一行，第 02 章写的所有响应式媒体查询在手机上全部失效**，因为手机默认会假装自己有 980px 宽。
- `<title>`：标签页上的字，也是搜索引擎结果的标题、收藏夹里的名字。写"我的简历"而不是"页面1"。

`<body>`：所有可见内容的家。

> [!warning] 一个真实报错
> 页面中文全是 `æˆ‘çš„ç®€åŽ†` 这种乱码 —— 不是字体问题，是编码声明丢了或写错了。检查 `<meta charset>` 是否在 `<head>` 最前面、文件是否真的存成 UTF-8。

## 3. 常用标签全景：你 90% 的时间只用这十几个

| 标签 | 语义 | 一句话提醒 |
|---|---|---|
| `h1`–`h6` | 六级标题 | `h1` 一页只放一个主标题；标题层级不等于字号 |
| `p` | 段落 | 语义是"一段文字"，不是"换行" |
| `ul` / `ol` / `li` | 无序/有序列表 | 导航栏、标签云本质都是列表 |
| `a` | 链接（anchor） | `href` 必写，`target` 慎用 |
| `img` | 图片 | `alt` 不是可选项（下面细讲） |
| `strong` / `em` | 重要 / 强调 | 不是"加粗/斜体"，那是 CSS 的事 |
| `br` / `hr` | 换行 / 主题转换 | 滥用警告，见 3.3 |
| `span` | 行内容器 | 没语义，纯为了挂样式或包一段文字 |
| `div` | 块级容器 | 没语义，只在"别无更合适标签"时用 |

### 3.1 标题：别拿它调字号

`h1`→`h6` 表达的是**内容层级**：`h1` 是整页主题，`h2` 是它的子章节，`h3` 再下一层。浏览器给每一级配了默认字号，所以你以前想"字大一点"就上 `h1`、想"字小一点"就上 `h5`，这是把结构当样式用。后果：读屏软件用标题层级生成"页面大纲"，你的大纲会变成一锅粥；搜索引擎也按这个判断内容重要性。

规矩很简单：**按层级用，字号交给 CSS（第 02 章）**。层级不要跳级——`h2` 下面直接 `h4` 是坏味道。

### 3.2 段落与列表

`<p>` 包一段话。浏览器默认在段落上下给外边距，这就是你没写任何 CSS 也看着"像段落"的原因。注意 `<p>` 里不能嵌套块级元素（比如 `<div>`），浏览器会自动帮你闭合，DOM 树就和你想的不一样了。

列表三种：
- `<ul>`（unordered list，无序）：项之间没有先后，导航、技能点、标签。
- `<ol>`（ordered list，有序）：有顺序，操作步骤、排行榜。
- `<dl>`（description list，描述列表）：术语 + 解释，`<dt>` 是词、`<dd>` 是解释。写"名词解释""参数表"时很合适，用得不多但用对了很好读。

`<li>` 只能直接放在 `ul`/`ol` 里。这是硬语法，不是风格问题。

### 3.3 链接：`a` 的两个属性要讲清

```html
<!-- links.html -->
<!-- 1. 站内相对路径 -->
<a href="./about.html">关于我</a>

<!-- 2. 同一页锚点，跳到 id="skills" 的元素 -->
<a href="#skills">跳到技能</a>

<!-- 3. 新标签页打开，必须配 rel -->
<a href="https://developer.mozilla.org/zh-CN/" target="_blank" rel="noopener noreferrer">MDN 中文</a>

<!-- 4. 邮件 / 电话 -->
<a href="mailto:me@example.com">发邮件</a>
<a href="tel:+8613800000000">打电话</a>
```

`target="_blank"` 必须配 `rel="noopener noreferrer"`，原因是安全而不是风格：新打开的页面能通过 `window.opener` 把**你的**页面导航到钓鱼站（这叫 tabnabbing）。现代浏览器对 `target="_blank"` 默认已经加了 `noopener`，但这不是你省掉 `rel` 的理由——手机上还有一圈旧内核。

另外一个常见错误：`<a href="javascript:void(0)">`。想做一个"点了触发 JS"的按钮，用 `<button>`，别用假链接，见 6.4。

### 3.4 图片：`alt` 到底写给谁看

```html
<!-- img.html -->
<!-- 有信息量的图：alt 写"这张图表达了什么" -->
<img src="./img/cert.jpg" alt="2026 年蓝桥杯嵌入式组省赛二等奖证书" width="640" height="420">

<!-- 纯装饰图：alt 留空字符串，不是省略 -->
<img src="./img/line-deco.svg" alt="">

<!-- 需要懒加载的长页面 -->
<img src="./img/board.jpg" alt="K230 庐山派开发板正视图" loading="lazy" width="800" height="600">
```

`alt`（alternative text，替代文本）有三个用途，按重要性排：① 图片加载失败时显示这段文字（弱网、路径写错时你自己最需要它）；② 读屏软件念出来，这是可访问性（accessibility，常缩写 a11y）的硬要求；③ 搜索引擎靠它理解图片内容。

写 `alt="图片"`、`alt="img_001"` 等于没写。装饰性图片写 `alt=""`（空字符串），读屏器会直接跳过它——这跟"忘了写 alt"是两种完全不同的意思，别混。

`width` / `height` 属性不是用来"调大小"的（那是 CSS），它的作用是**告诉浏览器提前留出位置**，避免图片加载完页面往下跳（这个跳动有个指标叫 CLS）。养成习惯写上。

### 3.5 `<br>` 和 `<hr>`：两个最容易被滥用的标签

`<br>` 的语义是"这段内容本身需要换行"——诗的分行、邮寄地址的多行、代码注释里的换行。它**不是**"我想让两段之间空一行"。你以前连打三个 `<br>` 制造间距，那是在用结构标签做排版，第 02 章一个 `margin` 就能替掉，而且响应式时不会失控。

`<hr>` 的语义是"主题发生了转换"（原文是 horizontal rule，但它现在的语义是 thematic break），不是"画一条分割线"。想要一条装饰线，用 CSS 的 `border`。

判断标准一句话：**如果这段内容复制到纯文本环境里，这个换行/分隔还有意义，就用 `<br>`/`<hr>`；只是视觉需要，交给 CSS。**

## 4. 块级 vs 行内：一句话判断，别背术语

只要问自己一个问题：**它是不是自己占满一整行？**

- 占 → **块级元素（block）**：`div`、`p`、`h1`–`h6`、`ul`、`ol`、`li`、`section`、`article`、`header`、`footer`、`form`、`table`、`hr`。
- 不占，能和别的元素挤在同一行 → **行内元素（inline）**：`a`、`span`、`strong`、`em`、`img`、`input`、`label`、`br`。

写成代码立刻能看出差别：

```html
<!-- block-inline.html -->
<!-- 三个 div：各占一行，纵向堆叠 -->
<div>第一块</div>
<div>第二块</div>
<div>第三块</div>

<!-- 三个 span：横着挤在一行，直到没地方才折行 -->
<span>第一段</span><span>第二段</span><span>第三段</span>
```

两个坑得提前说：

1. **`img` 是行内元素，但它有宽高**。所以一行里放几张图会横向排列，同时图片底边还会出现几像素的"缝隙"（因为行内元素按文字基线对齐）。第 02 章讲 `display: block` 和 `vertical-align` 时你会再遇到它。
2. **行内元素设 `width`/`height` 无效，上下 `margin` 也不撑开布局**。你写 `span { height: 100px }` 没反应，不是你 CSS 写错了，是它天生如此。

这块知识是第 02 章 `display` 的入口。现在只要记住判断方法：占不占整行。

## 5. 语义化：给内容贴正确的角色标签

**语义化（semantic markup）**的定义：标签名要说明"这块内容是什么角色"，而不是"这块内容长什么样"。HTML5 给了六个专门干这事的标签：

| 标签 | 角色 | 判断标准 | 数量限制 |
|---|---|---|---|
| `header` | 页头/区块头 | 放 logo、标题、搜索框、导航 | 可多个（每个 `article` 内部也能有） |
| `nav` | 导航 | 一组"跳转到别处"的主要链接 | 可多个，但只给主要导航用 |
| `main` | 主体内容 | 去掉页头页脚后，这页**独有**的内容 | **一页只能一个** |
| `article` | 独立内容单元 | 整块拿出去单独发也讲得通：一篇文、一条评论、一张卡片 | 可多个 |
| `section` | 章节 | 需要一个小标题的"段"，通常带 `h2`/`h3` | 可多个 |
| `aside` | 附属内容 | 相关内容但不是主干：侧栏、广告、作者简介、相关阅读 | 可多个 |
| `footer` | 页脚/区块脚 | 版权、备案号、联系方式 | 可多个 |

三个最容易搞混的判断：

- **`article` vs `section`**：能不能独立发布？能 → `article`；不能、只是这篇文章里的一节 → `section`。`section` 里没有标题，基本就该换成 `div`。
- **`main` vs `div`**：`main` 一页一个，是"这页的核心"；`div` 是"我实在找不到语义了"。
- **`nav` 不是"所有链接"**：正文里的一堆链接不叫 `nav`。`nav` 是导航区。

**新闻页骨架对比图**。左边是"div 流"（你以前的写法），右边是语义化写法。同样的内容，同样的渲染效果，右边的结构自己会说话：

```text
【div 流】                          【语义化】
body                                body
├── div .top                        ├── header
│   ├── div .logo → 站名             │   ├── a      → 站名/logo
│   └── div .menu                    │   └── nav
│       └── div × 4 → 首页/科技/…    │       └── ul > li × 4 → 首页/科技/…
├── div .wrap                        ├── main
│   ├── div .article                 │   ├── article
│   │   ├── div .title → 标题        │   │   ├── h1        → 标题
│   │   ├── div .text → 正文         │   │   ├── p         → 正文
│   │   └── div .text → 正文         │   │   └── p         → 正文
│   └── div .side                    │   └── aside
│       └── div .box → 相关阅读      │       └── section > h2 + ul → 相关阅读
└── div .bottom                      └── footer
    └── div → 版权                       └── p → 版权
```

右边的好处是具体的，不是"更优雅"这种空话：

1. 读屏软件能在页面上提供"跳到主内容"（skip to main content）的快捷键，靠的就是 `main`/`nav` 这些角色。
2. 你写 CSS 时可以直接 `header { ... }`、`nav ul { ... }`，少发明 10 个 class 名，第 02 章会感谢你现在。
3. 第 05 章 Vue 组件化时，组件根元素写 `header`/`article` 比 `div` 更容易判断边界。
4. 面试真题："语义化标签有什么用"——答"结构和样式分离、可访问性、可维护性、SEO"，别只答"好维护"。

> [!warning] 语义化不是"一个 div 都不能用"
> 为了布局方便包一层 `div` 完全正常。语义化针对的是**内容块**，不是每个容器。判据只有一个：这个块在内容上有没有角色？没有就是 `div`。

## 6. 表单：唯一需要"用户输入"的结构

表单（form）是页面唯一能把数据送回服务器的东西。第 04 章你会用 JS 手动取值，但在那之前先把它写对。

### 6.1 form 与提交方式

```html
<!-- form-basic.html -->
<form action="/api/resume" method="post">
  <!-- 表单项放这儿 -->
  <button type="submit">提交</button>
</form>
```

`action` 是提交地址（相对路径就行，见第 9 节），`method` 只有两个常用值：`get` 把数据拼在 URL 后面（`?name=x&age=1`），能被收藏、能被浏览器历史记录、**不适合敏感数据且长度有限**；`post` 把数据放在请求体里。注册、上传一律 `post`。

### 6.2 input 的各种 type

| `type` | 用途 | 白捡的好处 |
|---|---|---|
| `text` | 单行文本 | — |
| `password` | 密码 | 输入显示成圆点 |
| `email` | 邮箱 | 手机弹英文字母键盘 + 基础格式校验 |
| `tel` | 电话 | 手机弹数字键盘（不校验格式，格式靠 `pattern`） |
| `number` | 数字 | 上下箭头、可用 `min`/`max`/`step` |
| `date` | 日期 | 系统日期选择器，值固定是 `YYYY-MM-DD` |
| `url` | 网址 | 手机键盘带 `.com` 键 |
| `search` | 搜索框 | 部分浏览器给小叉号 |
| `checkbox` | 多选 | 同一 `name` 可多选 |
| `radio` | 单选 | **同一 `name` 才互斥** |
| `file` | 上传 | `accept`、`multiple` |
| `hidden` | 隐藏字段 | 传 id 之类的上下文 |
| `submit` | 提交按钮 | 一般直接用 `<button>` 代替 |

两个必须记住的细节：

1. **没有 `name` 属性的输入项不会被提交**。浏览器只收集有 `name` 的控件。这是新手最常见的"后端说没收到数据"的原因。
2. `placeholder` 不是标签。它是灰字提示，输入就消失，读屏器对它的依赖有限，也不能替代说明文字。

常用校验属性顺手写上：`required`（必填）、`pattern="^\d{11}$"`（正则）、`minlength`/`maxlength`、`min`/`max`、`autocomplete="email"`（让浏览器自动填充，用户体验差得远）。

```html
<!-- inputs.html -->
<label for="email">邮箱</label>
<input id="email" name="email" type="email" required placeholder="you@example.com">

<label for="phone">手机号</label>
<input id="phone" name="phone" type="tel" pattern="^1\d{10}$" placeholder="11 位手机号">

<!-- radio：name 相同才互斥 -->
<p>学历</p>
<label><input type="radio" name="degree" value="junior" checked> 专科</label>
<label><input type="radio" name="degree" value="bachelor"> 本科</label>
```

### 6.3 label 为什么重要

`<label>` 有两个作用，第二个经常被忽略：

1. **可访问性**：读屏器念到输入框时，会先念它的 label。没有 label 的输入框，读屏用户只能听到"编辑框"。
2. **点击区域**：点了 label，焦点会跳到它关联的输入框；点 label 也能切换 checkbox/radio。手机上手指不精准时，这让可用面积从 16px 变成整行。

两种关联写法，选一种：

```html
<!-- 写法 A：for 指向 id（推荐，结构清楚） -->
<label for="username">用户名</label>
<input id="username" name="username">

<!-- 写法 B：label 包住 input（不用 id，适合紧凑布局） -->
<label>用户名 <input name="username"></label>
```

`for` 的值必须是**某个元素的 `id`**，写错了不报错，只是点了没反应——这属于"静默失败"，最难查。

### 6.4 select / textarea / button

```html
<!-- controls.html -->
<label for="city">城市</label>
<select id="city" name="city">
  <option value="">请选择</option>
  <option value="bj" selected>北京</option>
  <option value="sh">上海</option>
</select>

<label for="intro">自我介绍</label>
<textarea id="intro" name="intro" rows="5" placeholder="200 字以内"></textarea>

<button type="submit">提交</button>
<button type="button" onclick="console.log('只是触发 JS')">预览</button>
<button type="reset">重置</button>
```

`textarea` 的值写在标签中间，**不是** `value` 属性；`rows` 是初始高度（行数），实际尺寸还是 CSS 管。

`<button>` 的 `type`：在 `<form>` 内部，**不写 `type` 默认就是 `submit`**。所以"我只是想加个普通按钮触发 JS"，结果一按整个表单提交、页面刷新，就是漏了 `type="button"`。这个坑第 04 章必踩，现在先记住。

顺带记一个：需要把一组相关控件框起来（比如一组 radio），用 `<fieldset>` + `<legend>`，读屏器会把 legend 当成这组的组名念出来。

## 7. 表格：只在"真是二维数据"时用

```html
<!-- table.html -->
<table>
  <caption>2026 年秋季学期成绩</caption>
  <thead>
    <tr>
      <th scope="col">课程</th>
      <th scope="col">学分</th>
      <th scope="col">成绩</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">高等数学</th>
      <td>5</td>
      <td>88</td>
    </tr>
    <tr>
      <th scope="row">C 语言程序设计</th>
      <td>3</td>
      <td>92</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row">合计</th>
      <td>8</td>
      <td>—</td>
    </tr>
  </tfoot>
</table>
```

结构要点：`thead`/`tbody`/`tfoot` 划出表头、表体、表尾（即使不写，浏览器也会自动补 `tbody`，这就是第 1 节说的"源码 ≠ DOM"的例子）；`th` 是表头单元格，`td` 是数据单元格；`scope="col"` / `scope="row"` 告诉读屏器"这个表头管一列/管一行"；`<caption>` 是表格标题，比在表格上面放个 `h3` 更正确。

**什么时候不该用表格**：整页布局。用 `table` 排版（`<td>` 当列、`<tr>` 当行）是 2000 年前后的做法，问题是：HTML 语义完全错乱、DOM 层级深、屏幕阅读器会把它当数据表逐格念、改一个间距要在几十个 `td` 上动手。今天用 Flexbox / Grid，第 02 章就讲。

**什么时候该用**：成绩单、价格对比、参数规格、矩阵——**行和列都有意义**的二维数据。判断一句话：你看着这张表会说"第 X 行第 Y 列"吗？会，就用 `table`。

## 8. 属性三兄弟：id / class / data-*

```html
<!-- attrs.html -->
<section id="skills" class="card card--highlight" data-level="advanced" data-user-id="42">
  <h2>技能</h2>
</section>
```

- **`id`**：整页唯一，一个元素只能有一个。三个用途：页内锚点（`<a href="#skills">`）、`label for` 关联、JS 精确取值（`document.getElementById`）。别用 id 写样式——它会把手里的样式权重拉到很高，第 02 章算优先级时你会明白为什么这是自找麻烦。
- **`class`**：可重复，一个元素可以有多个，空格分隔。**样式主要靠它**。命名习惯（BEM 之类）在第 02 章讲，现在只要做到"名字说明用途"。
- **`data-*`**：自定义数据属性（custom data attribute）。HTML 允许你往元素上挂任意 `data-` 开头的数据，JS 里通过 `el.dataset` 读：`data-user-id="42"` → `el.dataset.userId === "42"`（注意连字符转驼峰，且**值永远是字符串**）。这是第 04 章做"点击卡片，拿到这张卡片的 id"的标准做法，比把数据塞进 `id` 里干净得多。

## 9. 路径：对你来说就是 Linux 路径

你已经会 `cd ..`、`cd /`、`./`，HTML 里的路径规则几乎一样，只有一个差别值得强调：Web 里的 `/` 指**站点根目录**，不是磁盘根。

| 写法 | 名字 | 含义 | 类比 |
|---|---|---|---|
| `./img/a.png` | 相对路径 | 当前文件所在目录下的 `img/a.png` | `./a.out` |
| `../img/a.png` | 相对路径 | 上一级目录下的 `img/a.png` | `cd ..` 再进 `img` |
| `img/a.png` | 相对路径 | 同上，`./` 可省 | — |
| `/img/a.png` | 绝对路径（站点根相对） | 从网站根目录算起 | 以 `/` 开头的路径 |
| `https://x.com/a.png` | 完整 URL | 外站资源 | — |

只有一个例外：`file:///home/you/site/index.html` 这种本地文件路径在你自己电脑上能打开，**一部署就废**，因为服务器上没有 `/home/you`。所以永远用相对路径或站点根路径。

## 10. 注释与实体字符

注释（comment）写法：

```html
<!-- 这是注释，浏览器解析时直接丢掉，不生成节点 -->
<!-- 多行注释也这么写，没有 /* */ -->
```

`<!-- -->` 里不能出现 `--`。别用它：藏密码（源码人人可见）、注释掉大段代码当"备份"（用 Git，第 06 章）、写 TODO 给未来的自己（可以，但别指望它有条目化）。

**实体字符（character entity）**：HTML 里 `<` 有特殊含义（标签开始），所以要显示它本身，得用转义序列：

| 想显示 | 写法 | 名字 |
|---|---|---|
| `<` | `&lt;` | less than |
| `>` | `&gt;` | greater than |
| `&` | `&amp;` | ampersand |
| `"` | `&quot;` | quote |
| 不换行空格 | `&nbsp;` | non-breaking space |
| `©` | `&copy;` 或 `&#169;` | copyright |
| `×` | `&times;` | 乘号 |

`&` 是最容易忘的：写 `A & B` 大多数时候浏览器会容错，但在 URL 参数、`src` 里就会出事，规范要求一律 `&amp;`。`&nbsp;` 要克制——它是"不许在这里断行"的空格，滥用会让长段落没法自动折行，手机上直接溢出。

实体只在需要显示代码片段、数学符号（`&lt;`、`&le;`）时才登场——知道 `<` 和 `&` 必须转义就够了。

## 11. 完整实例：个人简历页（无 CSS，纯结构）

这份代码对应**动手 1-3**。现在别急着美化，先保证结构正确——第 02 章你会拿它当 CSS 的靶子。

```html
<!-- resume.html -->
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>张明 · 嵌入式开发 · 个人简历</title>
</head>
<body>

  <header>
    <h1>张明</h1>
    <p>嵌入式软件开发方向 · 2026 届专升本在读</p>
    <img src="./img/avatar.jpg" alt="张明的证件照" width="120" height="160">
  </header>

  <nav>
    <ul>
      <li><a href="#about">个人简介</a></li>
      <li><a href="#skills">技能</a></li>
      <li><a href="#projects">项目</a></li>
      <li><a href="#contact">联系我</a></li>
    </ul>
  </nav>

  <main>
    <section id="about">
      <h2>个人简介</h2>
      <p>专科阶段学习电子信息工程技术，熟悉 8051 内核单片机开发，
         具备 Linux 常用命令与网络协议基础，正在系统学习前端与边缘视觉。</p>
    </section>

    <section id="skills">
      <h2>技能</h2>
      <ul>
        <li><strong>C 语言</strong>：指针、结构体、位操作</li>
        <li><strong>单片机</strong>：STC51 最小系统、串口、定时器、I2C</li>
        <li><strong>Linux</strong>：常用命令、gcc、make、Git 基础</li>
        <li><strong>前端</strong>：HTML 语义化结构（进行中）</li>
      </ul>
    </section>

    <section id="projects">
      <h2>项目经历</h2>

      <article>
        <h3>基于 STC51 的温湿度采集终端</h3>
        <p>用 DHT11 采集温湿度，通过 1602 液晶显示，串口上传至上位机。</p>
        <p>负责：硬件焊接、驱动编写、串口协议设计。</p>
      </article>

      <article>
        <h3>基于 ESP32-S3 的人脸检测演示</h3>
        <p>使用官方 ESP-WHO 框架跑 MTMN 模型，检测到人脸后通过 Wi-Fi 上报坐标。</p>
        <p>负责：环境搭建、模型配置、结果上报逻辑。</p>
      </article>
    </section>

    <section id="contact">
      <h2>联系我</h2>
      <dl>
        <dt>邮箱</dt>
        <dd><a href="mailto:zhangming@example.com">zhangming@example.com</a></dd>
        <dt>GitHub</dt>
        <dd><a href="https://github.com/" target="_blank" rel="noopener noreferrer">github.com/zhangming</a></dd>
      </dl>
    </section>
  </main>

  <aside>
    <h2>求职意向</h2>
    <p>嵌入式软件 / 边缘视觉应用开发，期望城市：杭州、苏州。</p>
  </aside>

  <footer>
    <p>&copy; 2026 张明 · 本页信息仅供求职使用</p>
  </footer>

</body>
</html>
```

自查清单（每条都能对应到前面某一节）：`<!DOCTYPE html>` 有没有 → 第 2 节；`header/nav/main`（只一个）`/section/article/aside/footer` 齐不齐 → 第 5 节；`img` 有 `alt` 和 `width/height` → 3.4；`target="_blank"` 配了 `rel` → 3.3；`dl/dt/dd` 用对 → 3.2。

> [!example] 动手 1-3：把这份简历改成你自己的
> 复制上面代码到 `resume.html`，用你真实的信息替换：姓名、技能、两个项目（必须是你做过的，写清"负责什么"）。
>
> **验收标准**：
> - [ ] 浏览器打开无控制台报错，`F12 → Elements` 里能看到 `header / nav / main / article × 2 / aside / footer`
> - [ ] 页面上点导航的四个链接，能跳到对应区块（说明 `href="#xxx"` 和 `id` 对上了）
> - [ ] 把头像路径故意写错，看到 `alt` 文字显示出来
> - [ ] 全页只有一个 `h1`，`h2` 不跳级到 `h4`

> [!example] 动手 1-2：加一个"投递简历"表单
> 在 `</main>` 前加一个 `section`，里面放一个 `form`，字段：姓名（`text`，必填）、邮箱（`email`，必填）、手机号（`tel`，`pattern` 校验 11 位）、学历（`radio` 三选一）、求职岗位（`select`，至少 4 个 `option`）、自我介绍（`textarea`，5 行）、简历附件（`file`，`accept=".pdf"`）。
>
> **验收标准**：
> - [ ] 每个输入控件都有对应的 `label`，且 `for` 与 `id` 一一对应（点 label 能聚焦到输入框）
> - [ ] `method="post"`，`action` 写 `/api/apply`
> - [ ] 点"提交"时，浏览器弹出自带的"请填写此字段"提示（说明 `required` 生效）
> - [ ] 三个 radio 点一个只亮一个（说明 `name` 一致）
> - [ ] 故意删掉某个 input 的 `name`，在地址栏提交一次，观察它确实没被发送

> [!example] 动手 1-1：语义化重构
> 把下面这份"div 流"改写成语义化版本，并且**页面外观不许变**（因为你还没学 CSS，保持浏览器默认样式即可）。
>
> ```html
> <!-- refactor.html -->
> <div class="top">
>   <div class="logo">我的博客</div>
>   <div class="menu"><a href="/">首页</a> <a href="/archives">归档</a> <a href="/about">关于</a></div>
> </div>
> <div class="wrap">
>   <div class="post">
>     <div class="title">用 STC51 做温湿度采集</div>
>     <div class="meta">2026-09-12 · 张明</div>
>     <div class="text">DHT11 是单总线器件……</div>
>     <div class="text">时序上要注意起始信号……</div>
>   </div>
>   <div class="side">
>     <div class="box-title">相关阅读</div>
>     <div class="box-item"><a href="#">I2C 总线入门</a></div>
>     <div class="box-item"><a href="#">串口协议设计</a></div>
>   </div>
> </div>
> <div class="bottom">© 2026 张明</div>
> ```
>
> **验收标准**：
> - [ ] 用到了 `header`/`nav`/`main`/`article`/`aside`/`footer` 六个标签，一个不多一个不少
> - [ ] 菜单是 `nav > ul > li > a`，不是 `nav > a + a + a`
> - [ ] 归档里的每个 `div.box-item` 被改成了列表项
> - [ ] 时间信息用了 `<time datetime="2026-09-12">`
> - [ ] 改完在 Obsidian 里把这棵新树画出来，贴到笔记里（画树比背标签有用）

## 12. 本章小结

| 要点 | 一句话 |
|---|---|
| 解析 | HTML → token → 节点 → DOM 树；JS 全在这棵树上操作 |
| 骨架 | `DOCTYPE`（标准模式）+ `html lang` + `head`（charset / viewport / title）+ `body` |
| 块级 vs 行内 | 只看"占不占整行"；行内元素宽高和上下 margin 无效 |
| 语义化 | `header/nav/main/article/section/aside/footer`；`main` 唯一，`article` 能独立发布 |
| 必备属性 | `img` 的 `alt`、`a target="_blank"` 的 `rel`、表单控件的 `name`、`label` 的 `for` |
| 表单 | 没 `name` 不提交；`button` 在 form 内默认 `submit`；radio 同 `name` 才互斥 |
| 表格 | 只在"行列都有意义"的二维数据上用；布局交给第 02 章 |
| 路径 | `./` 当前、`../` 上级、`/` 站点根（不是磁盘根） |

## 13. 自测题（8 题）

**1.** 下面哪个选项**不是**必须的？
A. `<!DOCTYPE html>`
B. `<html lang="zh-CN">`
C. `<meta charset="UTF-8">`
D. `<meta name="viewport" ...>`

**2.** 页面中文显示为 `æˆ‘` 这类乱码，最可能的原因是？
A. 字体没设置
B. 文件实际编码与 `charset` 声明不一致
C. 没用 `h1`
D. 缺少 `alt`

**3.** 关于 `alt`，下面哪个写法是"这张图纯装饰，读屏器应跳过"？
A. `<img src="a.png">`
B. `<img src="a.png" alt="图片">`
C. `<img src="a.png" alt="">`
D. `<img src="a.png" alt="a.png">`

**4.** 下面哪个元素是行内（inline）元素？
A. `div`　B. `p`　C. `span`　D. `section`

**5.** 一个页面里，`<main>` 最多出现几次？
A. 1 次　B. 2 次　C. 不限　D. 和 `article` 数量一致

**6.** 下面哪个输入控件**不会**被提交？
A. `<input name="age" type="number">`
B. `<input id="age" type="number">`
C. `<input name="age" type="hidden" value="18">`
D. `<textarea name="intro"></textarea>`

**7.** 在 `<form>` 里写 `<button>预览</button>`（不写 type），点击后会发生什么？
A. 什么都不发生
B. 触发表单提交，可能刷新页面
C. 浏览器报错
D. 自动变成 `type="button"`

**8.**（开放题）你给自己简历页顶部放了 `<h1>张明</h1>`，下面每个 `section` 用 `<h2>`，两个项目用 `<h3>`。现在你想让"张明"这三个字更大一点，于是改成 `<h1 style="...">` 行不通，你又想直接用 `<h2>` 替换。这样做有什么问题？正确做法是什么？

<details>
<summary>点击查看答案</summary>

1. **B** —— `lang` 强烈建议写（影响读屏发音、翻译条、检索），但技术上浏览器不写也能渲染；其余三项缺了会直接出问题（怪异模式 / 乱码 / 手机端响应式失效）。
2. **B** —— 编码事故，不是字体问题。检查 `<meta charset="UTF-8">` 是否在 `<head>` 前部，以及文件保存编码。
3. **C** —— 空字符串表示"装饰图，忽略我"；A 是漏写 `alt`（读屏器可能念文件名）；B、D 是无效信息。
4. **C** —— `span` 是行内容器；`div`/`p`/`section` 都是块级。
5. **A** —— `main` 一页唯一。`header`/`footer`/`article`/`aside`/`section` 都可以多次。
6. **B** —— 只有 `id` 没有 `name`，浏览器不收集。这是"后端收不到数据"的头号原因。
7. **B** —— form 内 button 默认 `type="submit"`，会走提交流程（可能整页刷新），想只跑 JS 必须显式写 `type="button"`。
8. **开放题** —— 把"视觉大小"和"内容层级"混在一起了。`h1` 的含义是"这页唯一的最高级标题"，改成 `h2` 会让整页失去主标题，读屏大纲和 SEO 都受损；而"变大"本质是样式需求。正确做法：**结构不动**（`h1` 保持），用 CSS 控制（第 02 章 `font-size`、`clamp()`）。一句话原则：标签管结构，CSS 管外观。

</details>

## 14. 卡住了怎么办

| 现象 | 原因 | 解法 |
|---|---|---|
| 中文全是乱码 | `charset` 缺失/写错，或文件编码不是 UTF-8 | `<head>` 第一行加 `<meta charset="UTF-8">`，编辑器另存为 UTF-8 |
| 手机上页面缩成一小坨 | 漏了 `viewport` meta | 补 `<meta name="viewport" content="width=device-width, initial-scale=1.0">` |
| 点 `<a href="#skills">` 没反应 | 目标元素的 `id` 拼错，或 `id` 重复导致只跳到第一个 | 检查 `id` 拼写与唯一性，`F12` 里搜 `#skills` |
| 表单提交后后端说没数据 | 控件缺 `name`，或 `method="get"` 被当 body 读 | 每个控件加 `name`，改用 `post`，`F12 → Network` 看请求体 |
| 点 label 输入框不聚焦 | `for` 的值和 `id` 不一致 | 一一对齐，`id` 全页唯一 |
| 图片不显示 | 路径大小写、`./` 层级错 | `F12 → Network` 看 404 的实际请求路径，按第 9 节三张对照表核 |
| 写的 `<div>` 在 Elements 里位置变了 | `<p>` 里套了块级元素，浏览器自动闭合 | 检查 `p` 内部是否含 `div`/`p`/`ul` |

## 15. 延伸

1. 下一章：[[02-CSS：布局与样式]] —— 拿本章的简历页当靶子，学盒模型、Flexbox、Grid、响应式。
2. MDN《HTML 元素参考》：手边常备的查表工具，别背标签，会查就行。
3. HTML 规范里 "The elements of HTML" 一章（whatwg.org），遇到"到底该用 article 还是 section"时看官方定义，比看博客准。
