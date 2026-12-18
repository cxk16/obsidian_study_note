---
title: 09 · YOLO 实战：训练与部署
chapter: 9
tags: [视觉, YOLO, ultralytics, ONNX, 部署]
预计学时: 8h
难度: ★★★★☆
前置: [[08-YOLO：目标检测原理]]
延伸: [[10-单片机做人脸识别：可行性、选型与架构]]
---

# 09 · YOLO 实战：训练与部署

> [!abstract] 本章你会得到什么
> - 在一个干净的虚拟环境里装好 PyTorch + ultralytics，5 行代码跑通预训练推理。
> - 会写 `data.yaml`、会看标注文件里的小数、会判断标注有没有写错。
> - 能用一条命令训自己的模型，并逐参数说清"改大了会怎样"。
> - 能从 loss 曲线和 mAP 曲线判断是欠拟合、过拟合还是标注错了。
> - 能导出 ONNX / TFLite(INT8) / NCNN，并知道自己导出的文件为什么这么大。

## 0. 先破一个误区

**"必须用最新最强的模型。"** 不对。工程上第一条是"跑得动"。如果 `yolo26n.pt` 在你的环境里装不上或导不出你要的格式，用 `yolo11n.pt` 完全没问题——两个都是单阶段 anchor-free 检测器，流程一模一样。**先跑通，再升级**，这是唯一正确的顺序。

**"训练必须要显卡。"** 也不对。20 张图、30 个 epoch、320 输入的小实验，CPU 上十几分钟也能出结果。显卡决定的是"能不能做大规模实验"，不是"能不能学会这套流程"。你现在的目标是学会流程。

**"训完就完事了。"** 最错的一条。训出 `best.pt` 只完成了一半，另一半是**导出 + 在你的板子上对齐预处理**。第 8 节会讲这块。

## 1. 环境搭建

### 1.1 Python 与虚拟环境

要求：**Python 3.10 及以上**（3.9 有些新版本包不提供 wheel）。先确认：

```bash
# check_python.sh
python3 --version          # 期望 Python 3.10.x / 3.11.x / 3.12.x
```

然后建虚拟环境（venv）。**一定要建**，否则系统 Python 被污染，以后排查问题是灾难。

```bash
# venv_linux.sh —— Linux / macOS
python3 -m venv .venv
source .venv/bin/activate
python -V
pip install -U pip
```

```bat
:: venv_windows.bat —— Windows（cmd）
python -m venv .venv
.venv\Scripts\activate
python -V
python -m pip install -U pip
```

（PowerShell 下激活是 `.\.venv\Scripts\Activate.ps1`；如果报"禁止运行脚本"，先执行 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`。）

激活成功的标志：命令行前面出现 `(.venv)`。**以后每开一个新终端都要重新激活**，这是最常见的"我明明装了却 import 不到"的原因。

### 1.2 PyTorch

CPU 版就够起步：

```bash
# install_torch_cpu.sh
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

有 NVIDIA 显卡的话，**别照抄这条**——去 `pytorch.org/get-started/locally` 选好系统、CUDA 版本，它会给你一行现成命令。CUDA 版本必须和你驱动匹配，抄错了 `torch.cuda.is_available()` 就是 False。

验证：

```python
# check_torch.py
import torch
print("torch", torch.__version__)
print("cuda 可用:", torch.cuda.is_available())
print("设备数:", torch.cuda.device_count())
```

`cuda 可用: False` 不是错误，CPU 训练照样能跑，只是慢。

### 1.3 ultralytics

```bash
# install_ultralytics.sh
pip install ultralytics
yolo version
```

`pip install ultralytics` 会自动带上 `opencv-python`、`numpy`、`matplotlib`、`pandas` 这些依赖。装完你会得到两个东西：**Python 库**（`from ultralytics import YOLO`）和**命令行工具**（`yolo`）。

