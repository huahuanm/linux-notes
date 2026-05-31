# Linux 知识总结

> 来源：韩顺平《2021图解Linux全面升级》，共26章172页

---

## 第1章 Linux 开山篇 — 内容介绍

### 1.1 Linux 的应用领域

| 领域 | 说明 |
|------|------|
| **个人桌面** | 传统薄弱环节，随 Ubuntu、Fedora 等桌面环境兴起，占有率逐渐提高 |
| **服务器** | **最强领域**，免费、稳定、高效，支持 C/C++/PHP/Python/Java/Go |
| **嵌入式** | 内核最小几百KB，用于机顶盒、数字电视、手机、智能家居、物联网 |

### 1.2 Linux 概述

- Linux 是一个**开源、免费**的操作系统，稳定性、安全性、处理多并发得到业界认可
- Linux 之父：**Linus Torvalds**，也是 Git 的创作者
- Linux 吉祥物：**tux**（企鹅）
- Linux 0.01 版源码不到1万行（建议入手学习），最新版超700万行
- 主要发行版：Ubuntu、RedHat、**CentOS**、Debian、Fedora、SuSE、OpenSUSE

### 1.3 Linux 与 Unix 的关系

- Unix 诞生于贝尔实验室，Linux 受 Unix 启发由 Linus 开发
- Linux 是类 Unix 系统，但不是 Unix 的直接后代

---

## 第2章 Linux 基础篇 — Linux 入门

### 2.1 Linux 主要发行版

| 发行版 | 特点 |
|--------|------|
| **CentOS** | 基于 RedHat，免费、稳定，服务器主流选择 |
| **Ubuntu** | 桌面友好，Python 开发首选 |
| **RedHat** | 企业级，商业支持 |
| **Debian** | 社区驱动，极稳定 |

---

## 第3章 基础篇 — VM 和 Linux 安装

### 3.1 安装步骤

1. 在 BIOS 中开启 CPU 虚拟化支持
2. 安装 VMware Workstation 15.5
3. 下载 CentOS 镜像（CentOS 7.6 / CentOS 8.1）
4. 创建虚拟机并安装 CentOS
5. 安装 VMware Tools（实现文件共享、窗口自适应）

### 3.2 虚拟机核心操作

| 操作 | 说明 |
|------|------|
| **克隆** | 复制已有虚拟机，克隆前需关闭 Linux |
| **快照** | 保存当前状态，可随时恢复，避免误操作 |
| **迁移/删除** | 虚拟机本质是文件夹，拷贝/剪切即可迁移 |

### 3.3 VMware Tools 安装

```bash
# 挂载 VMware Tools 安装包后
cp /media/VMwareTools/xxx.tar.gz /opt/
cd /opt
tar -zxvf xxx.tar.gz
cd vmware-tools-distrib/
./vmware-install.pl    # 全部默认设置
# 需要 gcc 环境：gcc -v
```

共享文件夹在 `/mnt/hgfs/` 下。

---

## 第4章 Linux 基础篇 — 目录结构

### 4.1 核心原则：**在 Linux 世界里，一切皆文件**

Linux 采用**树状目录结构**，最上层是根目录 `/`。

### 4.2 目录结构速查表

| 目录 | 说明 | 重要度 |
|------|------|--------|
| `/bin` | 存放最常用命令（Binary） | ⭐常用 |
| `/sbin` | 系统管理员使用的管理程序 | |
| `/home` | 普通用户的主目录，每个用户一个子目录 | ⭐常用 |
| `/root` | 超级管理员的主目录 | ⭐常用 |
| `/boot` | 启动 Linux 的核心文件，包括内核镜像 | ⭐常用 |
| `/etc` | 所有系统管理所需的**配置文件**（如 my.conf） | ⭐常用 |
| `/usr` | 用户应用程序和文件，类似 Windows Program Files | ⭐常用 |
| `/usr/local` | 编译源码方式安装的软件存放处 | ⭐常用 |
| `/opt` | 额外安装软件的存放目录（如 Oracle） | |
| `/var` | 存放经常被修改的文件，包括各种**日志文件** | ⭐常用 |
| `/tmp` | 临时文件 | |
| `/dev` | 硬件设备以文件形式存储 | |
| `/media` | 自动识别的设备挂载点（U盘、光驱） | ⭐常用 |
| `/mnt` | 临时挂载外部存储 | ⭐常用 |
| `/lib` | 系统开机所需动态链接共享库（类似 Windows DLL） | |
| `/proc` | 虚拟目录，**系统内存的映射**，获取系统信息 | ❌不能动 |
| `/srv` | 服务启动后需提取的数据 | ❌不能动 |
| `/sys` | Linux 2.6 内核新增的 sysfs 文件系统 | ❌不能动 |
| `/lost+found` | 非法关机后存放恢复文件 | |
| `/selinux` | 安全子系统，控制程序只能访问特定文件 | |

---

## 第5章 Linux 实操篇 — 远程登录

### 5.1 远程登录工具

