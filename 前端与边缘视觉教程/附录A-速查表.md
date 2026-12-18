---
title: 附录 A · 速查表
tags: [速查, 参考]
---

# 附录 A · 速查表

> [!tip] 怎么用
> 这里不解释原理，只给能直接抄的东西。看不懂某一条时，回对应的章节点再看一遍。
> 建议把这一篇固定在 Obsidian 侧边栏（右键标签页 → 置顶），写代码时随手查。

## A1 · HTML

### 最小可用骨架

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>页面标题</title>
  <link rel="stylesheet" href="./style.css">
</head>
<body>
  <header>...</header>
  <nav>...</nav>
  <main>
    <article>
      <h1>标题</h1>
      <section>...</section>
    </article>
    <aside>...</aside>
  </main>
  <footer>...</footer>
  <script src="./main.js"></script>
</body>
</html>
```

### 语义标签选哪个

| 你想表达 | 用 |
|---|---|
| 页面顶部（logo + 标题） | `<header>` |
| 一组导航链接 | `<nav>` |
| 页面唯一主要内容 | `<main>`（全页只能有一个） |
| 一篇独立完整的内容（博客、新闻、卡片） | `<article>` |
| 文章里的一个章节 | `<section>`（通常带标题） |
| 侧边栏、相关推荐 | `<aside>` |
| 页脚 | `<footer>` |
| 一段强调的文字 | `<strong>` / `<em>`（不是 `<b>` / `<i>`） |

### 表单速记

```html
<form action="/submit" method="post">
  <label for="name">姓名</label>
  <input id="name" name="name" type="text" required placeholder="请输入">

  <label for="pwd">密码</label>
  <input id="pwd" name="pwd" type="password" minlength="6">

  <label for="age">年龄</label>
  <input id="age" name="age" type="number" min="0" max="150">

  <label for="city">城市</label>
  <select id="city" name="city">
    <option value="bj">北京</option>
  </select>

  <label for="msg">留言</label>
  <textarea id="msg" name="msg" rows="4"></textarea>

  <button type="submit">提交</button>
</form>
```

> `name` 属性决定提交时的字段名，**漏写就不提交这个字段**，这是最常见的表单坑。

## A2 · CSS

### 必写的三行重置

```css
*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, -apple-system, "Microsoft YaHei", sans-serif; }
img { max-width: 100%; display: block; }
```

### 选择器与权重

| 选择器 | 例子 | 权重 |
|---|---|---|
| 标签 | `div` | 1 |
| 类 | `.card` | 10 |
| 属性 | `[type="text"]` | 10 |
| 伪类 | `:hover` | 10 |
| ID | `#app` | 100 |
| 行内 style | — | 1000 |
| `!important` | — | 最高（不要用） |

### 居中三件套

```css
/* 1. Flex（最常用，内容多少都行） */
.parent { display: flex; justify-content: center; align-items: center; }

/* 2. Grid（一行代码） */
.parent { display: grid; place-items: center; }

/* 3. 绝对定位 + transform（父元素要有高度） */
.parent { position: relative; }
.child  { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); }
```

### Flexbox 速记

```css
.container {
  display: flex;
  flex-direction: row;        /* row | column */
  justify-content: center;    /* 主轴对齐：flex-start | center | space-between | space-around */
  align-items: center;        /* 交叉轴对齐：stretch | center | flex-start */
  gap: 16px;                  /* 项目间距（比 margin 好用） */
  flex-wrap: wrap;            /* 允许换行 */
}
.item { flex: 1; }            /* 平分剩余空间 */
.item { flex: 0 0 200px; }    /* 固定 200px 不伸不缩 */
```

### Grid 速记

```css
/* 等分三列 */
.grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }

/* 自适应卡片（最常用的一行） */
.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 16px; }

/* 指定命名区域 */
.layout {
  display: grid;
  grid-template-areas:
    "head head"
    "side main"
    "foot foot";
  grid-template-columns: 220px 1fr;
  grid-template-rows: 60px 1fr 40px;
}
.header  { grid-area: head; }
.side    { grid-area: side; }
.main    { grid-area: main; }
.footer  { grid-area: foot; }
```