> [!warning] 版本差异
> ultralytics 迭代很快，不同小版本的参数名、默认值、内部 API 都可能变。**遇到报错第一件事是 `pip show ultralytics` 看版本，然后查对应版本的官方文档**，别照抄三年前的博客。本章命令都以官方 CLI 形式的参数为准，这类参数最稳定。

## 2. 五行跑通推理

```python
# predict_5lines.py
from ultralytics import YOLO

model = YOLO("yolo26n.pt")      # 首次运行会自动下载权重
results = model("bus.jpg")      # 传图片路径、URL、目录、0（摄像头）都行
print(results[0].boxes.data)    # 每行 (x1,y1,x2,y2,conf,cls)
results[0].show()               # 弹窗显示；无图形界面时换成 save=True
```

> [!note] 权重下载不到怎么办
> `yolo26n.pt` 由 Ultralytics 官方开源、随库直接可用。如果你的网络或版本拿不到它，**退回 `yolo11n.pt`**（同样一条命令，只换文件名），后面的训练/导出流程完全一致。别在这种地方卡两天。

### 2.1 解析 results 对象

`results` 是一个列表，一张图一个元素。常用的就四个属性：

| 属性 | 形状 | 含义 |
|---|---|---|
| `r.boxes.xyxy` | `(N, 4)` | 框的左上、右下坐标，单位是**原图像素**（框架已自动做过 letterbox 反算） |
| `r.boxes.conf` | `(N,)` | 每个框的置信度 0-1 |
| `r.boxes.cls` | `(N,)` | 类别 id（整数，float 类型存的） |
| `r.boxes.data` | `(N, 6)` | 上面三个拼起来：xyxy + conf + cls |

一个完整的可用脚本：

```python
# detect_and_save.py —— 读图、推理、按类别过滤、存结果
import cv2
from ultralytics import YOLO

model = YOLO("yolo26n.pt")
img_path = "street.jpg"
img = cv2.imread(img_path)
h, w = img.shape[:2]

res = model(img_path, conf=0.4, iou=0.45, imgsz=640, verbose=False)[0]
print("检出", len(res.boxes), "个目标")

for box in res.boxes:
    x1, y1, x2, y2 = box.xyxy[0].tolist()      # 已映射回原图尺寸
    conf = float(box.conf[0])
    cls_id = int(box.cls[0])
    name = model.names[cls_id]                 # 类别 id → 类别名
    print(f"{name:12s} conf={conf:.2f} box=({x1:.0f},{y1:.0f},{x2:.0f},{y2:.0f})")
    if name == "person":                       # 只关心人，就自己过滤
        cv2.rectangle(img, (int(x1), int(y1)), (int(x2), int(y2)), (0, 255, 0), 2)
        cv2.putText(img, f"{name} {conf:.2f}", (int(x1), int(y1) - 6),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 255, 0), 1)

cv2.imwrite("out.jpg", img)
print("已保存 out.jpg", "原图尺寸", w, "x", h)
```

**关于坐标映射**：不管传路径还是传 numpy 数组，ultralytics 内部做完 letterbox 都会**自动把框映射回"你传入那张图"的尺寸**（就是第 07 章那个反算，框架替你做了）。坑在于：如果你已经在外面把图缩放过了，映射回来的也是缩放后那张图的坐标，得自己再换算一次。判断方法：打印 `x1` 的最大值，如果它 ≤ 640 而你以为原图是 1920 宽，说明前面多缩了一次。

**视频和摄像头**：加 `stream=True`，它返回一个生成器，一帧一帧处理，不会把所有帧塞进内存。

```python
# camera_realtime.py —— 摄像头实时检测，按 q 退出
from ultralytics import YOLO
import cv2

model = YOLO("yolo26n.pt")
cap = cv2.VideoCapture(0)                       # 0 = 默认摄像头
while True:
    ok, frame = cap.read()
    if not ok:
        break
    res = model.predict(frame, conf=0.4, imgsz=320, verbose=False)[0]
    cv2.imshow("yolo", res.plot())              # plot() 直接返回画好框的 BGR 图
    if cv2.waitKey(1) & 0xFF == ord("q"):
        break
cap.release()
cv2.destroyAllWindows()
```