| 工具 | 用途 | 协议 |
|------|------|------|
| **XShell6** | 远程终端登录管理 | SSH1/SSH2/TELNET |
| **XFTP6** | 文件传输（上传/下载） | SFTP/FTP |

### 5.2 应用场景

- Linux 服务器是开发小组**共享**的
- 正式项目运行在**公网**
- 程序员需远程登录进行管理和开发
- XShell 是目前程序员首选的远程登录软件

---

## 第6章 Linux 实操篇 — Vi 和 Vim 编辑器

### 6.1 三种模式

| 模式 | 进入方式 | 功能 |
|------|---------|------|
| **正常模式** | 打开文件即进入（默认） | 移动光标、删除、复制、粘贴 |
| **插入模式** | 按 `i/I/o/O/a/A/r/R`（一般按 `i`） | 编辑文本 |
| **命令行模式** | 按 `ESC` 再输入 `:` | 保存、退出、查找、显示行号 |

### 6.2 快捷键速查

| 快捷键 | 功能 |
|--------|------|
| `yy` | 复制当前行 |
| `5yy` | 复制当前行向下5行 |
| `p` | 粘贴 |
| `dd` | 删除当前行 |
| `5dd` | 删除当前行向下5行 |
| `/关键字` + 回车 | 查找，`n` 查找下一个 |
| `:set nu` | 显示行号 |
| `:set nonu` | 取消行号 |
| `G` | 光标到文件最末行 |
| `gg` | 光标到文件最首行 |
| `u` | 撤销 |
| `20` + `Shift+G` | 光标移动到第20行 |

### 6.3 模式切换图

```
正常模式 ←→ 插入模式（i / ESC）
    ↓
命令行模式（: / ESC 返回正常模式）
```

---

## 第7章 Linux 实操篇 — 开机、重启和用户登录注销

### 7.1 关机 & 重启命令

| 命令 | 功能 |
|------|------|
| `shutdown -h now` | 立即关机 |
| `shutdown -h 1 "1分钟后关机"` | 1分钟后关机并提示 |
| `shutdown -r now` | 立即重启 |
| `halt` | 关机 |
| `reboot` | 重启 |
| `sync` | 把内存数据同步到磁盘 |

> **注意**：关机/重启前应先执行 `sync`（现代命令已内置，但习惯保留）

### 7.2 用户登录注销

- 尽量少用 root 账号，用普通用户登录后用 `su - 用户名` 切换
- `logout` 注销用户（图形界面无效，运行级别3有效）

---

## 第8章 Linux 实操篇 — 用户管理

### 8.1 用户管理命令

| 操作 | 命令 | 示例 |
|------|------|------|
| 添加用户 | `useradd 用户名` | `useradd milan` |
| 添加用户+指定家目录 | `useradd -d 目录 用户名` | `useradd -d /home/tom tom` |
| 设置/修改密码 | `passwd 用户名` | `passwd milan` |
| 删除用户(保留家目录) | `userdel 用户名` | `userdel milan` |
| 删除用户及家目录 | `userdel -r 用户名` | `userdel -r tom` |
| 查询用户信息 | `id 用户名` | `id root` |
| 切换用户 | `su - 用户名` | `su - jack` |
| 查看当前用户 | `whoami` 或 `who am i` |
| 显示当前目录 | `pwd` |

### 8.2 用户组管理

| 操作 | 命令 | 示例 |
|------|------|------|
| 新增组 | `groupadd 组名` | `groupadd wudang` |
| 删除组 | `groupdel 组名` | |
| 添加用户时指定组 | `useradd -g 组名 用户名` | `useradd -g wudang zwj` |
| 修改用户所在组 | `usermod -g 组名 用户名` | `usermod -g mojiao zwj` |

### 8.3 用户和组相关文件

| 文件 | 内容 |
|------|------|
| `/etc/passwd` | 用户配置文件：用户名:口令:用户ID:组ID:描述:主目录:登录Shell |
| `/etc/shadow` | 口令配置文件：登录名:加密口令:修改时间:最小间隔:最大间隔:警告时间 |
| `/etc/group` | 组配置文件：组名:口令:组ID:组内用户列表 |

---

## 第9章 Linux 实操篇 — 实用指令

### 9.1 运行级别（Runlevel）

| 级别 | 说明 | CentOS7 等价 |
|------|------|-------------|
| 0 | 关机 | |
| 1 | 单用户（找回密码用） | |
| 2 | 多用户无网络 | |
| **3** | **多用户有网络（命令行）** | `multi-user.target` |
| 4 | 保留 | |
| **5** | **图形界面** | `graphical.target` |
| 6 | 重启 | |

```bash
init 3          # 切换到运行级别3
init 5          # 切换到运行级别5
systemctl get-default                    # 查看当前默认级别
systemctl set-default multi-user.target  # 设置默认级别
```

### 9.2 帮助指令

```bash
man 命令        # 查看命令帮助手册
help 命令       # 查看 Shell 内置命令帮助
```

### 9.3 文件目录类指令（重点）

