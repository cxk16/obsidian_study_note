---
title: 附录 C · 踩坑记录与资源
tags: [排错, 资源, 索引]
---

# 附录 C · 踩坑记录与资源

> [!tip] 怎么用
> `Ctrl+F` 搜你报错里的关键词（英文报错搜英文，中文报错搜中文）。找不到再来问我，附上**报错原文 + 你的代码 + 你期望的结果**。

## C1 · 报错速查（按关键词）

### 环境与工具

| 关键词 | 原因 | 解法 |
|---|---|---|
| `不是内部或外部命令` / `command not found` | 没装 / PATH 未生效 | 重装并勾 Add to PATH；关掉所有终端重开 |
| `无法加载文件，因为在此系统上禁止运行脚本` | PowerShell 执行策略 | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| `EACCES` / `permission denied`（npm） | 用了系统目录，权限不够 | 别用 `sudo npm`；改 npm 全局目录或换 pnpm |
| `ETIMEDOUT` / 下载极慢 | 默认源在国外 | `npm config set registry https://registry.npmmirror.com`；pip 加 `-i https://pypi.tuna.tsinghua.edu.cn/simple` |
| `port 5173 is in use` | 端口被占 | Vite 会自动换 5174；或杀掉占用进程 |

### HTML / CSS

| 现象 | 原因 | 解法 |
|---|---|---|
| 中文全是乱码 | 缺 `<meta charset="UTF-8">`，或文件本身不是 UTF-8 编码 | 加 meta；VS Code 右下角改编码为 UTF-8 |
| 图片不显示 | 路径错（大小写、`./` 与 `/`、上溯 `../`） | F12 → Elements 看真实请求地址 |
| 样式完全没生效 | `<link>` 路径错 / 写在 `</head>` 外 / 缓存 | 硬刷新 `Ctrl+Shift+R`；Network 看 css 是不是 404 |
| 某条样式不生效 | 权重低 / 被覆盖 / 拼写错 | DevTools 看被划掉的规则；临时加高权重定位，再改结构 |
| 元素居中不了 | 父元素没高度 / 用了 inline 元素 / margin auto 只能水平 | 父元素给高度，用 Flex |
| `margin` 塌陷 | 相邻块级元素的上下 margin 合并 | 父元素 `overflow: hidden` 或改 Flex |

### JavaScript

| 报错 | 原因 | 解法 |
|---|---|---|
| `Cannot read properties of null` | 选到了不存在的元素（脚本在 DOM 之前执行） | `<script defer>` 或放 `</body>` 前；先判空 |
| `xxx is not a function` | 方法名拼错 / 对象不是你想的类型 / NodeList 当数组用 | `console.log` 看真实类型；NodeList 用 `Array.from()` |
| `undefined is not iterable` | 解构的对象是 `undefined` | 给默认值 `= {}` |
| `Unexpected token '<'` | 期望 JSON，收到 HTML（接口 404 返回了首页） | Network 看响应体，通常是路径错 |
| `CORS policy` | 跨源且服务端没允许 | 走 Vite proxy；后端加 CORS 头 |
| `Maximum call stack` | 递归没出口 / 事件里触发自己 | 加终止条件；检查事件绑定是否重复 |
| 定时器写成了死循环 | `setInterval` 没 `clearInterval` | 在 `onUnmounted` / `beforeunload` 里清理 |

### Vue

| 报错/现象 | 原因 | 解法 |
|---|---|---|
| 改了数据页面不变 | 解构丢了响应性 / 直接改数组下标 | 用 `ref`+`.value`，或用 `splice`/替换整个数组 |
| `Property "xxx" was accessed during render but is not defined` | 模板里用了没声明的变量 | `<script setup>` 里声明，或检查拼写 |
| `v-model` 没反应 | 绑到了 `props`（props 只读） | 用 `emit` 通知父组件改 |
| 列表重排后输入框内容错位 | `:key` 用了 index | `:key` 用唯一 id |
| 打包后白屏 | `base` 路径错 / 资源路径用了绝对路径 | `vite.config.js` 设 `base: './'` 或部署到子路径 |
| 打包后刷新 404 | history 模式没配回退 | Nginx `try_files $uri $uri/ /index.html` |

### Python / 视觉