## 3. 数据集：从标注到 data.yaml

### 3.1 什么是"标注"

模型不认识"猫"，它只认识数字。**标注（annotation）就是把"图里哪里有什么"写成人能读、机器能算的文本**。检测任务的标注只做一件事：给每个目标画一个**水平矩形框**，写上类别。

一张图 30 秒内能标完；20 张图是一个下午。**这就是嵌入式视觉的真实工作量**。

### 3.2 YOLO txt 格式

每张图配一个**同名**的 `.txt`（`street.jpg` ↔ `street.txt`），每行一个目标：

```text
# street.txt —— 一行一个框，字段之间空格分隔，5 个数全是浮点
# 格式：class cx cy w h
0 0.5123 0.4211 0.2310 0.5400
2 0.8100 0.6600 0.1200 0.2000
```

逐位解释（**这里错一个数，整个训练就废了**）：

| 字段 | 含义 | 取值 |
|---|---|---|
| `class` | 类别编号，**从 0 开始**，对应 `data.yaml` 里 `names` 的顺序 | 整数 |
| `cx` | 框**中心点**的 x，除以图宽 | 0-1 |
| `cy` | 框**中心点**的 y，除以图高 | 0-1 |
| `w` | 框宽 / 图宽 | 0-1 |
| `h` | 框高 / 图高 | 0-1 |

```text
一张 640×480 的图，物体框从 (100, 50) 到 (300, 250)：

cx = (100+300)/2 / 640 = 200/640 = 0.3125
cy = (50+250)/2 / 480  = 150/480 = 0.3125
w  = (300-100) / 640   = 200/640 = 0.3125
h  = (250-50)  / 480   = 200/480 = 0.4167

txt 里写：0 0.3125 0.3125 0.3125 0.4167
```

> [!bug] 三个必踩的错
> 1. **写成了左上角坐标 + 宽高**（`x y w h` 绝对像素），看着"像"，但训练时 mAP 会一直是 0 或者很低。
> 2. **没归一化**，写的是 `200 150 200 200`。YOLO 读到大于 1 的数会直接跳过或报警告。
> 3. **类别从 1 开始**。YOLO 从 0 开始，`class 1` 会变成第二个类，第一个类永远是空的。
> 判别方法：`awk '{for(i=2;i<=5;i++) if($i>1) print FILENAME": 未归一化"}' labels/*.txt`

### 3.3 目录结构

```text
my_dataset/
├── images/
│   ├── train/  ├── a.jpg  b.jpg ...（比如 80%）
│   └── val/    ├── c.jpg  ...       （比如 20%）
├── labels/
│   ├── train/  ├── a.txt  b.txt ...
│   └── val/    ├── c.txt  ...
└── data.yaml
```

**硬性规则**：`images/train/a.jpg` 对应 `labels/train/a.txt`，**同名、同相对路径**。ultralytics 就是靠把路径里的 `/images/` 换成 `/labels/` 加后缀 `.txt` 去找标签的。名字对不上，它就会当成"这张图没有目标"，然后你在那儿纳闷为什么 mAP 是 0。

`val` 是验证集，**必须和训练集是不同图片**。同一个场景的相邻两帧分别放进 train 和 val 是常见的"作弊"，指标虚高，现场必崩。

### 3.4 data.yaml 逐字段

```yaml
# data.yaml —— 用绝对路径最省事，避免"当前目录不同"的问题
path: /home/you/my_dataset     # 数据集根目录
train: images/train            # 相对 path 的训练图目录
val: images/val                # 相对 path 的验证图目录
# test: images/test            # 可选，有测试集才写

names:                         # 类别表：id → 名字，顺序必须和标注里的编号一致
  0: person
  1: helmet
  2: no_helmet

nc: 3                          # 类别数，可省略（会从 names 推出来）
```