| 命令 | 功能 | 常用选项/示例 |
|------|------|--------------|
| `pwd` | 显示当前目录绝对路径 | |
| `ls` | 列出目录内容 | `ls -a` 显示隐藏文件，`ls -l` 列表显示 |
| `cd` | 切换目录 | `cd ~` 回家目录，`cd ..` 上一级，`cd -` 返回上次目录 |
| `mkdir` | 创建目录 | `mkdir -p /a/b/c` 创建多级目录 |
| `rmdir` | 删除空目录 | 非空目录用 `rm -rf` |
| `touch` | 创建空文件 | `touch hello.txt` |
| `cp` | 复制文件/目录 | `cp -r` 递归复制，`\cp` 强制覆盖不提示 |
| `rm` | 删除文件/目录 | `rm -rf` 递归强制删除 |
| `mv` | 移动或重命名 | `mv old new` 重命名，`mv file /dir/` 移动 |
| `cat` | 查看文件内容 | `cat -n` 显示行号，适合短文件 |
| `more` | 分页查看文件 | 空格翻页，Enter 翻行，q 退出 |
| `less` | 分页查看（更强） | 按需加载，适合大文件，支持滚动 |
| `echo` | 输出到控制台 | `echo $PATH` 输出环境变量 |
| `head` | 显示文件开头 | `head -n 5` 前5行（默认10行） |
| `tail` | 显示文件尾部 | `tail -n 5` 后5行，`tail -f` **实时追踪** |
| `>` | 输出重定向（覆盖） | `ls -l > a.txt` |
| `>>` | 输出重定向（追加） | `ls -l >> a.txt` |
| `ln` | 创建软链接 | `ln -s /root /home/myroot` 创建快捷方式 |
| `history` | 查看历史命令 | `history 10` 最近10条，`!5` 执行第5条 |

### 9.4 时间日期类

```bash
date                          # 显示当前时间
date "+%Y-%m-%d %H:%M:%S"    # 格式化显示
date -s "2020-11-03 20:02:10" # 设置系统时间
cal                           # 显示本月日历
cal 2020                      # 显示2020年日历
```

### 9.5 搜索查找类

```bash
# find — 遍历查找
find /home -name hello.txt                            # 按文件名查找
find /opt -user nobody                                 # 按拥有者查找
find / -size +200M                                     # 查找大于200M的文件（+大于，-小于）

# locate — 数据库快速定位（需先 updatedb）
locate hello.txt

# which — 查看命令所在目录
which ls

# grep + 管道 |
grep -n "yes" /home/hello.txt                          # 过滤查找，显示行号
cat hello.txt | grep "yes"                             # 与前一条等效
```

### 9.6 压缩和解压

```bash
# gzip/gunzip — 单文件压缩
gzip hello.txt           # 压缩为 .gz
gunzip hello.txt.gz      # 解压

# zip/unzip — 文件和目录压缩
zip -r myhome.zip /home/              # 递归压缩目录
unzip -d /opt/tmp myhome.zip          # 解压到指定目录

# tar — 打包压缩（最常用）
tar -zcvf pc.tar.gz /home/pig.txt /home/cat.txt     # 打包多个文件
tar -zcvf myhome.tar.gz /home/                       # 打包目录
tar -zxvf pc.tar.gz                                  # 解压到当前目录
tar -zxvf myhome.tar.gz -C /opt/tmp2                 # 解压到指定目录

# 记忆：z=gzip格式, c=创建, x=解压, v=显示详情, f=指定文件名, -C=目标目录
```

---

## 第10章 Linux 实操篇 — 组管理和权限管理

### 10.1 文件/目录权限三要素

```
-rwxrw-r--  1 root root 1213 Feb 2 09:39 abc

第0位：文件类型（-文件 d目录 l链接 c字符设备 b块设备）
第1-3位(rwx)：所有者权限（User）
第4-6位(rw-)：所在组权限（Group）
第7-9位(r--)：其他用户权限（Other）
```

### 10.2 rwx 权限详解

| 权限 | 作用于文件 | 作用于目录 |
|------|-----------|-----------|
| **r**(4) | 可读取查看 | 可 ls 列出内容 |
| **w**(2) | 可修改内容 | 可创建/删除/重命名目录内文件 |
| **x**(1) | 可执行 | 可 cd 进入该目录 |

> **关键点**：删除文件的前提是对文件所在**目录**有写权限，而不是对文件本身有写权限！

### 10.3 权限数字表示法

```
r = 4, w = 2, x = 1
rwx = 4+2+1 = 7
rw- = 4+2+0 = 6
r-x = 4+0+1 = 5
```

### 10.4 权限管理命令

```bash
# 方式一：+、-、= 变更
chmod u=rwx,g=rx,o=x 文件     # u所有者 g所在组 o其他人 a所有人
chmod o+w 文件                 # 给其他用户加写权限
chmod a-x 文件                 # 给所有人移除执行权限
chmod u-x,g+w 文件             # 组合操作

# 方式二：数字变更
chmod 755 文件                 # rwxr-xr-x
chmod 751 文件                 # rwxr-xr--x

# 修改文件所有者
chown 用户名 文件名
chown tom:police 文件名        # 同时改所有者和组
chown -R tom /home/test        # 递归修改目录下所有文件

# 修改文件所在组
chgrp 组名 文件名
chgrp -R shaolin /home/test    # 递归修改
```