| 报错 | 原因 | 解法 |
|---|---|---|
| `ModuleNotFoundError: cv2` | 没激活 venv / 装错环境 | 看提示符 `(.venv)`；`pip list` 确认 |
| `cv2.imshow` 报 Qt 相关错 | 装了 headless 版 | `pip uninstall opencv-python-headless` 再装 `opencv-python` |
| `cv2.error: ... !_src.empty()` | 图片路径错，读到空图 | 中文路径改英文；`print(img is None)` |
| 读视频全是空帧 | 缺 ffmpeg 解码器 | 装 ffmpeg；或换 `imageio` |
| 摄像头打不开 | 索引不是 0 / 被别的程序占用 / 没权限 | 试 `cv2.VideoCapture(1)`；关掉微信/QQ/浏览器摄像头 |
| 框画对了但颜色不对 | OpenCV 是 BGR | 画框用 `(B, G, R)` 顺序 |
| `putText` 中文变问号 | OpenCV 不支持中文 | 用 PIL 绘制（第 12 章有实现） |
| 人脸一直 `unknown` | 底库空 / 阈值过高 / 对齐没做 | 打印 `len(gallery)` 和每次最高分 |
| 帧率只有 2-3 FPS | 每帧都在跑检测 + 高分辨率 | 降分辨率；跳帧检测 + 跟踪 |

### YOLO

| 报错/现象 | 原因 | 解法 |
|---|---|---|
| `CUDA out of memory` | batch 或 imgsz 太大 | `batch=4`、`imgsz=416`；或 `device=cpu` |
| `Dataset 'xxx' images not found` | `data.yaml` 里 `path` 是相对谁搞不清 | 用**绝对路径**先跑通，再改相对 |
| 训练 loss 不降 | 学习率太大 / 标注错 / 数据太少 | 先用预训练权重、lr 降 10 倍、检查标注可视化 |
| 验证 mAP = 0 | 标注格式错（没归一化、cx cy 写成了左上角） | 抽一张图把框画回去看位置对不对 |
| 训练很久 mAP 很低 | 类别不均衡 / 目标太小 / 数据有脏标 | 看混淆矩阵；补样本；清脏标 |
| 导出失败 | opset 版本 / 动态 shape | `opset=12`、`simplify=True` |
| 板子上推理结果全乱 | 量化没校准 / 前后处理不一致（letterbox、归一化） | 用同一张图在 PC 和板子上对比中间结果 |

### 嵌入式

| 现象 | 原因 | 解法 |
|---|---|---|
| 板子连不上服务器 | 用了 `127.0.0.1` / 防火墙 / 不同网段 | 用局域网 IP；手机浏览器验证；关防火墙试一次 |
| 串口收不到数据 | TX/RX 没交叉接 / 波特率不一致 / 共地没接 | 交叉接线；`GND` 必须共地 |
| 收到数据但解析错位 | 没有帧头同步 / 校验和算法不一致 | 用状态机，靠帧头重新对齐 |
| ESP32-S3 内存不够 | 没开 PSRAM / 开了但没用到 | menuconfig 开 Octal PSRAM；帧缓冲 `CAMERA_FB_IN_PSRAM` |
| 摄像头初始化失败 | 引脚配置错 / 供电不足 | 按板子原理图改引脚；用独立 5V 供电 |
| K230 加载 kmodel 失败 | 模型版本与固件不匹配 / 量化类型不支持 | 用同版本 nncase 重新转；看官方例程的模型 |
| 树莓派开机不启动服务 | systemd 路径/权限/用户错 | `journalctl -u 服务名 -f` 看日志；用绝对路径 |

## C2 · 十个最容易反复踩的坑

1. **路径里有中文或空格** —— 报错信息通常不告诉你原因，排查 1 小时。从一开始就用英文路径。
2. **忘了激活虚拟环境** —— 装到全局，然后在别的项目里版本冲突。
3. **`127.0.0.1` 用在板子上** —— 板子的 localhost 是它自己。
4. **改数据但页面不更新** —— Vue 的响应性被解构或下标赋值破坏。
5. **`:key` 用 index** —— 列表重排后状态错位，而且极难发现。
6. **`setInterval` 不清理** —— 切页面后还在跑，越跑越卡。
7. **标注的 `cx cy` 写成左上角坐标** —— mAP 直接归零，但训练过程不报错。
8. **letterbox 前后处理不一致** —— PC 上好好的，板子上框全偏。
9. **阈值拍脑袋定** —— 换个光照就误识或拒真，还以为是模型不行。
10. **不做去重和冷却** —— 一个人站在摄像头前，一分钟塞几千条记录。

## C3 · 提问的正确姿势

不用这个模板，别人只能猜：