### position 五兄弟

| 值 | 参照系 | 是否占位 | 常用场景 |
|---|---|---|---|
| `static` | 无 | 占 | 默认 |
| `relative` | 自身原位置 | 占 | 微调、给子元素当参照 |
| `absolute` | 最近的非 static 祖先 | **不占** | 角标、浮层、自定义下拉 |
| `fixed` | 视口 | 不占 | 顶部导航、返回顶部按钮 |
| `sticky` | 滚动容器 | 占 | 吸顶表头 |

### 响应式

```css
/* 移动优先：先写小屏，再用 min-width 往上加 */
@media (min-width: 768px)  { /* 平板 */ }
@media (min-width: 1200px) { /* 桌面 */ }

/* 流体字号，不用media query */
h1 { font-size: clamp(1.5rem, 4vw, 2.5rem); }

/* 容器查询（组件跟着容器宽度变，而不是窗口） */
.card-wrap { container-type: inline-size; }
@container (min-width: 400px) { .card { display: flex; } }
```

### 变量与主题

```css
:root {
  --color-primary: #2563eb;
  --radius: 12px;
  --space: 16px;
}
.btn { background: var(--color-primary); border-radius: var(--radius); }
/* JS 运行时改主题 */
// document.documentElement.style.setProperty('--color-primary', '#e11d48')
```

## A3 · JavaScript

### 数组方法速查

| 方法 | 作用 | 返回 | 会改原数组吗 |
|---|---|---|---|
| `map(fn)` | 每个元素转换 | 新数组（等长） | 否 |
| `filter(fn)` | 筛选 | 新数组（变短） | 否 |
| `reduce(fn, init)` | 汇总成一个值 | 任意 | 否 |
| `find(fn)` | 找第一个满足的 | 元素或 `undefined` | 否 |
| `findIndex(fn)` | 找第一个满足的索引 | 索引或 -1 | 否 |
| `some(fn)` | 有一个满足吗 | boolean | 否 |
| `every(fn)` | 全部满足吗 | boolean | 否 |
| `sort(fn)` | 排序 | 排好的数组 | **是** |
| `slice(a, b)` | 截取 | 新数组 | 否 |
| `splice(i, n, ...)` | 删除/插入 | 被删的元素 | **是** |
| `concat` / `join` / `includes` | 拼接 / 转字符串 / 包含 | — | 否 |

```js
// 三件套一起用
const total = orders
  .filter(o => o.paid)
  .map(o => o.amount)
  .reduce((a, b) => a + b, 0)
```

### 六个假值

```js
false, 0, '', null, undefined, NaN     // 只有这六个是假值
[] 和 {} 是真值！                       // 常见坑
```

### 异步

```js
// 串行（后一个依赖前一个）
const a = await fetchA()
const b = await fetchB(a.id)

// 并行（互不依赖）
const [x, y] = await Promise.all([fetchX(), fetchY()])

// 并行且不因单个失败而中断
const results = await Promise.allSettled([p1, p2])

// 超时（原生没有 timeout，用 AbortController）
const ctrl = new AbortController()
setTimeout(() => ctrl.abort(), 5000)
await fetch(url, { signal: ctrl.signal })
```

### 防抖与节流

```js
// 防抖：等停下来再做（搜索框）
export function debounce(fn, delay = 300) {
  let t
  return (...args) => {
    clearTimeout(t)
    t = setTimeout(() => fn(...args), delay)
  }
}

// 节流：固定频率做（滚动监听）
export function throttle(fn, interval = 200) {
  let last = 0
  return (...args) => {
    const now = Date.now()
    if (now - last >= interval) { last = now; fn(...args) }
  }
}
```

### DOM 速查

```js
const el = document.querySelector('.card')
el.textContent = '安全文本'                 // 推荐
el.classList.add('active')                  // toggle / remove
el.dataset.id                               // data-id
el.innerHTML = '<b>x</b>'                   // 有 XSS 风险，只用于可信内容
document.createElement('div')
list.append(el)                             // appendChild 也行
el.remove()

// 事件委托
list.addEventListener('click', (e) => {
  const btn = e.target.closest('button[data-id]')
  if (!btn) return
  console.log(btn.dataset.id)
})
```