---

## 第11章 Linux 实操篇 — 定时任务调度

### 11.1 crond 任务调度

```bash
crontab -e     # 编辑定时任务
crontab -l     # 列出当前任务
crontab -r     # 删除所有任务
service crond restart  # 重启任务调度
```

**cron 表达式（5个占位符）**：`分 时 日 月 星期`

| 表达式 | 说明 |
|--------|------|
| `*/1 * * * *` | 每隔1分钟 |
| `0 2 * * *` | 每天凌晨2:00 |
| `30 22 * * *` | 每天22:30 |
| `0 9 * * 1-5` | 工作日9:00 |

**特殊符号**：`*` 任意、`,` 多个值、`-` 范围、`/` 间隔频率

```bash
# 示例1：每分钟将日期追加到文件
*/1 * * * * date >> /tmp/mydate

# 示例2：每分钟执行脚本（需先给脚本执行权限 chmod u+x）
*/1 * * * * /home/my.sh

# 示例3：每天凌晨2点备份MySQL
0 2 * * * mysqldump -uroot -proot testdb > /home/db.bak
```

### 11.2 at 一次性定时任务

```bash
at 04:00                # 今天4点执行（若已过则明天）
at now + 5 minutes      # 5分钟后
at 04:00 2021-03-01     # 指定日期
atq                     # 查看未执行的任务
atrm 编号               # 删除指定任务
```

---

## 第12章 Linux 实操篇 — 磁盘分区、挂载

### 12.1 核心概念

- Linux 只有一个根目录，所有分区都**挂载**到某个目录下
- **挂载**：将分区与目录建立关联
- 硬盘标识：IDE 硬盘 `hdx~`，SCSI 硬盘 `sdx~`（主流）

### 12.2 增加硬盘完整步骤

```bash
# 1. 查看当前挂载情况
lsblk          # 或 lsblk -f

# 2. 分区
fdisk /dev/sdb
  # m=帮助 p=显示分区 n=新增分区 d=删除分区 w=保存退出

# 3. 格式化
mkfs -t ext4 /dev/sdb1

# 4. 临时挂载（重启失效）
mount /dev/sdb1 /newdisk
umount /dev/sdb1          # 或 umount /newdisk

# 5. 永久挂载 — 编辑 /etc/fstab
# 添加一行后执行 mount -a 生效
```

### 12.3 磁盘查询

```bash
df -h                              # 系统整体磁盘使用
du -h                              # 指定目录磁盘占用
du -h --max-depth=1 /opt           # 深度1
ls -l /opt | grep "^-" | wc -l     # 统计文件个数（不含子目录）
ls -lR /opt | grep "^-" | wc -l    # 统计文件个数（含子目录）
tree 目录                           # 树状显示目录结构
```

---

## 第13章 Linux 实操篇 — 网络配置

### 13.1 核心命令

```bash
ifconfig                           # 查看Linux网络配置
ping 目标主机/IP                     # 测试网络连通性
ipconfig                           # Windows 查看网络配置
```

### 13.2 静态 IP 配置

编辑 `/etc/sysconfig/network-scripts/ifcfg-ens33`：

```
BOOTPROTO=static          # 静态IP
IPADDR=192.168.200.130
GATEWAY=192.168.200.2
DNS1=192.168.200.2
ONBOOT=yes                # 开机生效
```

```bash
service network restart   # 重启网络服务使配置生效
```

### 13.3 主机名和 hosts 映射

```bash
hostname                         # 查看主机名
vim /etc/hostname                # 修改主机名（重启生效）
```

- **hosts 文件**：Linux `/etc/hosts`，Windows `C:\Windows\System32\drivers\etc\hosts`
- **DNS**：Domain Name System，域名和 IP 相互映射的分布式数据库

### 13.4 浏览器访问流程（DNS 解析顺序）

1. 浏览器缓存 → 2. 操作系统 DNS 缓存 → 3. hosts 文件 → 4. DNS 服务器

---

## 第14章 Linux 实操篇 — 进程管理（重点）

### 14.1 进程概念

- 每个执行的程序 = 一个进程，分配唯一 **PID**
- 两种方式：前台进程（屏幕上可见）、后台进程（后台运行）
- 系统服务通常以后台进程方式常驻

### 14.2 进程查看

```bash
# ps -aux 风格（System V）
ps -aux | grep sshd
# 输出列：USER PID %CPU %MEM VSZ RSS TTY STAT START TIME COMMAND
# STAT状态：S=睡眠 R=运行 D=短期等待 Z=僵死 T=被停止

# ps -ef 风格（BSD）
ps -ef | grep sshd
# 输出列：UID PID PPID C STIME TTY TIME CMD
# PPID=父进程ID
```

### 14.3 终止进程

```bash
kill 进程号                # 通过进程号终止
kill -9 进程号             # 强制立即终止
killall 进程名             # 通过进程名终止（支持通配符）
```

