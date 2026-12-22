# Git 与 GitHub 使用手册

从零开始：概念、命令、GitHub 设置、SSH 与 HTTPS、备份、推送机制、常见故障处理。以本机 Obsidian 笔记库的真实配置为例。

---

## 目录

1. [Git 是什么](#1-git-是什么)
2. [安装与初始配置](#2-安装与初始配置)
3. [四个区域与核心概念](#3-四个区域与核心概念)
4. [Git 如何判断文件变化](#4-git-如何判断文件变化)
5. [高频命令速查](#5-高频命令速查)
6. [.gitignore：哪些文件不提交](#6-gitignore哪些文件不提交)
7. [GitHub 仓库设置](#7-github-仓库设置)
8. [两种传输方式：HTTPS 与 SSH](#8-两种传输方式https-与-ssh)
9. [SSH 完整配置流程](#9-ssh-完整配置流程)
10. [推送与拉取机制](#10-推送与拉取机制)
11. [冲突处理](#11-冲突处理)
12. [备份方法](#12-备份方法)
13. [日常操作清单](#13-日常操作清单)
14. [Obsidian 自动同步](#14-obsidian-自动同步)
15. [本次实操踩过的坑](#15-本次实操踩过的坑)
16. [换电脑迁移步骤](#16-换电脑迁移步骤)
17. [危险操作红线](#17-危险操作红线)

---

## 1. Git 是什么

Git 是一个**分布式版本控制系统**。它解决三个问题：

1. **记录历史**：每次提交保存整个项目的快照，随时能回到过去
2. **对比差异**：知道哪些文件改了、改了什么
3. **多人/多设备协作**：通过远程仓库同步

GitHub 只是托管 Git 仓库的网站，不是 Git 本身。没有网络时，本地 Git 照样能提交、能看历史。

**关键认知**：Git 存的不是"差异"，而是**完整快照**。未修改的文件复用同一个对象，所以不会成倍占空间。`git diff` 是显示时临时计算出来的。

---

## 2. 安装与初始配置

### 检查是否安装

```bash
git --version
```

macOS 没安装时，执行 `xcode-select --install`，或 `brew install git`。

### 必须配置的两项

```bash
git config --global user.name "cxk16"
git config --global user.email "mzcoo1@163.com"
```

这两项会写进每次提交的 author 字段，GitHub 靠邮箱把提交关联到你的账号。**没配置时 `git commit` 会直接失败。**

> [!NOTE] 创建 .gitignore
 暂存所有文件
git add -A
 第一次提交
git commit -m "feat: 学习记录器 v1.0 — Swing + MySQL/SQLite 双实现 + 模块化侧边栏"
确认分支叫 main（Git 新版默认就是 main）
git branch -M main
 推送并建立追踪（-u 只需第一次）
git push -u origin main
关键点：必须先 commit，push 才有东西可推。你之前报的`src refspec main does not match any` 就是「分支不存在/没有提交」。
# 5. 推送并建立追踪（-u 只需第一次）
git push -u origin main
### 查看与修改

```bash
git config --global --list          # 看所有全局配置
git config --global user.email      # 看单项
```

`--global` 影响本机所有仓库；去掉它只影响当前仓库（优先级更高）。

### 建议顺手配的三项

```bash
git config --global alias.st "status -sb"
git config --global alias.lg "log --oneline --graph --decorate -10"
git config --global http.version HTTP/1.1   # 跨境网络更稳
```

之后 `git st`、`git lg` 就够用了。

---

## 3. 四个区域与核心概念

```text
工作区            暂存区(index)        本地仓库(HEAD)        远程仓库(origin)
你看到的文件  →   git add  →        git commit  →       git push  →
              ←   git restore      ←   git reset          ←   git pull
```

| 区域 | 位置 | 作用 |
|-|-|-|
| 工作区 | 磁盘上的文件 | 你正在编辑的内容 |
| 暂存区 | `.git/index` | 下次提交要包含的快照 |
| 本地仓库 | `.git/objects` | 所有提交历史 |
| 远程仓库 | GitHub | 备份与协作 |

### 常用术语

| 术语 | 含义 |
|-|-|
| commit | 一次提交，含快照、作者、时间、说明、父提交指针 |
| branch | 指向某个提交的可移动指针，默认 `main` |
| HEAD | 当前所在分支/提交的指针 |
| origin | 远程仓库的默认别名 |
| origin/main | 远程 main 分支在本地的一个"书签"，供对比用 |
| tracking | 本地分支与远程分支的绑定关系，绑定后可直接 `git push` |
| fast-forward | 快进：本地没有新提交，直接移动指针 |
| rebase | 变基：把自己的提交"接"到另一条历史后面，会改写哈希 |

### 一次提交包含了什么

```text
commit 8b5d52a
  tree      → 整个项目的目录结构快照
  parent    → 上一个提交
  author    → 名字、邮箱、时间
  committer → 同上
  message   → 提交说明
```

---

## 4. Git 如何判断文件变化

这是最容易被误解的一点：**Git 按内容判断，不按修改时间。**

### 三步机制

1. 每个文件内容算一个哈希（SHA-1/SHA-256），存成 blob 对象
2. 内容相同 → 哈希相同 → 视为没变
3. 暂存区里缓存了文件大小和 mtime，没变时跳过重算，所以 `git status` 很快

### `git status` 实际在比什么

```text
工作区 vs 暂存区   → 显示 "modified"（改了还没 add）
暂存区 vs 上次提交 → 显示 "Changes to be committed"（已 add 待 commit）
工作区新文件       → 显示 "untracked"（未跟踪）
```

### 状态对照

| 状态 | 含义 | 下一步 |
|-|-|-|
| untracked | 新文件，Git 不管 | `git add` 或写进 `.gitignore` |
| modified | 已跟踪文件被改 | `git add` |
| staged | 已加入暂存区 | `git commit` |
| deleted | 文件被删 | `git add`（记录删除）或 `git restore` 恢复 |
| clean | 与上次提交一致 | 无 |

---

## 5. 高频命令速查

### 查看

```bash
git status                 # 当前状态
git status -sb             # 精简版，第一行显示与远程的差距
git diff                   # 工作区 vs 暂存区
git diff --staged          # 暂存区 vs 上次提交
git log --oneline -10      # 最近 10 次提交
git log --oneline --graph  # 带分支图
git show <commit>          # 某次提交的详情
git remote -v              # 远程地址
git branch -vv             # 本地分支与跟踪关系
```

### 提交

```bash
git add 文件名              # 添加指定文件
git add .                   # 添加当前目录所有变化
git add -A                  # 添加整个仓库所有变化
git commit -m "说明"        # 提交
git commit --amend -m "新说明"   # 修改上一次提交（未推送时）
```

提交说明的写法建议：

```text
feat: 新增去重功能
fix: 修复重名文件覆盖问题
docs: 补充使用说明
chore: 同步配置
```

### 分支

```bash
git branch                  # 列出本地分支
git branch -a               # 含远程分支
git switch -c 新分支         # 创建并切换
git switch main             # 切换
git merge 分支              # 合并到当前分支
```

### 撤销

```bash
git restore 文件             # 丢弃工作区修改（危险）
git restore --staged 文件    # 从暂存区撤出，保留修改
git reset --soft HEAD~1      # 撤销上次提交，改动留在暂存区
git reset HEAD~1             # 撤销上次提交，改动留在工作区
git reset --hard HEAD~1      # 撤销并丢弃改动（非常危险）
git revert <commit>          # 反向提交，安全，用于已推送的历史
```

### 远程

```bash
git clone <地址>             # 克隆仓库
git remote add origin <地址> # 添加远程
git remote set-url origin <地址>  # 修改远程地址
git fetch origin             # 拉取远程信息，不改工作区
git pull                     # fetch + merge
git pull --rebase            # fetch + rebase（历史更直）
git push                     # 推送
git push -u origin main      # 首次推送并绑定上游
git push -f                  # 强制覆盖（危险）
```

`add` 与 `set-url` 的区别：`add` 是新建远程，名字重复会报"远程 origin 已经存在"；改地址必须用 `set-url`。

---

## 6. .gitignore：哪些文件不提交

在仓库根目录建 `.gitignore`，每行一个规则：

```gitignore
# 系统文件
.DS_Store

# 运行时生成
__pycache__/
*.pyc
reports/

# 大文件
*.exe
*.iso
*.zip

# 嵌套的独立仓库
Python/
苍穹外卖项目/
```

### 规则语法

| 写法 | 含义 |
|-|-|
| `文件名` | 任意层级的同名文件 |
| `目录/` | 任意层级的该目录 |
| `/文件` | 只匹配根目录 |
| `*.log` | 所有 log 文件 |
| `!keep.log` | 例外，不忽略 |

### 两个必须知道的坑

**坑一：已跟踪的文件，加 ignore 不生效**

```bash
git rm --cached 文件名      # 停止跟踪，磁盘文件保留
git commit -m "chore: 停止跟踪 xxx"
```

**坑二：删除追踪不等于从历史消失**

旧提交里的文件仍在。要彻底移除必须重写历史（`git filter-repo`）或重建仓库。

### 检查某文件为什么被忽略

```bash
git check-ignore -v 路径
```

---

## 7. GitHub 仓库设置

### 新建仓库

打开 https://github.com/new：

| 项 | 建议 |
|-|-|
| Repository name | 英文、短、无空格 |
| 可见性 | 私人笔记选 **Private** |
| Add a README file | **不勾**（避免首推冲突） |
| Add .gitignore | **不勾** |
| Choose a license | **不选** |

### README 显示规则

GitHub 只认仓库**根目录**下名字精确为以下之一：

```text
README.md      README.rst     README.txt
```

常见错误：文件名写成 `REAME.md`、`README_xxx.md`、放在子目录里，都不会显示在主页。

### 默认分支

新建仓库默认 `main`。本地如果不是 main：

```bash
git branch -M main
```

### Contributors 从哪来

GitHub 统计**当前分支可达提交**的作者邮箱。所以：

- 从别人仓库 clone 来的项目，Contributors 会显示原作者
- 想只保留自己：重写历史或重建仓库
- 邮箱必须是你账号里验证过的，否则提交不会关联到你的头像

---

## 8. 两种传输方式：HTTPS 与 SSH

| 对比项 | HTTPS | SSH |
|-|-|-|
| 地址 | `https://github.com/用户/仓库.git` | `git@github.com:用户/仓库.git` |
| 认证 | 用户名 + Personal Access Token | 本机密钥对 |
| 首次配置 | 网页生成 token | 生成密钥 + 公钥登记 |
| 之后 | 钥匙串记住，免输 | 永久免输 |
| 过期问题 | token 会过期 | 不过期 |
| 端口 | 443 | 22（可改走 443） |
| 适用 | 公司网络只放行 443 | 长期个人使用 |

### HTTPS 完整流程

**1. 生成 token**

https://github.com/settings/tokens → Generate new token (classic) → 勾 `repo` → 生成 → 复制 `ghp_xxx`（只显示一次）

**2. 推送**

```bash
git push -u origin main
# 用户名：cxk16
# 密码：粘贴 token
```

macOS 的 `osxkeychain` 会记住，下次不再问。

**3. 手动让 git 记住（可选）**

```bash
git config --global credential.helper osxkeychain
```

### SSH 原理

一对密钥：

```text
~/.ssh/id_ed25519       私钥，绝不能外传
~/.ssh/id_ed25519.pub   公钥，登记到 GitHub
```

推送时 GitHub 发随机挑战，本地用私钥签名，GitHub 用公钥验证。私钥从不离开本机。

**公钥可以公开，私钥泄露等于别人能操作你的仓库。**

### 什么时候该换

- HTTPS 报 `could not read Username`、`Authentication failed` → token 问题
- `github.com:443` 连不上但 `ssh.github.com:443` 通 → 换 SSH
- 不想每 90 天换 token → 换 SSH

---

## 9. SSH 完整配置流程

### 第一步：生成密钥

```bash
ssh-keygen -t ed25519 -C "你的邮箱"
```

一路回车即可。想免密自动同步就不设密码；想更安全可设 passphrase（每次需解锁）。

生成的文件：

```text
~/.ssh/id_ed25519       私钥（权限 600）
~/.ssh/id_ed25519.pub   公钥
```

### 第二步：登记公钥

**方式一：网页**

```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

打开 https://github.com/settings/keys → New SSH key → 粘贴 → Add。

**方式二：API（网页打不开时）**

```bash
TOKEN=你的token    # 需要 admin:public_key 权限
curl -s -X POST https://api.github.com/user/keys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.github+json" \
  -d "{\"title\":\"macbookair\",\"key\":\"$(cat ~/.ssh/id_ed25519.pub)\"}"
```

返回带 `"id":` 即成功。

### 第三步：验证

```bash
ssh -T git@github.com
```

成功输出：

```text
Hi cxk16! You've successfully authenticated, but GitHub does not provide shell access.
```

### 第四步：切换到 SSH 地址

```bash
git remote set-url origin git@github.com:cxk16/仓库名.git
git remote -v
```

### 端口 22 被封时的解法：SSH over 443

创建或编辑 `~/.ssh/config`：

```text
Host github.com
  HostName ssh.github.com
  Port 443
  User git
```

之后 `git@github.com:...` 自动转到 `ssh.github.com:443`，命令完全不用改。

验证：

```bash
nc -z -w 5 ssh.github.com 443 && echo 可达
```

### 常见 SSH 报错

| 报错 | 原因 | 解决 |
|-|-|-|
| `Permission denied (publickey)` | 公钥没登记或粘错 | 重新复制 `.pub` 全文 |
| `Connection timed out` | 22 端口被封 | 改用 `ssh.github.com:443` |
| `Host key verification failed` | 指纹未记录 | `ssh-keyscan -p 443 ssh.github.com >> ~/.ssh/known_hosts` |
| 仍走旧地址 | 远程没改 | `git remote -v` 检查 |

---

## 10. 推送与拉取机制

### push 到底做了什么

```text
本地 main  ──►  远程 main
```

- 如果远程没有你本地的新提交（快进），直接更新指针
- 如果远程有你没有的提交，Git 拒绝，提示 `non-fast-forward`
- `-f` 强制覆盖，会**丢弃远程上你没有的提交**，只在明确要重写历史时用

### pull = fetch + merge

```bash
git fetch origin      # 只下载，不改工作区，安全
git pull              # 下载并合并
git pull --rebase     # 下载并把本地提交接到远程之后
```

`--rebase` 与默认 merge 的区别：

```text
merge：产生一个"合并提交"，历史分叉再汇合
rebase：把自己的提交重放一遍，历史是一条直线（哈希会变）
```

个人项目推荐 `--rebase`，历史干净。团队已有共享历史的分支不要随便 rebase。

### 典型分叉场景

```text
远程：A → B → C（网页上改的）
本地：A → D → E（本地提交）
```

`git pull --rebase` 后：

```text
A → B → C → D' → E'
```

然后 `git push` 成功。

### 网络不稳定时的处理

| 报错 | 原因 | 处理 |
|-|-|-|
| `Empty reply from server` | 连接被中断 | 重试；SSH 更稳 |
| `Error in the HTTP2 framing layer` | HTTP/2 抖动 | `git config --global http.version HTTP/1.1` |
| `Failed to connect to github.com port 443` | 线路阻断 | 换 SSH，或修 hosts |
| 推送卡住无输出 | 在等认证输入 | `Ctrl+C`，检查凭据 |

大仓库推送建议：

```bash
git config --global http.postBuffer 157286400
git config --global http.lowSpeedLimit 1000
git config --global http.lowSpeedTime 600
```

---

## 11. 冲突处理

冲突只在**同一文件的同一区域被两边修改**时出现。

### 解决流程

```bash
git pull --rebase origin main
# 提示 CONFLICT，打开冲突文件会看到：

<<<<<<< HEAD
你本地的内容
=======
远程的内容
>>>>>>> origin/main
```

1. 删掉 `<<<<<<<`、`=======`、`>>>>>>>` 三行标记
2. 保留想要的内容（可以两边合并）
3. 继续：

```bash
git add 冲突文件
git rebase --continue
git push
```

想放弃这次 rebase：

```bash
git rebase --abort
```

### 减少冲突的习惯

- 小步提交，一次只做一件事
- 开始工作前先 `git pull --rebase`
- 多设备不要同时编辑同一篇

---

## 12. 备份方法

### 方法一：本地 + 远程（推荐）

Git 本身就有两份：本地 `.git` 和 GitHub。换电脑、硬盘坏了都能恢复。

### 方法二：整目录打包

```bash
tar -czf ~/Desktop/备份-$(date +%Y%m%d).tgz 项目目录
```

适合临时快照，不适合长期版本管理。

### 方法三：只备份 .git

```bash
tar -czf ~/Desktop/git备份.tgz .git
```

注意：Git 对象文件可能带 `uchg`（不可变）标志，解压或删除失败时：

```bash
chflags -R nouchg .git
```

### 大文件怎么办

- GitHub 单文件上限 **100 MB**，超过直接拒绝
- 仓库建议控制在 1 GB 内
- 图片/PDF/安装包：用网盘，或 Git LFS
- `.gitignore` 排除后再 `git rm --cached` 移出追踪

---

## 13. 日常操作清单

### 单人日常（三步）

```bash
git status              # 看变化
git add -A
git commit -m "说明"
git push
```

### 多设备（开始与结束）

```bash
# 开始工作前
git pull --rebase

# 结束工作后
git add -A
git commit -m "说明"
git push
```

### 首次把本地文件夹传到 GitHub

```bash
cd 项目目录
git init
git add .
git commit -m "init: 初始提交"
git branch -M main
git remote add origin <仓库地址>
git push -u origin main
```

### 换远程仓库地址

```bash
git remote set-url origin <新地址>
git push -u origin main
```

---

## 14. Obsidian 自动同步

插件：**Obsidian Git**（设置名显示为 `Git`）

### 推荐配置

| 设置项 | 值 | 说明 |
|-|-|-|
| Vault backup interval | 15 分钟 | 提交间隔 |
| Auto push interval | 15 分钟 | 推送间隔（为 0 则永不推） |
| Auto pull interval | 30 分钟 | 拉取间隔 |
| Auto pull on boot | 开 | 启动先同步 |
| Pull before push | 开 | 减少冲突 |
| Different interval for commit and push | 关 | 提交推送同频 |
| Commit message | `vault backup: {{date}}` | 自动说明 |

### 手动触发一次

命令面板（`Cmd+P`）搜索：

```text
Git: Commit-and-sync
```

注意插件显示名是 `Git`，不是 `Obsidian Git`。

### 状态判断

```bash
git status -sb
# ## main...origin/main        同步
# ## main...origin/main [ahead 2]   有提交没推
```

---

## 15. 本次实操踩过的坑

| 现象 | 根因 | 解决 |
|-|-|-|
| `源引用规格 main 没有匹配` | 一个 commit 都没有，分支不存在 | 先 commit 再 push |
| commit 失败无提示 | `user.name` 为空 | `git config --global user.name` |
| `远程 origin 已经存在` | 重复 `add` | 用 `remote set-url` |
| `could not read Username` | HTTPS 无凭据 | 输入 token 或换 SSH |
| `Error in the HTTP2 framing layer` | HTTP/2 在弱网下出错 | 切 HTTP/1.1 |
| `github.com:443` 超时 | 线路阻断 | 改 hosts 或 SSH over 443 |
| `Permission denied (publickey)` | 公钥没登记 | 粘贴 `.pub` 到 GitHub |
| `cannot lock ref ... is at ...` | 远程在你操作期间被更新 | `git fetch` 后重新推 |
| `正在添加嵌入式 git 仓库` | 子目录里有 `.git` | `git rm --cached 目录` 并忽略 |
| 推送被拒：文件过大 | 单文件超 100 MB | 移出追踪并加入 `.gitignore` |
| README 不显示 | 文件名不是 `README.md` | 重命名到根目录 |
| Contributors 有原作者 | 历史里的提交作者是他 | 重建仓库或 filter-repo |

---

## 16. 换电脑迁移步骤

### 已有仓库，新设备拉取

```bash
git clone git@github.com:cxk16/仓库名.git
```

如果新设备没有 SSH 密钥：

```bash
ssh-keygen -t ed25519 -C "新设备"
pbcopy < ~/.ssh/id_ed25519.pub
# 到 GitHub 添加，然后
git clone ...
```

### 迁移前检查清单

```text
□ 旧设备已 push（git status 无 ahead）
□ .gitignore 已覆盖大文件
□ 新设备装了 git，配好 user.name/email
□ 新设备公钥已登记
□ 重要笔记有第二份备份（网盘/移动硬盘）
```

---

## 17. 危险操作红线

| 命令 | 风险 | 说明 |
|-|-|-|
| `git reset --hard` | 丢弃所有未提交修改 | 先 `git stash` 或备份 |
| `git push -f` | 覆盖远程历史 | 只在确定要重写时用 |
| `rm -rf .git` | 删除全部历史 | 文件还在，但历史不可恢复 |
| `git clean -fd` | 删除所有未跟踪文件 | 新文件可能没提交过 |
| `git checkout -- .` | 丢弃全部工作区修改 | 无法撤销 |
| 在错误仓库执行 `git add -A` | 把无关文件/大文件提交 | 提交前看 `git status` |

**通用保险**：任何危险操作前，先 `git status` 看一遍，再决定。

---

## 附：当前环境速查

```text
笔记库：/Users/macbookair/Documents/Ops-Learning-Journey
远程：  git@github.com:cxk16/obsidian_study_note.git
传输：  SSH over 443（~/.ssh/config 已配置）
分支：  main
自动同步：Obsidian Git，15 分钟提交并推送
```

日常只需要记住一条：

```bash
cd ~/Documents/Ops-Learning-Journey && git status -sb
```

看到 `## main...origin/main` 且没有 `ahead`，就说明一切正常。