## A4 · Vue 3（`<script setup>`）

### 指令速查

| 指令 | 作用 | 例子 |
|---|---|---|
| `{{ }}` | 插值 | `{{ count }}` |
| `v-bind` / `:` | 绑定属性 | `:src="url"` `:class="{ on: active }"` |
| `v-on` / `@` | 绑定事件 | `@click="add"` `@submit.prevent="save"` |
| `v-model` | 双向绑定 | `<input v-model="name">` |
| `v-if` / `v-else-if` / `v-else` | 条件渲染（销毁/重建） | `v-if="loading"` |
| `v-show` | 条件显示（只是 `display:none`） | `v-show="open"` |
| `v-for` | 列表 | `v-for="(item, i) in list" :key="item.id"` |
| `v-html` | 渲染 HTML（有 XSS 风险） | 慎用 |

### 骨架

```vue
<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'

const props = defineProps({ title: String, list: { type: Array, default: () => [] } })
const emit = defineEmits(['update', 'delete'])

const count = ref(0)                     // 基本类型用 ref，模板里不用 .value
const state = reactive({ name: '' })      // 对象用 reactive
const double = computed(() => count.value * 2)

watch(count, (val, old) => console.log(val, old))
watch(() => props.list.length, () => {})  // 监听 props 要写成 getter

onMounted(() => { /* 启动定时器 / 监听 / 请求 */ })
onUnmounted(() => { /* 清理上面所有东西 */ })
</script>

<template>
  <div>
    <p>{{ count }} / {{ double }}</p>
    <button @click="count++">加一</button>
    <slot />
  </div>
</template>

<style scoped>
div { padding: 8px; }
</style>
```

### 常用命令

```bash
npm create vite@latest my-app -- --template vue   # 新建项目
npm install                                       # 装依赖
npm run dev                                       # 开发（5173）
npm run build                                     # 打包到 dist/
npm run preview                                   # 本地预览打包产物
```

## A5 · 命令行

```bash
# 文件与目录
ls -lh                 # 列文件
cd path                # 进目录
du -sh *               # 每个子项占多大
df -h                  # 磁盘剩余

# Python
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip freeze > requirements.txt
python script.py

# 端口与进程
lsof -i:8000                       # 谁占了 8000
kill -9 <PID>
ps aux | grep uvicorn

# Git
git init
git add .
git commit -m "说明"
git log --oneline --graph
git status
```

```powershell
# Windows 对应
Get-NetTCPConnection -LocalPort 8000
Stop-Process -Id <PID>
ipconfig
```

## A6 · 视觉与 YOLO

### 内存占用

```text
字节数 = 宽 × 高 × 每像素字节数
灰度 1 B/px，RGB 3 B/px，RGB565 2 B/px，float32 4 B/px
320×240 灰度 ≈ 75 KB      640×480 RGB ≈ 900 KB
```

### 关键概念

| 概念 | 一句话 | 好/坏 |
|---|---|---|
| IoU | 交集面积 ÷ 并集面积 | 越大框越准，>0.5 算命中 |
| confidence | 这里有物体的把握 × 是某类的把握 | 阈值越高越保守 |
| NMS | 把重叠的重复框干掉，留最好的 | IoU 阈值常 0.45-0.5 |
| mAP50 | IoU=0.5 时各类 AP 的平均 | 最常引用的一个数 |
| mAP50-95 | IoU 从 0.5 到 0.95 取 10 档再平均 | 更严格，更接近真实体验 |
| letterbox | 保持长宽比补边缩放 | YOLO 默认做法，别直接 resize |
| anchor-free | 不用预设框，直接回归 | v8 起 |
| NMS-free | 端到端输出，不需要后处理去重 | v10 起，YOLO26 标配 |

### YOLO26 家族（COCO，640px）