### 14.4 进程树与服务管理

```bash
pstree -p                  # 树状显示进程及PID
pstree -u                  # 树状显示进程及所属用户

# service 管理（CentOS6及之前）
service 服务名 start|stop|restart|status
# 管理的服务在 /etc/init.d

# systemctl 管理（CentOS7+）
systemctl start|stop|restart|status 服务名
systemctl list-unit-files            # 查看所有服务开机启动状态
systemctl enable 服务名              # 设置开机自启动
systemctl disable 服务名             # 关闭开机自启动
systemctl is-enabled 服务名          # 查询是否自启动

# chkconfig（兼容方式）
chkconfig --list
chkconfig --level 3 network on|off   # 设置特定级别自启动
```

### 14.5 防火墙与端口

```bash
# firewalld 管理
systemctl status firewalld
systemctl start|stop firewalld

# 端口操作
firewall-cmd --permanent --add-port=端口号/协议       # 开放端口
firewall-cmd --permanent --remove-port=端口号/协议    # 关闭端口
firewall-cmd --reload                                 # 重新载入生效
firewall-cmd --query-port=端口/协议                   # 查询端口是否开放
```

### 14.6 动态监控进程

```bash
top                    # 动态显示进程，默认3秒刷新
top -d 10              # 每10秒刷新
# 交互：u=按用户过滤, k=输入PID终止进程, q=退出
```

### 14.7 网络状态监控

```bash
netstat -anp                      # 查看所有网络连接
netstat -anp | grep sshd          # 查看指定服务网络连接
ping 对方IP                        # 检测主机连通性
```

---

## 第15章 Linux 实操篇 — RPM 与 YUM

### 15.1 RPM 包管理

```bash
rpm -qa | grep firefox              # 查询已安装的rpm包
rpm -qi firefox                     # 查询软件包信息
rpm -ql firefox                     # 查询包中安装了哪些文件
rpm -qf /etc/passwd                 # 查询文件属于哪个软件包
rpm -e firefox                      # 卸载（-e = erase）
rpm -e --nodeps firefox             # 强制卸载（忽略依赖，不推荐）
rpm -ivh 包名.rpm                   # 安装（i=install v=verbose h=hash进度条）
```

**RPM 包名格式**：`firefox-60.2.2-1.el7.centos.x86_64`（名称-版本号-适用系统-架构）

### 15.2 YUM 包管理器

YUM = RPM 前端，**自动处理依赖关系**，从服务器自动下载并安装。

```bash
yum list | grep firefox             # 搜索可用包
yum install firefox                 # 安装
yum -y install dump                 # 自动确认安装
```

---

## 第16章 JavaEE 环境搭建

### 16.1 JDK 安装

```bash
mkdir /opt/jdk
tar -zxvf jdk-8u261-linux-x64.tar.gz
mkdir /usr/local/java
mv /opt/jdk/jdk1.8.0_261 /usr/local/java

# 编辑 /etc/profile 添加：
export JAVA_HOME=/usr/local/java/jdk1.8.0_261
export PATH=$JAVA_HOME/bin:$PATH

source /etc/profile   # 使配置立即生效
```

### 16.2 Tomcat 安装

```bash
tar -zxvf apache-tomcat-xxx.tar.gz -C /opt/tomcat
cd /opt/tomcat/bin
./startup.sh            # 启动
# 访问 http://ip:8080
# 需开放8080端口：firewall-cmd --permanent --add-port=8080/tcp
```

### 16.3 MySQL 5.7 安装

> 需按配套文档和安装包进行操作（课程提供具体步骤演示）

---

## 第17章 Shell 编程（大数据定制篇）

### 17.1 Shell 基础

- **Shell** = 命令行解释器，连接用户与 Linux 内核
- 广泛应用于：运维管理、JavaEE/Python 脚本、大数据集群管理

```bash
# 第一个Shell脚本 hello.sh
#!/bin/bash
echo "hello,world~"

# 执行方式1（需+x权限）
chmod u+x hello.sh
./hello.sh

# 执行方式2（无需权限，直接执行）
sh hello.sh
```

### 17.2 Shell 变量

```bash
# 系统变量
echo $HOME $PWD $SHELL $USER
set          # 显示所有变量

# 定义变量（=号两侧不能有空格）
A=100
echo "A=$A"
unset A      # 撤销变量

# 静态变量（不能unset）
readonly B=2

# 将命令结果赋给变量
C=`date`
D=$(date)    # 等价于反引号

# 定义规则
# 1. 字母/数字/下划线，不能数字开头
# 2. 等号两侧不能有空格
# 3. 变量名习惯大写

# 多行注释
:<<!
注释内容
!
```

### 17.3 环境变量

```bash
export 变量名=变量值          # 设为全局环境变量
source /etc/profile           # 使配置文件立即生效
echo $TOMCAT_HOME             # 查看环境变量
```

### 17.4 位置参数变量

```bash
$0    # 命令本身
$1-$9 # 第1到第9个参数（10以上用${10}）
$*    # 所有参数（看成整体）
$@    # 所有参数（区分对待）
$#    # 参数个数
```