- `path` 写绝对路径最稳；写相对路径时，它是相对**你运行 `yolo` 命令时的当前目录**，换个目录就找不到。
- `names` 用字典（`0: person`）或列表（`- person`）都行，**但顺序就是类别 id**。
- 类别名**不要用中文、不要带空格**（`no helmet` 用下划线）。有些工具链处理不了。

### 3.5 标注工具怎么选

| 工具 | 优点 | 缺点 |
|---|---|---|
| **LabelImg** | 本地跑、离线、轻量，直接导出 YOLO txt | 界面很老，不能自动划分/增强，标几千张很累 |
| **Roboflow** | 在线，标完自动划分 train/val、自动增强、能直接给 YOLO 格式 zip；有免费额度 | 数据要上传（隐私/带宽问题），免费额度有限制 |
| **CVAT** | 功能最强：视频逐帧、框插值、多人协作、可自建服务 | 部署重，学习成本高，小项目用它属于杀鸡用牛刀 |

**给你的建议**：20-200 张用 LabelImg（离线、可控）；超过 200 张、或需要团队协作，用 Roboflow。

## 4. 训练命令逐参数

```bash
# train.sh —— 一条命令开训
yolo detect train data=mydata.yaml model=yolo26n.pt epochs=100 imgsz=640 batch=8 device=0
```

| 参数 | 作用 | 改大了会怎样 | 改小了会怎样 |
|---|---|---|---|
| `data` | 数据集配置 | 路径错就报 `Dataset not found` | — |
| `model` | 初始权重 | 用 `yolo26s.pt` 精度更高但更慢 | 用 n 最省算力 |
| `epochs` | 训练轮数 | 过拟合、浪费时间 | 欠拟合，mAP 还在涨就停了 |
| `imgsz` | 输入边长 | 显存暴涨、变慢；小目标更准 | 快，但小目标糊 |
| `batch` | 每批图片数 | 爆显存（CUDA out of memory）；也可能泛化变差 | 梯度噪声大、训练抖、BN 统计不准 |
| `device` | 用哪个设备 | `0` 第一块卡；`0,1` 多卡；`cpu` 纯 CPU；`mps` 苹果 | — |
| `workers` | 数据加载线程 | Windows 上开太多会卡死/报共享内存错误 | 0 表示主线程加载，慢但最稳 |
| `patience` | 多少轮没进步就早停 | 白跑很多轮 | 可能提前停在一个局部最优 |
| `lr0` | 初始学习率 | 太大 loss 直接 NaN（发散了） | 太小收敛极慢 |
| `freeze` | 冻结前 N 层 | 冻结太多，学不动你的新类别 | 0 = 全部参与训练 |
| `project` / `name` | 输出目录 | 每次都覆盖同名目录会冲突 | 建议固定 `project=runs`、`name=exp1` |
| `resume` | 断点续训 | `resume=True` 会从 `last.pt` 接着跑 | — |

`imgsz` 必须是 **32 的倍数**（640、512、320），因为主干网络下采样 32 倍。

输出全在 `runs/detect/train/`：

```text
runs/detect/train/
├── weights/best.pt      ← 验证集 mAP 最高的权重，部署用它
├── weights/last.pt      ← 最后一轮的权重，续训用它
├── results.csv          ← 每轮的 loss / mAP，画图用这个
├── results.png          ← 自动画好的曲线图
├── confusion_matrix.png
└── args.yaml            ← 这次训练用的全部参数（复现靠它）
```

## 5. 迁移学习：为什么不用从零训

**迁移学习（transfer learning）**：拿在 COCO（80 类、十几万张图）上训好的权重当初值，只在你自己的小数据集上微调。

为什么有效：COCO 上学会的东西里，**前几十层学到的是"边缘、角点、纹理、色块"这类通用特征**——这些特征对"检测安全帽"一样有用。你要它学的只是后面几层"把这种纹理组合判成安全帽"。50 张图能训出可用的模型，靠的就是这个。

