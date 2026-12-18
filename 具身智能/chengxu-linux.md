# Linux mv 命令详解（改名+移动 二合一）

`mv` 是 **move** 的缩写，**Linux 里最核心的命令之一**，它有两个核心作用：

1. **给文件/目录改名**（最常用）
2. **移动文件/目录**
## 一、mv 基础语法

```
mv 原名称 新名称      # 改名
mv 要移动的文件 目标目录  # 移动
```
## 二、给 文件 / 目录 改名（你最需要的）

### 1. 给文件改名

```
# 把 note.txt 改成 info.txt
mv note.txt info.txt
```

### 2. 给目录改名

```
# 把 cxk 目录改成 test 目录
mv cxk test
```

✅ **重点**：**文件和目录改名用法完全一样**，不用区分！

---

## 三、移动文件/目录

### 1. 移动文件到目录里

```
# 把 note.txt 移动到 cxk 目录中
mv note.txt cxk/
```

### 2. 移动目录到另一个目录

```
# 把 cxk 目录移动到 /tmp 下
mv cxk/ /tmp/
```

---

## 四、你现在的场景实战

你要在 `/root/cxk` 里操作，举个例子：

```
# 进入目录
cd cxk

# 给文件改名
mv note.txt new_note.txt

# 回到上一级，给目录改名
cd ..
mv cxk my_cxk
```

---

## 五、超实用小技巧

1. **强制覆盖不提示**
    
    ```
    mv -f 原文件 目标
    ```
    
2. **移动前先询问**（安全）
    
    ```
    mv -i 原文件 目标
    ```
    

1. **`mv` = 改名 + 移动**，一个命令搞定两件事
2. **改名**：`mv 旧名 新名`
3. **移动**：`mv 文件 目录`
4. 文件、目录改名用法**完全相同**

# linux 的基本操作