### 17.5 预定义变量

```bash
$$    # 当前进程的PID
$!    # 后台运行的最后一个进程的PID
$?    # 上一个命令的返回状态（0=成功，非0=失败）
```

### 17.6 运算符

```bash
# 三种方式
$((2+3)*4)           # 方式1
$[(2+3)*4]           # 方式2（推荐）
`expr 2 + 3`         # 方式3（注意空格，*需转义\*）

SUM=$[$1+$2]         # 两数相加
```

### 17.7 条件判断

```bash
# 基本语法（condition前后必须空格）
[ condition ] && echo OK || echo notok

# 字符串比较
=                     # 等于

# 整数比较
-lt  # 小于 (less than)
-le  # 小于等于
-eq  # 等于
-gt  # 大于
-ge  # 大于等于
-ne  # 不等于

# 文件权限判断
-r  # 可读
-w  # 可写
-x  # 可执行

# 文件类型判断
-f  # 存在且是常规文件
-e  # 存在
-d  # 存在且是目录
```

### 17.8 流程控制

```bash
# if 判断
if [ 条件 ]
then
  代码
elif [ 条件 ]
then
  代码
fi

# case 语句
case $变量 in
"值1")
  代码 ;;
*)
  代码 ;;
esac

# for 循环（方式1）
for 变量 in 值1 值2 值3...
do
  代码
done

# for 循环（方式2）
for ((i=1; i<=100; i++))
do
  代码
done

# while 循环
while [ 条件 ]
do
  代码
done
```

### 17.9 read 读取控制台输入

```bash
read -p "请输入NUM1=" NUM1         # 带提示的读取
read -t 10 -p "10秒内输入=" NUM2   # 限时读取（-t秒数）
```

### 17.10 函数

```bash
# 系统函数
basename /home/aaa/test.txt       # 返回文件名部分 → test.txt
basename /home/aaa/test.txt .txt  # 去掉后缀 → test
dirname /home/aaa/test.txt        # 返回路径部分 → /home/aaa

# 自定义函数
function getSum(){
  SUM=$[$n1+$n2]
  echo "和是=$SUM"
}
getSum $n1 $n2   # 调用
```

### 17.11 Shell 综合案例 — MySQL 定时备份

```bash
#!/bin/bash
BACKUP=/data/backup/db
DATETIME=$(date +%Y-%m-%d_%H%M%S)
HOST=localhost
DB_USER=root
DB_PW=hspedu100
DATABASE=hspedu

# 创建备份目录
[ ! -d "${BACKUP}/${DATETIME}" ] && mkdir -p "${BACKUP}/${DATETIME}"

# 备份数据库
mysqldump -u${DB_USER} -p${DB_PW} --host=${HOST} -q -R --databases ${DATABASE} | gzip > ${BACKUP}/${DATETIME}/$DATETIME.sql.gz

# 打包
cd ${BACKUP}
tar -zcvf $DATETIME.tar.gz ${DATETIME}
rm -rf ${BACKUP}/${DATETIME}

# 删除10天前的备份
find ${BACKUP} -atime +10 -name "*.tar.gz" -exec rm -rf {} \;
echo "备份数据库${DATABASE} 成功~"
```

---

## 第18章 Python 开发平台 — Ubuntu

### 18.1 Ubuntu 特点

- 以桌面应用为主的 GNU/Linux 操作系统
- Python 开发者**首选**生产平台
- 与 CentOS 基于相同内核，指令基本通用

### 18.2 Ubuntu root 用户

```bash
sudo passwd       # 给root设置初始密码
su                # 切换到root（$=普通用户 #=root用户）
exit              # 退出root
```

### 18.3 Python 开发

Ubuntu 默认已安装 Python 开发环境：
```bash
vi hello.py
python3 hello.py
```

---

## 第19章 APT 软件管理和远程登录

### 19.1 APT 包管理（Ubuntu 专用）

```bash
sudo apt-cache search package                        # 搜索软件
sudo apt-get install package                         # 安装
sudo apt-get install package --reinstall             # 重新安装
sudo apt-get remove package --purge                  # 完全删除（含配置）
sudo apt-get upgrade                                 # 更新已安装的包
sudo apt-get dist-upgrade                            # 升级系统
sudo apt-cache depends package                       # 查看依赖关系
sudo apt-get -f install                              # 修复依赖安装
```

### 19.2 更换国内镜像源

```bash
# 1. 备份原源
sudo cp /etc/apt/sources.list /etc/apt/sources.list.backup

# 2. 替换为国内源（如清华 https://mirrors.tuna.tsinghua.edu.cn/）
sudo vim /etc/apt/sources.list

# 3. 更新源
sudo apt-get update
```

### 19.3 SSH 远程登录

Ubuntu 默认未安装 SSHD 服务，需手动安装：

```bash
sudo apt-get install openssh-server     # 安装SSH服务端
service sshd restart                     # 启动SSHD（监听22端口）

# 从一台Linux远程登录另一台Linux
ssh 用户名@IP
exit                                     # 登出
```

---

## 第20章 CentOS 8.1 的使用

