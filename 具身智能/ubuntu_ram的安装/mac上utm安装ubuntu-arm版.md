前置软件--
  UTM 是一个完全免费的 iOS 虚拟机，它基于 [QEMU](https://zhida.zhihu.com/search?content_id=205099856&content_type=Article&match_order=1&q=QEMU&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTI4NTQ1NjEsInEiOiJRRU1VIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6MjA1MDk5ODU2LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.SZfov5NRGQruu5qWCSZGxVw0QVCEXPFqG-cnsRvxmXc&zhida_source=entity)，以 Apache 2.0 许可协议开源。最初 UTM 只适配 iPhone 与 iPad，但在 2020 年 M1 芯片的问世之后，顺带为 Mac 提供了支持。
  首次打开 UTM 时，提供了两种方式创建虚拟机。
  第一种是按照预设方式，前往[虚拟机资源库](https://link.zhihu.com/?target=https%3A//mac.getutm.app/gallery/)，下载现有的虚拟机模板（UTM 官网提供了一些操作系统的预配置，部分甚至直接在[虚拟磁盘](https://zhida.zhihu.com/search?content_id=205099856&content_type=Article&match_order=1&q=%E8%99%9A%E6%8B%9F%E7%A3%81%E7%9B%98&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTI4NTQ1NjEsInEiOiLomZrmi5_no4Hnm5giLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyMDUwOTk4NTYsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.5CwHPo0gpVWApviQbfLxvlYl9bO1KFN7qvXBvZuVfJo&zhida_source=entity)内预装了操作系统），根据需要下载文件，解压出一个 .utm 扩展名的虚拟机包，然后双击打开。若读者日后需要复用该虚拟机，可以右击该虚拟机，选择“[克隆](https://zhida.zhihu.com/search?content_id=205099856&content_type=Article&match_order=1&q=%E5%85%8B%E9%9A%86&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTI4NTQ1NjEsInEiOiLlhYvpmoYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyMDUwOTk4NTYsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.pqYrpXDCupWRXQOWJXSXoxxaGuy8sSaBafifr1cXbgo&zhida_source=entity)”。
  这种方式虽然便利，但由于这些模板需要照顾到 iOS/iPadOS 版的 UTM，**其配置在 Mac 上可能不尽如人意，仍需经过手动修改后才能使用**（可见“常见问题解答”部分的 Q8）。
第二种方式是从头开始，通过如下图所示的开始页面，点击“创建一个新虚拟机”，来创建虚拟机（这里笔者已经创建好几个虚拟机了）。
以下是ubuntu的arm服务期版
https://ubuntu.com/download/server/arm
注意该版本默认命令行，没有gui
首先打开utm，第一个创建一个虚拟机
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027131826722.jpg)
![0](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261022232401996.jpg)arm版选择虚拟化
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027131902228.jpg)
然后选择linux
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027131942885.jpg)
硬件分配按照自己情况，默认4gb
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132002453.jpg)
在官网下好iso文件后，选择从iso映像启动
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132024906.jpg)
磁盘按照个人需求分配
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132049607.jpg)
选择一个共享目录，方便虚拟机内的linux使用文件
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132103911.jpg)
创建好后在左侧右键选择编辑
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132122528.jpg)
检查分配的资源，以及相关设置
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132142895.jpg)
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132149741.jpg)
保存后中间点击播放，即可开始
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132202199.jpg)
此处选择默认， 回车即可
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132219533.jpg)
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132241931.jpg)
默认即可，键盘往下选择done，回车
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132301785.jpg)
继续，默认，下一步下一步
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132329526.jpg)
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132338727.jpg)
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132352780.jpg)
此处到达磁盘分区，下一步
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132358857.jpg)
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261022233454263.jpg)
回车
[](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261027132411464.jpg)
这里是配置用户名和密码，本来想配置root用户，但是ubuntu默认配置了root，并且官方设计就是强制创建一个普通用户，这里按照个人意愿写
后面一直下一步即可，
然后中间会有一个ssh的安装
- *[X] Install OpenSSH server`** —— 已勾选，会装 SSH 服务端
- *[X] Allow password authentication over SSH`** —— 已勾选，允许用密码登录
- **No authorized key** —— 没有密钥，跳过即可
到达下一步安装完会有一个重启
此处先别重启，关闭虚拟机，然后右键编辑，最底下找到驱动器，一般有两个，找到挂着ubuntu...iso那一项cd/dvd把iso光驱那个删掉
然后进入ubuntu
![](具身智能/ubuntu_ram的安装/mac上utm安装ubuntu-arm版/file-20261022234737850.jpg)
进入后输入刚才创建的普通用户账户密码，接着会发现无法进入root账户，这是因为官方只是创建了root，但是没有配置密码
需要手动创建密码

| sudo passwd root                    |
| ----------------------------------- |
| 先输入当前用户的密码                          |
| 然后输入两遍root新密码                       |
| 看到password updated successfully就算成功 |
| 切换：                                 |
| su -     //再输入root密码                |
| 成功的话输入whoami，会输出root                |
配置完root用户后，测试网络
ping -c 3 223.5.5.5
ping -c 3 www.baidu.com
看虚拟机IP，方便后面ssh
IP a
通了就把 apt 源换成国内源（后面装软件快很多）
sudo sed -i 's|//.*archive.ubuntu.com|//mirrors.tuna.tsinghua.edu.cn|g; s|//.*security.ubuntu.com|//mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list.d/*.sources /etc/apt/sources.list 2>/dev/null
sudo apt update
接下来要配置ssh远程连接
systemctl status ssh
正常应显示active
由于ubuntu默认禁止root通过ssh登陆，要改配置，先确认root
passwd root
接着进行修改ssh配置
sudo vim /etc/ssh/sshd_config
进入文件后按i编辑，找到
\#PermitRootLogin  prohibit-password
修改成PermitRootLogin yes
然后按esc，：wq

退出后线检查语法，sudo sshd -t
重启服务
sudo systemctl restart ssh
验证配置是否生效
```
sudo sshd -T | grep -E 'permitrootlogin|passwordauth'
```
```正常输出
sudo sshd -T | grep -E 'permitrootlogin|passwordauth'
```