代价是：如果任务离 COCO 太远（医学影像、红外、工业 X 光），通用特征的帮助会变小，这时候要么加大 `epochs`、要么放开更多层、要么干脆换一个更接近的预训练权重。

**freeze（冻结）**：`freeze=10` 表示前 10 层不更新参数。适合两种情况：数据特别少（< 100 张）、或者想省时间。缺点是模型适应性变差。**默认别冻结，先让它全学；显存/时间不够时才冻结。**

> [!tip] 一个实操判断
> 50 张图、单类别、目标大：`freeze=10` + `epochs=100` 就够。
> 500 张图、多类别、目标小：`epochs=200`、不冻结、`imgsz=640`，并且**重点花时间在数据上，而不是参数上**。

## 6. 看训练曲线：判断好坏的唯一依据

训练完先看 `results.png`（或 `results.csv` 自己画）。要盯四类东西：

**① 三条 loss 线**（`box_loss`、`cls_loss`、`dfl_loss`）

| 现象 | 诊断 |
|---|---|
| 三条都平稳下降后趋于水平 | 正常，训练充分 |
| 一直很高、几乎不降 | 学习率太小 / 标注错了 / 数据太少 |
| 降到很低但 val loss 开始上升 | **过拟合** |
| 剧烈震荡、突然变成 NaN | 学习率太大，或 batch 太小 |

**② mAP 曲线**（`metrics/mAP50-95(B)`）：应该先快速上升，然后变缓，最后几乎水平。**如果它还在涨你就停了，说明 epochs 不够。**

**③ 过拟合的四个信号**：

1. 训练 loss 继续降，验证 loss 开始升；
2. 验证 mAP 涨到顶后**持续下降**；
3. train 和 val 的指标差距越来越大（比如 train mAP 0.9、val 0.3）；
4. 混淆矩阵里，训练集干净、验证集上大量"背景被误判成目标"。

**④ 早停（early stopping）**：`patience=50` 表示"连续 50 轮验证指标没刷新最好成绩就停"。这既是省时间，也是防过拟合。默认值是 100（以你装的版本文档为准）。

## 7. 验证与阈值调优

训练完必须单独跑一次验证，确认 `best.pt` 的真实水平：

```bash
# val.sh
yolo detect val model=runs/detect/train/weights/best.pt data=mydata.yaml imgsz=640 batch=8
```

输出会给你 **mAP50、mAP50-95、每个类别的 P/R**，以及混淆矩阵图片（`runs/detect/val/`）。

**混淆矩阵怎么看**：横轴是"预测"，纵轴是"真实"。对角线是判对的；`background` 那一行/列单独看——**真实物体被判成 background 就是漏检（FN），background 被判成某个类就是误检（FP）**。哪个类别的格子特别亮，问题就出在那里。

**置信度阈值调优**：训练时不设，**推理时按场景调**。

```python
# tune_conf.py —— 扫一遍 conf 阈值，看数量怎么变（判断阈值是否合理）
from ultralytics import YOLO
model = YOLO("runs/detect/train/weights/best.pt")
for c in [0.1, 0.2, 0.3, 0.4, 0.5, 0.6]:
    r = model("test.jpg", conf=c, iou=0.45, verbose=False)[0]
    print(f"conf={c}: 检出 {len(r.boxes)} 个框")
```

选择标准：

- **宁可漏检不可误报**（如报警、抓拍）：提高 `conf`（0.5-0.7），牺牲 recall 保 precision。
- **宁可误报不可漏检**（如安全帽检测、缺陷初筛）：降低 `conf`（0.2-0.3），后面加人工复核。
- **NMS 阈值 `iou`**：默认 0.45。密集场景调到 0.5-0.6（少删框），重复框多就调到 0.3-0.4。

## 8. 导出：从 .pt 到你的板子能跑的格式