- CentOS 8.1/8.2 是未来主流，DVD 版约 8GB
- 安装过程与 CentOS 7 类似
- 与 CentOS 7 命令基本兼容，主要差异在于默认软件版本和管理工具

---

## 第21章 Linux 高级篇 — 日志管理

### 21.1 日志概述

- 日志文件位置：`/var/log/`
- 记录：用户登录信息、系统启动、安全事件、服务信息等
- **用途**：检查错误原因、追踪攻击痕迹

### 21.2 日志管理服务 rsyslogd

```bash
ps aux | grep "rsyslog" | grep -v "grep"         # 检查服务是否启动
systemctl list-unit-files | grep rsyslog          # 查看自启动状态
```

配置文件 `/etc/rsyslog.conf` 格式：`日志类型.日志级别 存放路径`

| 日志类型 | 说明 | 日志级别（从低到高） | 说明 |
|---------|------|---------------------|------|
| auth | PAM 产生 | debug | 调试信息（最多） |
| authpriv | SSH/FTP 验证 | **info** | 一般信息（最常用） |
| cron | 定时任务 | notice | 重要普通条件 |
| kern | 内核 | warning | 警告 |
| mail | 邮件 | err | 错误 |
| user | 用户程序 | crit | 严重错误 |
| local0-7 | 自定义设备 | alert | 需立即修改 |
| | | emerg | 内核崩溃 |

日志文件格式：`时间 主机名 服务名/程序名 事件具体信息`

### 21.3 日志轮替 logrotate

- **作用**：定期将旧日志改名/压缩，新建空日志，防止日志无限增长
- 配置文件：`/etc/logrotate.conf`（全局），`/etc/logrotate.d/`（子配置）
- 依赖**定时任务** `/etc/cron.daily/logrotate` 自动执行

```bash
# logrotate.conf 常用参数
weekly         # 每周轮替
rotate 4       # 保留4个备份
create         # 轮替后创建新日志
dateext        # 用日期作为后缀
compress       # 压缩旧日志
notifempty     # 空日志不轮替
minsize 1M     # 最小1M才轮替
```

### 21.4 内存日志

```bash
journalctl                       # 查看全部内存日志（重启清空）
journalctl -n 3                  # 查看最新3条
journalctl --since "19:00" --until "19:10:10"   # 时间段日志
journalctl -p err                # 错误级别日志
journalctl _PID=1245             # 按进程ID查看
journalctl | grep sshd           # 过滤查看
```

---

## 第22章 Linux 高级篇 — 定制自己的 Linux 系统

### 22.1 制作 MinLinux 思路

1. 在现有系统上加一块新硬盘，分两个区（`/boot`、`/`），格式化
2. 拷贝必要的文件到新硬盘
3. 拷贝内核文件（`vmlinuz-*`）和 initrd 文件（`initramfs-*`）
4. 将硬盘装到新虚拟机，作为启动盘

### 22.2 Linux 启动流程

```
硬件自检 → BIOS选择启动盘 → 加载MBR中的bootloader → 加载内核文件 → 执行systemd(所有进程的父进程) → 欢迎界面
```

---

## 第23章 Linux 内核源码 & 内核升级

### 23.1 为什么要阅读内核源码

- 深入理解 Linux 底层运行机制
- 深刻认识计算机体系结构
- 写出更优质的代码（理解进程调度、内存管理等）
- 提升高并发/架构/优化能力

### 23.2 阅读建议

- 从 **Linux 0.01** 入手（约1万行代码）
- 需懂 C 语言
- 阅读方法：纵向（按启动顺序）+ 横向（按模块，如进程管理、内存管理、文件系统）

### 23.3 内核升级

```bash
uname -a                        # 查看当前内核版本
yum info kernel -q              # 检测可升级版本
yum update kernel               # 升级内核
yum list kernel -q              # 查看已安装内核
```

---

## 第24章 Linux 备份与恢复

### 24.1 两种备份方式

1. **TAR 打包**：简单直接，打包后解压覆盖即可
2. **dump/restore**：支持增量备份

### 24.2 dump — 备份

```bash
yum -y install dump

# 完整备份（0级）
dump -0uj -f /opt/boot.bak0.bz2 /boot

# 增量备份（1级=上次0级后变化的文件）
dump -1uj -f /opt/boot.bak1.bz2 /boot

# 备份目录（仅支持0级）
dump -0j -f /opt/etc.bak.bz2 /etc/

dump -W                          # 查看需要备份的文件及最后备份层级
cat /etc/dumpdates               # 查看备份历史
```

### 24.3 restore — 恢复

```bash
yum -y install restore

restore -C -f boot.bak1.bz2             # 比较模式：对比备份与现有文件差异
restore -t -f boot.bak0.bz2             # 查看模式：列出备份文件内容
restore -r -f /opt/boot.bak0.bz2        # 恢复完全备份
restore -r -f /opt/boot.bak1.bz2        # 恢复增量备份（按顺序依次恢复）
```

---

## 第25章 Linux 可视化管理

### 25.1 Webmin