2026-08-02    1518字    4分钟    Chenxu    [计算机的第零课](https://www.chenxutalk.top/tags/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%9A%84%E7%AC%AC%E9%9B%B6%E8%AF%BE/)

文章目录

- [先认识终端](https://www.chenxutalk.top/posts/study/cs0/linux-basic/#%e5%85%88%e8%ae%a4%e8%af%86%e7%bb%88%e7%ab%af)
- [文件与目录](https://www.chenxutalk.top/posts/study/cs0/linux-basic/#%e6%96%87%e4%bb%b6%e4%b8%8e%e7%9b%ae%e5%bd%95)
- [查看与编辑文件](https://www.chenxutalk.top/posts/study/cs0/linux-basic/#%e6%9f%a5%e7%9c%8b%e4%b8%8e%e7%bc%96%e8%be%91%e6%96%87%e4%bb%b6)
- [权限](https://www.chenxutalk.top/posts/study/cs0/linux-basic/#%e6%9d%83%e9%99%90)
- [安装软件](https://www.chenxutalk.top/posts/study/cs0/linux-basic/#%e5%ae%89%e8%a3%85%e8%bd%af%e4%bb%b6)
- [进程与后台](https://www.chenxutalk.top/posts/study/cs0/linux-basic/#%e8%bf%9b%e7%a8%8b%e4%b8%8e%e5%90%8e%e5%8f%b0)
- [其他命令](https://www.chenxutalk.top/posts/study/cs0/linux-basic/#%e5%85%b6%e4%bb%96%e5%91%bd%e4%bb%a4)

前面几章我们聊了设备、环境、提问和更舒适地写代码。但如果你想真正"拥有"一台服务器、把服务跑在云端，或者只是想在一个干净的类 Unix 系统里愉快地折腾，linux 几乎是绕不开的一课。

## 终端

linux 的世界里，绝大多数操作都发生在终端（Terminal）里。打开终端后，你会看到一个光标在闪烁，它等着你输入命令。每条命令通常长这样：

```fallback
命令 参数1 参数2 ...
```

fallback

比如 `ls -l /home` 表示"以列表形式（`-l`）列出 `/home` 目录下的内容"。

## 文件与目录

linux 里"一切皆文件"，理解目录结构是最优先的事。

- `pwd`：打印当前所在目录（Print Working Directory）。当你不知道自己在哪时，先敲它。
- `ls`：列出当前目录内容。常用 `ls -l`（详细列表）和 `ls -a`（含隐藏文件，隐藏文件以 `.` 开头）。
- `cd 目录`：进入某个目录。`cd ..` 回到上一级，`cd ~` 回到家目录，`cd -` 回到上一次所在目录。
- `mkdir 名字`：新建目录（Make Directory）。加 `-p` 可一次性创建多级目录，如 `mkdir -p a/b/c`。
- `touch 文件名`：新建一个空文件，或更新已有文件的时间戳。
- `cp 源 目标`：复制文件或目录（复制目录需加 `-r`，表示递归）。
- `mv 源 目标`：移动文件，也常用来重命名（比如 `mv old.txt new.txt`）。
- `rm 文件`：删除文件。删除目录需加 `-r`；`rm -rf 目录` 会强制递归删除且不询问。

## 查看与编辑文件

- `cat 文件`：一次性把文件内容全部打印到屏幕上，适合短文件。
- `less 文件`：分页查看文件，适合长文件。用 `空格` 翻页，`q` 退出。
- `head -n 10 文件` / `tail -n 10 文件`：只看文件开头 / 结尾的若干行。`tail -f 文件` 还能实时跟踪文件新增内容，看日志时非常有用。
- 编辑文件可以用我们之前讲过的 `Vim`（输入 `vim 文件名` 即可），或者更简单的 `nano`（对新手友好，界面底部有操作提示）。

## 权限

linux 是个多用户系统，每个文件和目录都有"谁能看、谁能改、谁能执行"的权限。

用 `ls -l` 看到的最左边一串字符，形如 `drwxr-xr-x` 或 `-rw-r--r--`，就描述了权限。简单理解：

- 第一位 `d` 表示目录，`-` 表示普通文件；
- 后面九位分成三组，分别是"文件拥有者 / 同组用户 / 其他所有人"的权限，`r` 读、`w` 写、`x` 执行。

修改权限常用 `chmod`，例如：

```fallback
chmod +x script.sh   # 给所有人添加执行权限
chmod 755 script.sh  # 用数字表示：拥有者可读写执行，其他人可读执行
```

fallback

一般情况下你不需要深究权限位的计算，记住"想让脚本能跑就 `chmod +x`“就够了。

## 安装软件

在 linux 上装软件，通常不用去浏览器下载安装包，而是用"包管理器"一行命令搞定。不同发行版命令不同：

- Debian / Ubuntu 系：`sudo apt update` 更新软件源，然后 `sudo apt install 软件名`。
- CentOS / Rocky 系：`sudo yum install 软件名` 或 `sudo dnf install 软件名`。
- Arch 系：`sudo pacman -S 软件名`。

`sudo` 表示"以管理员（root）身份执行”，涉及系统级改动时都需要它，使用前要输入你的密码，并且也需要你有 sudo 权限才能执行。

## 进程与后台

- `ps aux`：查看当前运行的进程列表。配合管道 `ps aux | grep 进程名` 可过滤出你关心的进程。
- `top` / `htop` / `btop`：实时查看系统资源占用（CPU、内存）和进程，按 `q` 退出。
- `kill 进程号`：结束某个进程。强制结束用 `kill -9 进程号`。

## 其他命令

- `clear`：清屏（快捷键 `ctrl+l`）。
- `echo 文本`：把文本打印出来，常用来查看变量，如 `echo $PATH`。
- `wget 网址` / `curl 网址`：从网络下载文件或请求接口。
- `find 路径 -name "文件名"`：在目录里按名字找文件。不过对于查找更推荐使用`locate`指令，`locate`会事先做一个索引，查询速度比`find`快很多。
- `|`（管道）：把前一个命令的输出，作为后一个命令的输入，例如 `ls -l | grep log` 只显示含 “log” 的行。
- `>` / `>>`：重定向输出，把命令结果写进文件。`>` 覆盖，`>>` 追加。

# 启动我的服务

2026-08-02    1574字    4分钟    Chenxu    [计算机的第零课](https://www.chenxutalk.top/tags/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%9A%84%E7%AC%AC%E9%9B%B6%E8%AF%BE/)

文章目录

- [直接运行](https://www.chenxutalk.top/posts/study/cs0/start-my-service/#%e7%9b%b4%e6%8e%a5%e8%bf%90%e8%a1%8c)
- [nohup](https://www.chenxutalk.top/posts/study/cs0/start-my-service/#nohup)
- [tmux](https://www.chenxutalk.top/posts/study/cs0/start-my-service/#tmux)
- [docker](https://www.chenxutalk.top/posts/study/cs0/start-my-service/#docker)
- [该怎么选](https://www.chenxutalk.top/posts/study/cs0/start-my-service/#%e8%af%a5%e6%80%8e%e4%b9%88%e9%80%89)

上一章我们学会了在 linux 上基本的走动和搬东西。现在你写了一个程序——比如一个网站后端、一个机器人、或者一个定时任务——接下来最自然的问题是：**怎么让它跑起来，而且关掉终端也不挂？**

这看似简单，却是新手最容易踩坑的地方。很多人第一次在服务器上运行程序，一关终端，程序就跟着死了。本章就来讲三种最常见的"让服务活下去"的方式：直接启动、`nohup`、以及更优雅的 `tmux` 和 `docker`。

## 直接运行

假设我们有一个脚本 `server.py`，最简单的方式就是：

```fallback
python server.py
```

fallback

程序会在前台运行，终端被它占用，你能实时看到它的输出。好处是简单直观，坏处也明显：

- 终端不能关，一关程序就可能被结束；
- 终端卡住，没法干别的事。

所以直接运行只适合"临时看一下程序能不能跑"的场景，真正的服务不能这么搞。

## nohup

“关掉终端程序就死”，根本原因是终端关闭时会向它启动的子进程发送一个"挂断（HUP）“信号。把程序放到后台，再让它忽略这个信号，就能活下来——这就是 `nohup` 的用途。

```fallback
nohup python server.py > output.log 2>&1 &
```

fallback

拆开看：

- `nohup`：忽略 HUP 挂断信号；
- `> output.log 2>&1`：把程序的正常输出和错误输出都写进 `output.log`（`2>&1` 表示"错误也归到标准输出去”）；
- `&`：把程序放到后台运行，终端立刻归还给你。

之后你可以关掉终端，程序仍在运行。想看它在干嘛，就 `cat output.log` 或 `tail -f output.log`。

如果想停掉它，可以使用上一章学的 `ps aux | grep server.py` 找到进程号，再 `kill 进程号`。

`nohup` 胜在零依赖、一行搞定，适合临时跑个小服务。但它管理起来比较原始——进程号得自己记，日志得自己重定向，重启得手动来。

## tmux

如果你希望像在本地一样，随时重新连回那个正在运行程序的"窗口"，`tmux` 是最好的选择。

`tmux` 是一个终端复用器，它能创建一个"会话（session）"，会话里的程序独立于你的登录终端运行。你断开 SSH 连接，会话里的程序照跑不误；下次连上来，把会话"接回来"就行。

常用操作：

- `tmux new -s 名字`：新建一个名为"名字"的会话；
- `tmux attach -t 名字`：重新接入该会话；
- 在会话内按 `ctrl+b` 再按 `d`： detachment，脱离会话但保持运行（detach）；
- `tmux ls`：列出所有会话；
- `tmux kill-session -t 名字`：关闭某个会话。

典型流程：

```fallback
tmux new -s myserver     # 新建会话
python server.py         # 在会话里跑程序
ctrl+b 然后 d            # 脱离，程序继续跑
# ... 之后任意时候 ...
tmux attach -t myserver  # 回来看它
```

fallback

`tmux` 没有 `nohup` 那种日志重定向的麻烦，你能随时"回到现场"看到实时输出，对新手非常友好。它的缺点是：服务器重启后会话就没了，需要手动重新拉起。

## docker

前面几种方式，程序都直接跑在服务器的操作系统上。一旦换台机器、或者环境稍有不同，就可能"在我电脑上能跑"。`docker` 的思路是：**连环境带程序，一起打包成一个"镜像"，在哪台机器上都能原样跑**。

一个最基础的 `Dockerfile` 长这样（以 Python 为例）：

```dockerfile
FROM python:3.11-slim      # 基于官方 Python 镜像
WORKDIR /app               # 设定工作目录
COPY . .                   # 把当前目录文件复制进去
RUN pip install -r requirements.txt  # 装依赖
CMD ["python", "server.py"]          # 容器启动时执行的命令
```

dockerfile

构建并运行：

```fallback
docker build -t myserver .          # 构建镜像，命名为 myserver
docker run -d -p 8000:8000 myserver # 后台运行容器，把 8000 端口映射出来
```

fallback

- `-d`：后台（detached）运行；
- `-p 宿主机端口:容器端口`：把容器内的端口暴露到服务器上。

查看与停止：

```fallback
docker ps            # 看正在运行的容器
docker logs 容器ID    # 看容器日志
docker stop 容器ID    # 停止容器
```

fallback

`docker` 的优点在于一致性：开发、测试、生产环境完全一致，不用纠结环境问题，这也是正式开发时的规范做法。

## 该怎么选

- 临时验证程序对不对：直接前台运行；
- 临时跑个小服务、懒得装额外东西：`nohup ... &`；
- 想随时回来看输出、在服务器上长期开发调试：`tmux`；
- 要交付、要部署、要保证跨机器一致：`docker`。