`.pt` 是 PyTorch 的权重 + 模型代码，**不能直接上板子**。要导成不含 Python 的图。

```bash
# export.sh
yolo export model=runs/detect/train/weights/best.pt format=onnx imgsz=640
yolo export model=runs/detect/train/weights/best.pt format=tflite int8=True data=mydata.yaml
yolo export model=runs/detect/train/weights/best.pt format=ncnn imgsz=640
```

| 格式 | 给谁用 | 说明 |
|---|---|---|
| **ONNX** | 通用中间格式，几乎所有推理引擎都吃 | 先导它，再转别的 |
| **TFLite** | 手机、部分 MCU/边缘芯片 | `int8=True` 需要 `data=` 提供校准数据 |
| **NCNN** | 手机/ARM CPU 极快 | 腾讯开源，国内嵌入式常用 |
| **TensorRT** | NVIDIA（Jetson） | 需要目标机器上装 TRT |
| **RKNN / 其他** | 各家 NPU | 一般用它自己的工具链，从 ONNX 转 |

**ONNX 是"通用中间格式"**，最贴切的类比是 **LLVM IR**：你写 C（对应 PyTorch 模型），编译器把它变成 IR（ONNX），然后各家后端（x86、ARM、GPU、NPU）都能从 IR 生成自己的机器码。所以流程永远是：**`.pt` → ONNX → 目标平台格式**。

导出的 ONNX 有三个用处：跨平台推理、可视化检查（Netron 打开看结构）、**验证预处理对不对**（手动喂一张图，对比 ONNX 输出和 PyTorch 输出，差得远就是归一化/letterbox 没对齐）。

**体积怎么变**（以 YOLO26n 的 2.4M 参数估算）：

```text
FP32 权重：2.4M × 4 字节 ≈ 9.6 MB
INT8 量化：2.4M × 1 字节 ≈ 2.4 MB      ← 快 2-4 倍，精度掉 1-3 个点
再加上图结构、常量、元数据，实际文件会比纯权重略大或略小

用 ls -lh 看你导出的文件，别看我这行字。
```

INT8 量化的代价是精度。**务必在验证集上重新跑一次量化后的模型**（很多工具链支持 `data=` 做校准），确认 mAP 掉得能接受再部署。这块在[[13-端侧部署：ESP32-S3、K230、树莓派]]里还会展开。

## 9. 常见故障表

| 现象 | 原因 | 解法 |
|---|---|---|
| `CUDA out of memory` | batch 或 imgsz 太大 | 先 `batch=4`，再 `imgsz=512`；或 `device=cpu` 先跑通 |
| `Dataset not found` / 找不到 images | `data.yaml` 的 `path` 是相对路径，或目录名拼错 | 改绝对路径；确认 `images/train` 里真有图 |
| 训练 loss 不降，一直 0.几 | 学习率太小 / 标注全错 / 数据太少 | 先查标注（用第 3.2 节的 awk 命令），再试 `lr0=0.01` |
| **val mAP = 0** | 标注格式错（未归一化、中心点写成左上角、类别从 1 开始、txt 名和图名不一致） | 逐条对照 3.2 的三条必踩错误，八成是其中之一 |
| 某个类别 AP 一直是 0 | 类别不均衡，这个类样本太少；或 `names` 顺序和标注编号对不上 | 补样本，或检查 `data.yaml` 的 `names` 顺序 |
| Windows 上 `DataLoader worker ... exited unexpectedly` | `workers` 太多 / 共享内存问题 | `workers=0` 或 `workers=2` |
| 路径含中文报错 | OpenCV / 部分库不支持非 ASCII 路径 | 数据集和输出目录**全用英文**，一次省掉三小时 |
| 导出的 ONNX 结果和 PyTorch 差很多 | 预处理没对齐（归一化、letterbox、通道顺序） | 用同一张图、同一份预处理，逐层对比输出 |
| `yolo: command not found` | 没激活虚拟环境，或没装进 PATH | `python -m ultralytics ...` 也行；先 `source .venv/bin/activate` |