| 模型 | mAP50-95 | 参数 | 用在哪 |
|---|---|---|---|
| yolo26n | 40.9 | 2.4M | 边缘设备、实时 |
| yolo26s | 48.6 | 9.5M | 有 NPU 的板子 |
| yolo26m | 53.1 | 20.4M | PC / Jetson |
| yolo26l | 55.0 | 24.8M | 服务器 |
| yolo26x | 57.5 | 55.7M | 精度优先 |

### 常用命令

```bash
# 推理
yolo detect predict model=yolo26n.pt source=img.jpg
yolo detect predict model=yolo26n.pt source=0          # 摄像头

# 训练
yolo detect train data=mydata.yaml model=yolo26n.pt epochs=100 imgsz=640 batch=8

# 验证
yolo detect val model=runs/detect/train/weights/best.pt data=mydata.yaml

# 导出
yolo export model=best.pt format=onnx
yolo export model=best.pt format=tflite int8=True data=mydata.yaml
```

### 人脸识别三段式

```text
检测（脸在哪） → 对齐（摆正到 112×112） → 特征（128/512 维向量） → 比对（余弦相似度 > 阈值）
```

| 指标 | 含义 | 门禁场景能接受的量级 |
|---|---|---|
| FAR 误识率 | 陌生人被认成主人 | 越低越好，0.1% 已偏高 |
| FRR 拒真率 | 主人刷不开 | 低于 5% 才不烦人 |
| EER | FAR = FRR 的点 | 衡量模型整体水平 |
| 相似度阈值 | 判为同一人的分界 | ArcFace 类约 0.4-0.5，**必须自测** |

### 端侧算力预算

```text
所需算力 ≈ 单帧计算量(GOPS) × 目标帧率
例：轻量检测器 0.1 GOPS/帧 × 10 FPS = 1 GOPS
再除以"有效利用率"（MCU 上通常只有 20%-40%）→ 需求 2.5-5 GOPS
```

| 平台 | 量级 | 能跑什么 |
|---|---|---|
| STC51 | 几十 MOPS | 什么都跑不了（连存一帧都不行） |
| STM32H7 + OpenMV | 几百 MOPS | Haar 检测、极轻 CNN |
| ESP32-S3 | ~0.3-0.8 GOPS 有效 | MTMN 检测 + 轻量识别，10-18 FPS |
| K230 | 标称 6 TOPS 等效 | YOLOv5n/v8n 量化模型，实时 |
| 树莓派 5（CPU） | 十几 GOPS | InsightFace 数 FPS |
| Jetson Orin Nano | 数十 TOPS | 较大模型、多路 |

## A7 · 串口帧格式（自定义协议参考）

```text
┌──────┬──────┬──────┬──────┬────────┬──────┐
│ 0xAA │ 0x55 │ LEN  │ CMD  │ PAYLOAD│ CHK  │
└──────┴──────┴──────┴──────┴────────┴──────┘
  帧头1  帧头2  载荷长  命令   数据    校验和（前面所有字节累加取低8位）
```

```c
// 解析状态机骨架
typedef enum { WAIT_H1, WAIT_H2, WAIT_LEN, WAIT_CMD, WAIT_DATA, WAIT_CHK } state_t;

void on_byte(uint8_t b) {
    static state_t st = WAIT_H1;
    static uint8_t len, cmd, idx, buf[64], sum;
    switch (st) {
        case WAIT_H1: if (b == 0xAA) { st = WAIT_H2; sum = b; } break;
        case WAIT_H2: st = (b == 0x55) ? (sum += b, WAIT_LEN) : WAIT_H1; break;
        case WAIT_LEN: len = b; sum += b; idx = 0; st = WAIT_CMD; break;
        case WAIT_CMD: cmd = b; sum += b; st = len ? WAIT_DATA : WAIT_CHK; break;
        case WAIT_DATA: buf[idx++] = b; sum += b; if (idx >= len) st = WAIT_CHK; break;
        case WAIT_CHK:
            if (b == sum) handle_frame(cmd, buf, len);   // 校验通过才处理
            st = WAIT_H1; break;
    }
}
```

---

回：[[README]] ｜ 下一个附录：[[附录B-验收清单与学习进度]]