```text
【我想做什么】
一句话。

【我做了什么】
1. 第几步
2. 用了什么命令 / 代码（贴关键部分，不要整篇）

【实际发生什么】
报错原文（完整复制，不要截图，不要只写"报错了"）
+ 完整堆栈

【我期望什么】
具体到"应该出现什么"。

【我已经试过】
1. 试了 A，结果……
2. 试了 B，结果……
```

> [!warning] 三不要
> - 不要发"我的代码跑不了，帮我看看" + 200 行代码。
> - 不要发报错的截图（没法复制搜索）。
> - 不要隐瞒"我改过某个东西"——90% 的问题来自最后一次改动。

## C4 · 资源

### 官方文档（优先级最高，永远以此为准）

| 主题 | 地址关键词 |
|---|---|
| MDN Web Docs | 搜 `MDN HTML` / `MDN CSS` / `MDN JavaScript`（中文版质量不错） |
| Vue 3 官方文档 | 搜 `Vue.js 中文文档`，看"组合式 API"和"快速上手" |
| Vite | 搜 `Vite 中文文档`，重点看"配置参考 → server.proxy" |
| FastAPI | 搜 `FastAPI 中文教程`，跟着 Tutorial 走一遍就够 |
| OpenCV-Python | 搜 `OpenCV Python Tutorials`（官方 tutorial 比博客靠谱） |
| InsightFace | GitHub `deepinsight/insightface`，看 `python-package` 的 README |
| Ultralytics | 搜 `Ultralytics Docs`，重点：Modes（Train/Val/Predict/Export）、Datasets |
| ESP-WHO | GitHub `espressif/esp-who`，先读 README 的硬件要求和示例列表 |
| CanMV K230 | 搜 `CanMV K230 文档`（嘉楠/立创），看例程目录 |
| 树莓派 | 搜 `Raspberry Pi Documentation`，重点 `configuration` 与 `remote-access` |

### 遇到问题时按这个顺序找

```text
① 官方文档（最准，但英文多）→ 浏览器翻译整页
② 报错原文直接搜索（去掉你自己项目里的变量名/路径，只留通用部分）
③ GitHub Issues（搜同一个库的 issue，看有没有人踩过）
④ 中文博客（最后看，因为版本经常过期，注意文章日期）
```

> [!tip] 判断一篇技术文章值不值得看
> - 有日期吗？超过 2 年的前端文章基本可以直接跳过。
> - 有版本号吗？"Vue 3"和"Vue 2"的写法完全不同。
> - 代码能跑吗？只有截图没有代码块的，跳过。
> - 讲"为什么"还是只讲"怎么做"？只讲步骤的文章，抄完你还是不会。

### 值得长期跟的（不必现在看）

- **前端**：Vue 官方博客（版本更新）、web.dev（浏览器新特性）
- **视觉**：Ultralytics 的 release notes（每版改了什么）、Papers with Code 的 YOLO 榜单（看现在的 SOTA）
- **嵌入式**：乐鑫的 ESP-IDF 更新日志、嘉楠 CanMV 的例程仓库

### 不建议现在做的事

| 别做 | 为什么 |
|---|---|
| 同时学 React 和 Vue | 概念会打架，先把一个用熟 |
| 一上来学 TypeScript | 先把 JS 写顺，TS 是给大项目兜底的 |
| 追最新的模型论文 | 你现在的瓶颈是工程能力，不是模型知识 |
| 买一堆开发板 | 一块板吃透 > 五块板各跑一个 demo |
| 用 AI 直接生成整个项目 | 你会得到一个看不懂、改不动、出问题无法定位的黑盒 |

## C5 · 我的踩坑记录模板

复制到你 vault 的 `04-模板/踩坑记录模板.md`：

```markdown
## {{日期}} · {{一句话标题}}

**场景**：在做第 X 章 / 某个项目
**现象**：（报错原文）
**我最初以为**：（第一直觉往往是错的，写下来更有价值）
**真正原因**：
**解法**：（可直接复制的命令或代码）
**怎么避免下次**：
**耗时**：__ 分钟
**标签**：#路径 #环境 #Vue #YOLO #串口
```

> [!note] 这份记录的价值曲线
> 前 10 条觉得没用，第 30 条开始回搜，第 100 条以后它比你任何笔记都值钱——因为那是**你自己**踩过的坑，搜索出来的答案未必适用你的环境。

---

回：[[README]] ｜ [[附录A-速查表]] ｜ [[附录B-验收清单与学习进度]]