基于 Web 的系统管理工具，通过浏览器管理 Linux。

```bash
# 安装
rpm -ivh webmin-1.700-1.noarch.rpm

# 重置密码
/usr/libexec/webmin/changepass.pl /etc/webmin root 新密码

# 修改端口（默认10000）
vim /etc/webmin/miniserv.conf    # 修改 port=6666

# 启动/停止/重启
/etc/webmin/start
/etc/webmin/stop
/etc/webmin/restart

# 访问 http://ip:6666
```

### 25.2 BT（宝塔面板）

国内流行的服务器运维面板，支持一键 LAMP/LNMP 部署。

```bash
yum install -y wget && wget -O install.sh http://download.bt.cn/install/install_6.0.sh && sh install.sh
# 安装后控制台显示登录地址和账号密码
# 忘记密码：bt default
```

---

## 第26章 Linux 面试题（腾讯、百度、美团、滴滴）

### 26.1 日志分析 — IP 统计排序

```bash
# 从日志中截取IP，统计出现次数，从大到小排序
cat t.log | cut -d '/' -f 3 | sort | uniq -c | sort -nr

# 统计连接服务器的IP情况
netstat -an | grep ESTABLISHED | awk -F " " '{print $5}' | cut -d ":" -f 1 | sort | uniq -c | sort -nr

# Nginx访问日志 — 访问量前2的IP
cat access.log | awk -F " " '{print $1}' | sort | uniq -c | sort -nr | head -2
```

### 26.2 tcpdump 抓包

```bash
tcpdump -i ens33 host 192.168.200.1 and port 22 >> /home/tcpdump.log
```

### 26.3 Nginx 常用模块

| 模块 | 功能 |
|------|------|
| rewrite | URL 重写 |
| access | 访问控制 |
| ssl | 安全加密 |
| ngx_http_gzip_module | 网络传输压缩 |
| ngx_http_proxy_module | 反向代理 |
| ngx_http_upstream_module | 后端服务器列表 |
| ngx_cache_purge | 缓存清除 |

### 26.4 系统权限划分原则

1. **权限分离**：系统权限和数据库权限不在同一部门
2. **最小权限原则**：满足使用的情况下最小化授权
3. **减少 root 使用**：用普通用户 + sudo 提权
4. **锁定重要文件**：chattr 锁定 `/etc/passwd`、`/etc/shadow`、`/etc/fstab`、`/etc/sudoers` 等
5. **使用 SUID、SGID、Sticky** 设置特殊权限
6. **使用 chkrootkit 检测 rootkit**，**Tripwire 检测文件完整性**

### 26.5 权限思考题

| 对目录的权限 | 对只读文件的操作 |
|-------------|-----------------|
| rwx | 能读✅ 能改❌ **能删✅** |
| rw- | 能读❌ 能改❌ 能删❌ |
| --x | **能读✅** 能改❌ 能删❌ |
| -wx | 能读✅ 能改❌ **能删✅** |

> **核心**：能否删除文件取决于对**目录**的写权限；能否读取文件内容取决于对**目录**的执行权限 + 对**文件**的读权限。

### 26.6 Linux 高级命令速记

```bash
netstat                 # 网络状态监控
top                     # 系统运行状态
lsblk                   # 查看硬盘分区
find                    # 文件查找
ps -aux                 # 进程查看
chkconfig               # 服务启动状态
systemctl               # 系统服务管理
iotop                   # IO读写监控
df -lh                  # 磁盘存储
netstat -tunlp          # 端口占用
```

### 26.7 Shell 常用面试题

```bash
# 计算文件第二列的和
cat t2.txt | awk -F " " '{sum+=$2} END {print sum}'

# 检查文件是否存在
if [ -f 文件名 ]; then echo "存在"; else echo "不存在"; fi

# 排序并求和
sort -nr t3.txt | awk '{sum+=$0; print $0} END {print "和="sum}'

# 查找包含"cat"的文本文件
grep -r "cat" /home | cut -d ":" -f 1

# 统计文件个数和总行数
find /home/test -name "*.*" | wc -l
find /home/test -name "*.*" | xargs wc -l
```

### 26.8 Web 服务器负载架构

**LVS** → **HAProxy** → **Nginx** → **Keepalived**（高可用）

### 26.9 Linux 系统优化建议

1. 不用 root，使用 sudo 提权
2. 定时同步时间：`nptdate npt1.aliyun.com` + crond
3. 配置 yum 源指向国内镜像
4. 配置合理的防火墙策略
5. 调整最大打开文件数：`ulimit -SHn 65535`
6. 配置监控策略和备份策略
7. 优化安装的软件（Nginx、Apache）
8. 优化内核参数 `/etc/sysctl.conf`
9. 锁定重要系统文件（chattr）
10. 禁用不必要的服务（setup/ntsysv）

---

> **全书总结**：本教程从 Linux 基础入门，涵盖用户管理、文件权限、Shell编程、进程管理、网络配置、磁盘管理、日志管理、备份恢复到内核源码解读，适合 JavaEE/Python/大数据开发者和运维工程师系统学习 Linux。