## 10. 从 0 到 1 的完整 checklist

> [!example] 动手主线：10 步训出自己的模型
> 1. [ ] 建 venv，装 torch（CPU 版）+ `ultralytics`，`yolo version` 能打印版本
> 2. [ ] 跑通 5 行推理，看到图上有框，打印出 `boxes.data.shape`
> 3. [ ] 确定 1-2 个类别（别一上来就 10 类），写清定义：什么算"安全帽"，什么不算
> 4. [ ] 采集 20-50 张**现场**照片（同一台设备、同一个光照条件），统一命名 `img_001.jpg`
> 5. [ ] 用 LabelImg 标注，导出 YOLO 格式；用 awk 命令检查所有值都在 0-1
> 6. [ ] 按 8:2 划分 `images/train`、`images/val`，标签放同名 `labels/` 下
> 7. [ ] 写 `data.yaml`（绝对 `path`、`names` 从 0 开始、英文小写）
> 8. [ ] `yolo detect train data=mydata.yaml model=yolo26n.pt epochs=30 imgsz=320 batch=8` 先跑小规模验证流程通不通
> 9. [ ] 看 `results.png`：loss 是否下降、mAP 是否上升；通了再上 `epochs=100 imgsz=640`
> 10. [ ] `yolo detect val` 拿最终指标 → `yolo export format=onnx` → 用 Netron 打开确认输入是 `1×3×640×640`、输出是 `1×84×8400`
>
> **验收标准**：
> - [ ] `runs/detect/train/weights/best.pt` 存在
> - [ ] 验证集 mAP50 明显大于 0（20 张图的小数据集，0.5 以上就算成功）
> - [ ] 导出的 `.onnx` 文件能被 Netron 打开，输入输出形状符合预期
> - [ ] 你能用一句话解释：如果 mAP 是 0，你第一步查什么（答案：标注格式）

## 11. 本章小结

| 环节 | 关键点 |
|---|---|
| 环境 | venv + `pip install ultralytics`；CPU 版 torch 够起步 |
| 推理 | `YOLO("yolo26n.pt")` → `r.boxes.xyxy / conf / cls` |
| 标注 | `class cx cy w h`，**全归一化**，cx/cy 是**中心点**，class 从 0 开始 |
| 目录 | `images/{train,val}` + **同名** `labels/{train,val}` + `data.yaml` |
| 训练 | `epochs/imgsz/batch/device/patience/freeze/lr0`，imgsz 是 32 的倍数 |
| 迁移学习 | 用 COCO 预训练权重，通用特征复用；小数据才 freeze |
| 看曲线 | loss 三条 + mAP；train 降 val 升 = 过拟合 |
| 验证 | `yolo detect val` + 混淆矩阵 + 按业务调 conf |
| 导出 | `.pt` → ONNX（通用 IR）→ tflite/ncnn；INT8 省 4 倍但掉点 |
| 排查顺序 | 标注 → 数据划分 → 参数 → 模型；**80% 的问题在标注** |

## 12. 自测题（8 题）

1. 为什么必须用虚拟环境？不用的后果是什么？
2. 一段标注 `1 200 150 200 200` 有什么问题？正确写法大概是什么样？
3. `data.yaml` 里 `names` 的顺序和标注文件里的类别编号是什么关系？顺序写反会怎样？
4. `batch` 从 8 改到 64，可能发生什么？`imgsz` 从 640 改到 1280 呢？
5. 训练 loss 一直降、验证 mAP 涨到 0.6 后开始下降，这是什么问题？三个可选对策。
6. 训练完 val mAP 是 0，你按什么顺序排查？
7. 为什么导出 ONNX 之后还要再导出 TFLite/NCNN，而不是直接用 ONNX？
8. 你的模型在验证集 mAP50 = 0.85，装到现场只有 0.4。列出三个最可能的原因。

<details>
<summary>点击查看答案</summary>

1. 虚拟环境把项目的依赖（torch、numpy 版本）和系统 Python 隔离。不用的话，不同项目对同一个包的版本要求会互相覆盖，最后 `import` 报奇怪的错；而且系统包管理器（apt 等）管理的 Python 被 pip 改坏后很难恢复。
2. 三个问题：`cx cy w h` **没有归一化**（200、150、200、200 都大于 1）；`class 1` 若本意是"第一个类"，应该写 0；另外 200/200 的宽高在 640×480 图上意味着框超出边界。正确形式：`0 0.3125 0.3125 0.3125 0.4167`。
3. `names` 的第 k 项（或 key 为 k 的那项）就是 id = k 的类名。顺序写反 → 模型把 A 类学成 B 类，accuracy 看着正常但全部标签错位，混淆矩阵会呈现"整块非对角"。
4. `batch=64`：显存需求约 8 倍，很可能 `CUDA out of memory`；显存够的话梯度更稳、训练更快，但小数据集上大 batch 可能泛化变差（迭代次数变少）。`imgsz=1280`：显存和耗时约 4 倍（面积比），小目标变准，大 batch 就更容易爆。
5. 过拟合。对策：① 加数据 / 加数据增强（`hsv_v`、`scale`、`mosaic`）；② 早停（`patience=30`）；③ 减小模型（n → 更小）或加正则（weight decay、dropout）；④ 减少 epochs。
6. ① 看标注值是否都在 0-1、cx/cy 是否是中心点；② 查 txt 文件名和图片是否同名同路径；③ 查 `data.yaml` 的 `path`/`names`；④ 确认 val 目录里真的有图有标签；⑤ 最后才怀疑学习率/模型。
7. ONNX 只是**图和算子的通用描述**，它需要运行时（onnxruntime）来解释执行，而手机上/MCU 上往往没有、也不划算。TFLite/NCNN 是针对特定硬件优化过的**执行引擎 + 权重格式**，能做算子融合、INT8 量化、NEON 指令优化。ONNX 是"中间语言"，TFLite/NCNN 是"针对平台的机器码"。
8. 最可能：① **域偏移**——现场光照/角度/背景和训练集不同；② **类别定义不一致**——现场出现训练集里没有的相似物体；③ **预处理不一致**——部署时忘了 `/255` 或 letterbox 方式不同；④ 摄像头分辨率/镜头畸变导致目标尺度和训练时差很多。

</details>

## 13. 卡住了怎么办

| 现象 | 原因 | 解法 |
|---|---|---|
| `ModuleNotFoundError: No module named 'ultralytics'` | 没激活 venv，或装到了别的 Python | `source .venv/bin/activate` 后 `pip show ultralytics` |
| 训练特别慢，GPU 利用率低 | `workers` 太小、数据在机械盘 | `workers=4~8`；`cache=True`（内存够的话） |
| 每轮都很慢但显存没满 | `imgsz` 太大 / 模型太大 | 先 `imgsz=320` 验证流程，再往上加 |
| 权重下载失败 | 网络问题 | 手动下载 `.pt` 放到当前目录，`model="./yolo26n.pt"` |
| 导出 tflite 报 calibration 相关错误 | `int8=True` 没给 `data=` | 加 `data=mydata.yaml` 提供校准集 |
| 训练中断了 | 断电/超时 | `yolo detect train resume=True model=runs/detect/train/weights/last.pt` |

## 14. 延伸

1. 下一章：[[10-单片机做人脸识别：可行性、选型与架构]] —— 现在你知道一帧图多大、模型多大，可以算清楚"哪块板子能干哪件事"了。
2. Ultralytics 官方文档的 `Modes → Train / Val / Export` 三页，参数表最权威。
3. 装个 Netron（免费的模型可视化工具），打开你导出的 ONNX，能直接看到 `1×3×640×640` 的输入和 `1×84×8400` 的输出，比看十篇博客有用。
