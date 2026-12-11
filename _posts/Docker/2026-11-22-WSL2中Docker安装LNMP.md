---
layout: post
categories: Docker
title: WSL2中Docker安装LNMP
meta: WSL2中Docker安装LNMP
---
* content
{:toc}

## 引言

WSL2的安装可以看一下 <https://ibaiyang.github.io/blog/linux/2021/08/28/Win10家庭版WSL2安装Centos7.8.html>。
作为对照，可以看一下 <https://ibaiyang.github.io/blog/docker/2026/06/20/Docker桌面版安装LNMP.html> 、 <https://ibaiyang.github.io/blog/docker/2026/08/10/Docker桌面版Compose安装LNMP.html> 和 <https://ibaiyang.github.io/blog/docker/2020/05/30/LNMP-阿里云ECS之Docker使用.html>。

**整体方案总览：**

* 环境：Win10 + WSL2 Ubuntu，全部手动 docker 命令 + 独立 Dockerfile
* 网桥名称：`www-net`
* 项目目录：`/var/www`（Windows 访问路径：`\\wsl.localhost\Ubuntu\var\www`）
* 容器清单：
* 1. php85 容器（内置 git、composer、nodejs/npm/yarn、php 扩展：opcache、bcmath、gd、intl、mysqli、pdo_mysql、zip、redis、swoole）
* 2. nginx 容器（独立 Dockerfile）
* 3. mysql8.0 容器（独立 Dockerfile）
* 4. redis 容器（独立 Dockerfile）
* 镜像加速源：`https://docker.mirrors.ustc.edu.cn,https://docker.xuanyuan.me,https://docker.1ms.run,https://docker.m.daocloud.io`
* 目标：Win10 浏览器访问项目、Win10 客户端（Navicat/DBeaver、Redis Desktop Manager）直连 mysql、redis
* 前置重点：WSL2 的网络是 NAT 模式，Win10 访问容器：**容器端口映射到 WSL2 的端口，Win10 访问 WSL2 的 IP + 端口**；容器之间靠网桥 `www-net` 用容器名互相通信。

## 正文

### 安装 Ubuntu

可以在 微软商店中搜索 Ubuntu 进行安装。安装后系统的根目录在 `\\wsl.localhost\Ubuntu` 下，可以在 `\\wsl$` 下看到入口。

`wsl -d Ubuntu` 进入 Ubuntu 环境，初始需要设置用户名和密码，密码可以简单一些，比如 administrator 和 123456。

`hostnamectl` 查看版本。

另外可创建项目如 catchadmin 的文件目录 `/var/www/catchadmin`，修改权限为 `777`。

过程记录：
```
C:\Users\Administrator>wsl --status
默认分发: docker-desktop
默认版本: 2

C:\Users\Administrator>
C:\Users\Administrator>wsl -l -v
  NAME              STATE           VERSION
* docker-desktop    Running         2
  Ubuntu            Stopped         2

C:\Users\Administrator>wsl -d Ubuntu
Provisioning the new WSL instance Ubuntu
This might take a while...
Create a default Unix user account: admin
fatal: The group `admin' already exists.
Failed to create user 'admin'. Please choose a different name.
Create a default Unix user account: administrator
New password:
Retype new password:
passwd: password updated successfully
usermod: no changes
Help improve Ubuntu!

Help us improve Ubuntu features and compatibility by sharing system reports with Canonical.
Reports are sent anonymously and do not contain any personal data.
For legal details, please visit: https://ubuntu.com/legal/systems-information-notice

We will save your answer to Windows and will only ask you once.

Would you like to opt-in to platform metrics collection (Y/n)? To see an example of the data collected, enter 'e'.
[Y/n/e]: n
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 6.18.33.2-microsoft-standard-WSL2 x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Wed Nov 25 13:48:25 CST 2026

  System load:  0.05                Processes:             40
  Usage of /:   0.1% of 1006.85GB   Users logged in:       0
  Memory usage: 6%                  IPv4 address for eth0: 172.21.61.8
  Swap usage:   0%


This message is shown once a day. To disable it please create the
/home/administrator/.hushlogin file.
administrator@PC-20260803TFLF:/mnt/c/Users/Administrator$
administrator@PC-20260803TFLF:/mnt/c/Users/Administrator$ hostnamectl
 Static hostname: PC-20260803TFLF
       Icon name: computer-container
         Chassis: container ☐
      Machine ID: a283140410e4402687e3f7c7bf74cc00
         Boot ID: 71024d0d89fc4543a7fc51aae47ea502
  Virtualization: wsl
Operating System: Ubuntu 26.04.1 LTS
          Kernel: Linux 6.18.33.2-microsoft-standard-WSL2
    Architecture: x86-64
administrator@PC-20260803TFLF:/mnt/c/Users/Administrator$
administrator@PC-20260803TFLF:/mnt/c/Users/Administrator$ cd ~
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ pwd
/home/administrator
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 26.04.1 LTS
Release:        26.04
Codename:       resolute
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
games:x:5:60:games:/usr/games:/usr/sbin/nologin
man:x:6:12:man:/var/cache/man:/usr/sbin/nologin
lp:x:7:7:lp:/var/spool/lpd:/usr/sbin/nologin
mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
news:x:9:9:news:/var/spool/news:/usr/sbin/nologin
uucp:x:10:10:uucp:/var/spool/uucp:/usr/sbin/nologin
proxy:x:13:13:proxy:/bin:/usr/sbin/nologin
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
backup:x:34:34:backup:/var/backups:/usr/sbin/nologin
list:x:38:38:Mailing List Manager:/var/list:/usr/sbin/nologin
irc:x:39:39:ircd:/run/ircd:/usr/sbin/nologin
_apt:x:42:65534::/nonexistent:/usr/sbin/nologin
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
systemd-network:x:998:998:systemd Network Management:/:/usr/sbin/nologin
dhcpcd:x:996:996:DHCP Client Daemon:/usr/lib/dhcpcd:/bin/false
messagebus:x:995:995:System Message Bus:/nonexistent:/usr/sbin/nologin
syslog:x:100:101::/nonexistent:/usr/sbin/nologin
systemd-resolve:x:989:989:systemd Resolver:/:/usr/sbin/nologin
_chrony:x:988:988:Chrony Daemon:/var/lib/chrony:/usr/sbin/nologin
landscape:x:101:103::/var/lib/landscape:/usr/sbin/nologin
polkitd:x:987:987:User for polkitd:/:/usr/sbin/nologin
administrator:x:1000:1000::/home/administrator:/bin/bash
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ ping www.baidu.com
PING www.a.shifen.com (36.152.44.132) 56(84) bytes of data.
64 bytes from 36.152.44.132: icmp_seq=1 ttl=50 time=11.5 ms
64 bytes from 36.152.44.132: icmp_seq=2 ttl=50 time=13.4 ms
64 bytes from 36.152.44.132: icmp_seq=3 ttl=50 time=11.3 ms
64 bytes from 36.152.44.132: icmp_seq=4 ttl=50 time=10.3 ms
64 bytes from 36.152.44.132: icmp_seq=5 ttl=50 time=11.2 ms
^C
--- www.a.shifen.com ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4044ms
rtt min/avg/max/mdev = 10.349/11.546/13.416/1.012 ms
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo mkdir -p /var/www/catchadmin
[sudo: authenticate] Password:
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo chmod 777 /var/www -R
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ apt -h
apt 3.2.1 (amd64)
Usage: apt [options] command

apt is a commandline package manager and provides commands for
searching and managing as well as querying information about packages.
It provides the same functionality as the specialized APT tools,
like apt-get and apt-cache, but enables options more suitable for
interactive use by default.

Most used commands:
  list - list packages based on package names
  search - search in package descriptions
  show - show package details
  install - install packages
  reinstall - reinstall packages
  remove - remove packages
  autoremove - automatically remove all unused packages
  update - update list of available packages
  upgrade - upgrade the system by installing/upgrading packages
  full-upgrade - upgrade the system by removing/installing/upgrading packages
  history-list - show list of history
  history-info - show info on specific transactions
  history-redo - redo transactions
  history-undo - undo transactions
  history-rollback - rollback transactions
  edit-sources - edit the source information file
  modernize-sources - modernize .list files to .sources files
  satisfy - satisfy dependency strings
  why - produce a reason trace for the current state of the package
  why-not - produce a reason trace for the current state of the package

See apt(8) for more information about the available commands.
Configuration options and syntax is detailed in apt.conf(5).
Information about how to configure sources can be found in sources.list(5).
Package and version choices can be expressed via apt_preferences(5).
Security details are available in apt-secure(8).
                                        This APT has Super Cow Powers.
administrator@PC-20260803TFLF:~$
```

### 更换各软件源

**先把 Ubuntu 的 apt 换成清华源**

Ubuntu22.04 和 Ubuntu24.04 版本的命令不一样，需要根据版本选择。查看版本命令：
> lsb_release -cs

- 输出 `jammy` → Ubuntu22.04
- 输出 `noble` → Ubuntu24.04

WSL 最常用 jammy。

先备份原有源：
> sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak

编辑：
> sudo nano /etc/apt/sources.list

全部替换下面内容（带 `# deb-src` 的是源码包，我们不需要编译源码，注释掉，减少更新耗时）：
```
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-updates main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-updates main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-backports main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-backports main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-security main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-security main restricted universe multiverse
```

`Ctrl+X`退出保存，然后更新缓存：
> sudo apt update

补充：中科大版本备选
```
deb https://mirrors.ustc.edu.cn/ubuntu/ jammy main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ jammy-updates main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ jammy-backports main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ jammy-security main restricted universe multiverse
```

**添加国内 docker-ce 仓库**

docker-ce 软件源，专门用来下载 `docker-ce、docker-cli` 这几个 docker 安装包（国内慢的根源就是这个，默认是 [download.docker.com](https://download.docker.com) 在国外）

```
# 安装依赖
sudo apt install ca-certificates curl gnupg lsb-release -y

# 创建密钥目录
sudo install -m 0755 -d /etc/apt/keyrings

# 导入docker密钥（密钥文件还是官方的，信任用）
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 写入docker-ce国内源（清华）
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

如果想用中科大，把地址替换成：`https://mirrors.ustc.edu.cn/docker-ce/linux/ubuntu` 

**安装 git（Ubuntu 系统层面 git）**

> sudo apt install git -y

执行过程：
```
administrator@PC-20260803TFLF:~$ ll /etc/apt/
total 36
drwxr-xr-x  8 root root 4096 Aug 27 22:13 ./
drwxr-xr-x 89 root root 4096 Dec  3 06:16 ../
drwxr-xr-x  2 root root 4096 Nov 26 06:02 apt.conf.d/
drwxr-xr-x  2 root root 4096 Apr  7  2026 auth.conf.d/
drwxr-xr-x  2 root root 4096 Apr  7  2026 keyrings/
drwxr-xr-x  2 root root 4096 Aug 27 22:13 preferences.d/
-rw-r--r--  1 root root  270 Aug 27 22:13 sources.list
drwxr-xr-x  2 root root 4096 Aug 27 22:13 sources.list.d/
drwxr-xr-x  2 root root 4096 Aug 27 22:11 trusted.gpg.d/
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo nano /etc/apt/sources.list
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo apt update
Get:1 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy InRelease [270 kB]
Hit:2 http://archive.ubuntu.com/ubuntu resolute InRelease
Get:3 http://security.ubuntu.com/ubuntu resolute-security InRelease [137 kB]
Get:4 http://archive.ubuntu.com/ubuntu resolute-updates InRelease [137 kB]
Get:5 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates InRelease [128 kB]
Get:6 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-backports InRelease [127 kB]
Get:7 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security InRelease [129 kB]
Get:8 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/main amd64 Packages [1395 kB]
Get:9 http://security.ubuntu.com/ubuntu resolute-security/main amd64 Packages [771 kB]
Hit:10 http://archive.ubuntu.com/ubuntu resolute-backports InRelease
Get:11 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/main Translation-en [510 kB]
Get:12 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/main amd64 Components [423 kB]
Get:13 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/main amd64 c-n-f Metadata [30.3 kB]
Get:14 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/restricted amd64 Packages [129 kB]
Get:15 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/restricted Translation-en [18.6 kB]
Get:16 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/restricted amd64 c-n-f Metadata [488 B]
Get:17 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/universe amd64 Packages [14.1 MB]
Get:18 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 Packages [935 kB]
Get:19 http://archive.ubuntu.com/ubuntu resolute-updates/universe amd64 Packages [433 kB]
Get:20 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/universe Translation-en [5652 kB]
Get:21 http://security.ubuntu.com/ubuntu resolute-security/universe amd64 Packages [247 kB]
Get:22 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/universe amd64 Components [3559 kB]
Get:23 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/universe amd64 c-n-f Metadata [286 kB]
Get:24 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/multiverse amd64 Packages [217 kB]
Get:25 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/multiverse Translation-en [112 kB]
Get:26 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/multiverse amd64 Components [42.1 kB]
Get:27 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy/multiverse amd64 c-n-f Metadata [8372 B]
Get:28 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/main amd64 Packages [4043 kB]
Get:29 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/main Translation-en [592 kB]
Get:30 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/main amd64 Components [117 kB]
Get:31 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/main amd64 c-n-f Metadata [20.1 kB]
Get:32 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/restricted amd64 Packages [6974 kB]
Get:33 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/restricted Translation-en [1334 kB]
Get:34 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/restricted amd64 Components [212 B]
Get:35 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/restricted amd64 c-n-f Metadata [584 B]
Get:36 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/universe amd64 Packages [1305 kB]
Get:37 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/universe Translation-en [328 kB]
Get:38 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/universe amd64 Components [360 kB]
Get:39 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/universe amd64 c-n-f Metadata [30.8 kB]
Get:40 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/multiverse amd64 Packages [95.0 kB]
Get:41 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/multiverse Translation-en [16.8 kB]
Get:42 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/multiverse amd64 Components [940 B]
Get:43 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates/multiverse amd64 c-n-f Metadata [756 B]
Get:44 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-backports/main amd64 Packages [70.2 kB]
Get:45 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-backports/main Translation-en [11.4 kB]
Get:46 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-backports/main amd64 Components [5760 B]
Get:47 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-backports/main amd64 c-n-f Metadata [412 B]
Get:48 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-backports/restricted amd64 Components [212 B]
Get:49 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-backports/restricted amd64 c-n-f Metadata [116 B]
Get:50 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-backports/universe amd64 Packages [30.8 kB]
Get:51 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-backports/universe Translation-en [16.9 kB]
Get:52 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-backports/universe amd64 Components [12.4 kB]
Get:53 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-backports/universe amd64 c-n-f Metadata [676 B]
Get:54 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-backports/multiverse amd64 Components [212 B]
Get:55 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-backports/multiverse amd64 c-n-f Metadata [116 B]
Get:56 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/main amd64 Packages [3774 kB]
Get:57 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/main Translation-en [524 kB]
Get:58 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/main amd64 Components [74.4 kB]
Get:59 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/main amd64 c-n-f Metadata [14.7 kB]
Get:60 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/restricted amd64 Packages [6696 kB]
Get:61 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/restricted Translation-en [1283 kB]
Get:62 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/restricted amd64 Components [208 B]
Get:63 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/restricted amd64 c-n-f Metadata [600 B]
Get:64 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/universe amd64 Packages [1073 kB]
Get:65 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/universe Translation-en [241 kB]
Get:66 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/universe amd64 Components [127 kB]
Get:67 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/universe amd64 c-n-f Metadata [23.2 kB]
Get:68 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/multiverse amd64 Packages [79.6 kB]
Get:69 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/multiverse Translation-en [13.6 kB]
Get:70 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/multiverse amd64 Components [208 B]
Get:71 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security/multiverse amd64 c-n-f Metadata [544 B]
Fetched 59.1 MB in 10s (5924 kB/s)
70 packages can be upgraded. Run 'apt list --upgradable' to see them.
Notice: Some sources can be modernized. Run 'apt modernize-sources' to do so.
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo apt install ca-certificates curl gnupg lsb-release -y
ca-certificates is already the newest version (20261130ubuntu0.26.04.1).
ca-certificates set to manually installed.
curl is already the newest version (8.18.0-1ubuntu2.8).
curl set to manually installed.
gnupg is already the newest version (2.4.8-4ubuntu3.1).
gnupg set to manually installed.
lsb-release is already the newest version (12.1-2build1).
lsb-release set to manually installed.
Summary:
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 70
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo install -m 0755 -d /etc/apt/keyrings
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo chmod a+r /etc/apt/keyrings/docker.gpg
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo apt update
Hit:1 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy InRelease
Hit:2 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-updates InRelease
Hit:3 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-backports InRelease
Hit:4 https://mirrors.tuna.tsinghua.edu.cn/ubuntu jammy-security InRelease
Hit:5 http://security.ubuntu.com/ubuntu resolute-security InRelease
Hit:6 http://archive.ubuntu.com/ubuntu resolute InRelease
Get:7 https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu resolute InRelease [32.5 kB]
Get:8 https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu resolute/stable amd64 Packages [35.9 kB]
Hit:9 http://archive.ubuntu.com/ubuntu resolute-updates InRelease
Hit:10 http://archive.ubuntu.com/ubuntu resolute-backports InRelease
Fetched 68.3 kB in 1s (45.6 kB/s)
70 packages can be upgraded. Run 'apt list --upgradable' to see them.
Notice: Some sources can be modernized. Run 'apt modernize-sources' to do so.
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo apt install git -y
git is already the newest version (1:2.53.0-1ubuntu1.2).
git set to manually installed.
Summary:
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 70
administrator@PC-20260803TFLF:~$
```

### 安装 Docker

卸载旧 docker：
> sudo apt remove -y docker docker-engine docker.io containerd runc

安装docker：
> sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin

继续配置 docker 镜像加速器：
```
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": [
    "https://hub.rat.dev",
    "https://docker.chenby.cn"
  ]
}
EOF
```

备用的地址有，可能不一定有用：
- https://docker.mirrors.ustc.edu.c
- https://registry.docker-cn.com
- https://docker.xuanyuan.me
- https://docker.1ms.run
- https://docker.m.daocloud.io

补充区分一句话：
- apt 源：Ubuntu 系统软件包（git、gcc、lib 库）
- docker-ce 源：**docker 本身的安装包**（docker-ce，国内下载慢的就是它）
- daemon.json registry-mirrors：`docker pull` 拉镜像加速（php、nginx、mysql 这些镜像）

上面配置的 docker-ce 源 的国内镜像加速器，地址总是会各种失效，可以选择直接使用官网源：
```
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": []
}
EOF
```

或者直接使用docker拉取一个Linux镜像，构建容器后在这个容器内搭建PHP环境，然后再把这个容器打包成镜像保存起来供下次使用。

重启 docker：
> sudo systemctl daemon-reload
> sudo systemctl restart docker

校验命令：
```
# 看docker源是否生效
cat /etc/apt/sources.list.d/docker.list
# 看加速器
cat /etc/docker/daemon.json
# 测试
sudo docker info
sudo docker version
```

WSL2 的 systemctl 默认支持（新版 Ubuntu），如果重启 docker 提示失败，用：
> sudo service docker restart

可选：可以把当前用户加入docker组，免sudo权限，`sudo usermod -aG docker $USER`，加完用户组，关闭当前 Ubuntu 终端，重新打开生效。

创建自定义网桥 www-net（核心，容器互通）
> sudo docker network create www-net

查看网桥：
> sudo docker network ls

后续所有容器启动时都要加 `--network www-net`，容器之间可以直接用容器名互相访问。例：php 容器内连接 mysql，host 写 `mysql`；连接 redis host 写 `redis`。

执行过程：
```
administrator@PC-20260803TFLF:~$ sudo apt remove -y docker docker-engine docker.io containerd runc
Package 'docker-engine' is not installed, so not removed
Package 'docker' is not installed, so not removed
Package 'docker.io' is not installed, so not removed
Package 'containerd' is not installed, so not removed
Package 'runc' is not installed, so not removed
Summary:
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 70
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin
Installing:
  containerd.io  docker-buildx-plugin  docker-ce  docker-ce-cli

Installing dependencies:
  docker-ce-rootless-extras  iptables   libip6tc2                libnfnetlink0  libnftnl11  pigz
  docker-compose-plugin      libip4tc2  libnetfilter-conntrack3  libnftables1   nftables

Suggested packages:
  cgroupfs-mount  | cgroup-lite  docker-model-plugin  firewalld

Summary:
  Upgrading: 0, Installing: 15, Removing: 0, Not Upgrading: 70
  Download size: 95.1 MB
  Space needed: 383 MB / 1024 GB available

Get:1 https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu resolute/stable amd64 containerd.io amd64 2.4.2-4~ubuntu.26.04~resolute [23.3 MB]
Get:2 http://archive.ubuntu.com/ubuntu resolute/main amd64 libip4tc2 amd64 1.8.11-2ubuntu3 [24.2 kB]
Get:3 http://archive.ubuntu.com/ubuntu resolute/main amd64 libip6tc2 amd64 1.8.11-2ubuntu3 [24.4 kB]
Get:4 http://archive.ubuntu.com/ubuntu resolute/main amd64 libnfnetlink0 amd64 1.0.2-3build1 [15.1 kB]
Get:5 http://archive.ubuntu.com/ubuntu resolute/main amd64 libnetfilter-conntrack3 amd64 1.1.1-1 [47.5 kB]
Get:6 http://archive.ubuntu.com/ubuntu resolute/main amd64 libnftnl11 amd64 1.3.1-1 [72.3 kB]
Get:7 http://archive.ubuntu.com/ubuntu resolute/main amd64 iptables amd64 1.8.11-2ubuntu3 [381 kB]
Get:8 https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu resolute/stable amd64 docker-ce-cli amd64 5:29.10.1-1~ubuntu.26.04~resolute [8614 kB]
Get:9 http://archive.ubuntu.com/ubuntu resolute/main amd64 libnftables1 amd64 1.1.6-1 [390 kB]
Get:10 http://archive.ubuntu.com/ubuntu resolute/main amd64 nftables amd64 1.1.6-1 [76.2 kB]
Get:11 http://archive.ubuntu.com/ubuntu resolute/universe amd64 pigz amd64 2.8-1build1 [66.8 kB]
Get:12 https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu resolute/stable amd64 docker-ce amd64 5:29.10.1-1~ubuntu.26.04~resolute [25.0 MB]
Get:13 https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu resolute/stable amd64 docker-buildx-plugin amd64 0.39.1-1~ubuntu.26.04~resolute [18.0 MB]
Get:14 https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu resolute/stable amd64 docker-ce-rootless-extras amd64 5:29.10.1-1~ubuntu.26.04~resolute [10.7 MB]
Get:15 https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu resolute/stable amd64 docker-compose-plugin amd64 5.8.1-1~ubuntu.26.04~resolute [8497 kB]
Fetched 95.1 MB in 14s (7043 kB/s)
Selecting previously unselected package containerd.io.
(Reading database ... 35966 files and directories currently installed.)
Preparing to unpack .../00-containerd.io_2.4.2-4~ubuntu.26.04~resolute_amd64.deb ...
Unpacking containerd.io (2.4.2-4~ubuntu.26.04~resolute) ...
Selecting previously unselected package docker-ce-cli.
Preparing to unpack .../01-docker-ce-cli_5%3a29.10.1-1~ubuntu.26.04~resolute_amd64.deb ...
Unpacking docker-ce-cli (5:29.10.1-1~ubuntu.26.04~resolute) ...
Selecting previously unselected package libip4tc2:amd64.
Preparing to unpack .../02-libip4tc2_1.8.11-2ubuntu3_amd64.deb ...
Unpacking libip4tc2:amd64 (1.8.11-2ubuntu3) ...
Selecting previously unselected package libip6tc2:amd64.
Preparing to unpack .../03-libip6tc2_1.8.11-2ubuntu3_amd64.deb ...
Unpacking libip6tc2:amd64 (1.8.11-2ubuntu3) ...
Selecting previously unselected package libnfnetlink0:amd64.
Preparing to unpack .../04-libnfnetlink0_1.0.2-3build1_amd64.deb ...
Unpacking libnfnetlink0:amd64 (1.0.2-3build1) ...
Selecting previously unselected package libnetfilter-conntrack3:amd64.
Preparing to unpack .../05-libnetfilter-conntrack3_1.1.1-1_amd64.deb ...
Unpacking libnetfilter-conntrack3:amd64 (1.1.1-1) ...
Selecting previously unselected package libnftnl11:amd64.
Preparing to unpack .../06-libnftnl11_1.3.1-1_amd64.deb ...
Unpacking libnftnl11:amd64 (1.3.1-1) ...
Selecting previously unselected package iptables.
Preparing to unpack .../07-iptables_1.8.11-2ubuntu3_amd64.deb ...
Unpacking iptables (1.8.11-2ubuntu3) ...
Selecting previously unselected package libnftables1:amd64.
Preparing to unpack .../08-libnftables1_1.1.6-1_amd64.deb ...
Unpacking libnftables1:amd64 (1.1.6-1) ...
Selecting previously unselected package nftables.
Preparing to unpack .../09-nftables_1.1.6-1_amd64.deb ...
Unpacking nftables (1.1.6-1) ...
Selecting previously unselected package docker-ce.
Preparing to unpack .../10-docker-ce_5%3a29.10.1-1~ubuntu.26.04~resolute_amd64.deb ...
Unpacking docker-ce (5:29.10.1-1~ubuntu.26.04~resolute) ...
Selecting previously unselected package pigz.
Preparing to unpack .../11-pigz_2.8-1build1_amd64.deb ...
Unpacking pigz (2.8-1build1) ...
Selecting previously unselected package docker-buildx-plugin.
Preparing to unpack .../12-docker-buildx-plugin_0.39.1-1~ubuntu.26.04~resolute_amd64.deb ...
Unpacking docker-buildx-plugin (0.39.1-1~ubuntu.26.04~resolute) ...
Selecting previously unselected package docker-ce-rootless-extras.
Preparing to unpack .../13-docker-ce-rootless-extras_5%3a29.10.1-1~ubuntu.26.04~resolute_amd64.deb ...
Unpacking docker-ce-rootless-extras (5:29.10.1-1~ubuntu.26.04~resolute) ...
Selecting previously unselected package docker-compose-plugin.
Preparing to unpack .../14-docker-compose-plugin_5.8.1-1~ubuntu.26.04~resolute_amd64.deb ...
Unpacking docker-compose-plugin (5.8.1-1~ubuntu.26.04~resolute) ...
Setting up libip4tc2:amd64 (1.8.11-2ubuntu3) ...
Setting up libip6tc2:amd64 (1.8.11-2ubuntu3) ...
Setting up libnftnl11:amd64 (1.3.1-1) ...
Setting up docker-buildx-plugin (0.39.1-1~ubuntu.26.04~resolute) ...
Setting up containerd.io (2.4.2-4~ubuntu.26.04~resolute) ...
Created symlink '/etc/systemd/system/multi-user.target.wants/containerd.service' → '/usr/lib/systemd/system/containerd.service'.
Setting up docker-compose-plugin (5.8.1-1~ubuntu.26.04~resolute) ...
Setting up docker-ce-cli (5:29.10.1-1~ubuntu.26.04~resolute) ...
Setting up pigz (2.8-1build1) ...
Setting up libnfnetlink0:amd64 (1.0.2-3build1) ...
Setting up docker-ce-rootless-extras (5:29.10.1-1~ubuntu.26.04~resolute) ...
Setting up libnftables1:amd64 (1.1.6-1) ...
Setting up nftables (1.1.6-1) ...
Setting up libnetfilter-conntrack3:amd64 (1.1.1-1) ...
Setting up iptables (1.8.11-2ubuntu3) ...
update-alternatives: using /usr/sbin/iptables-legacy to provide /usr/sbin/iptables (iptables) in auto mode
update-alternatives: using /usr/sbin/ip6tables-legacy to provide /usr/sbin/ip6tables (ip6tables) in auto mode
update-alternatives: using /usr/sbin/iptables-nft to provide /usr/sbin/iptables (iptables) in auto mode
update-alternatives: using /usr/sbin/ip6tables-nft to provide /usr/sbin/ip6tables (ip6tables) in auto mode
update-alternatives: using /usr/sbin/arptables-nft to provide /usr/sbin/arptables (arptables) in auto mode
update-alternatives: using /usr/sbin/ebtables-nft to provide /usr/sbin/ebtables (ebtables) in auto mode
Setting up docker-ce (5:29.10.1-1~ubuntu.26.04~resolute) ...
Created symlink '/etc/systemd/system/multi-user.target.wants/docker.service' → '/usr/lib/systemd/system/docker.service'.
Created symlink '/etc/systemd/system/sockets.target.wants/docker.socket' → '/usr/lib/systemd/system/docker.socket'.
Processing triggers for man-db (2.13.1-1build1) ...
Processing triggers for libc-bin (2.43-2ubuntu2.7) ...
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo tee /etc/docker/daemon.json <<-'EOF'

  "re> {
>   "registry-mirrors": [
>     "https://hub.rat.dev",
>     "https://docker.chenby.cn",
>   ]
> }
> EOF
{
  "registry-mirrors": [
    "https://hub.rat.dev",
    "https://docker.chenby.cn",
  ]
}
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ vi /etc/docker/daemon.json
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo systemctl daemon-reload
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo systemctl restart docker
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo usermod -aG docker $USER
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ cat /etc/apt/sources.list.d/docker.list
deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu resolute stable
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ cat /etc/docker/daemon.json
{
  "registry-mirrors": [
    "https://hub.rat.dev",
    "https://docker.chenby.cn",
  ]
}
administrator@PC-20260803TFLF:~$

administrator@PC-20260803TFLF:~$ docker ps -a
permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker ps -a
[sudo: authenticate] Password:
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker run --rm hello-world
Unable to find image 'hello-world:latest' locally
administrator@PC-20260803TFLF:~$ sudo docker version
Client: Docker Engine - Community
 Version:           29.10.1
 API version:       1.57
 Go version:        go1.27.4
 Git commit:        c48360f
 Built:             Tue Nov 24 19:44:28 2026
 OS/Arch:           linux/amd64
 Context:           default

Server: Docker Engine - Community
 Engine:
  Version:          29.10.1
  API version:      1.57 (minimum version 1.40)
  Go version:       go1.27.4
  Git commit:       54cd494
  Built:            Tue Nov 24 19:44:30 2026
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          v2.4.2
  GitCommit:        b7a25261e029d68978bbf290df0a62fc819b3c51
 runc:
  Version:          1.5.3
  GitCommit:        v1.5.3-0-g46365c62
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker info
Client: Docker Engine - Community
 Version:    29.10.1
 Context:    default
 Debug Mode: false
 Plugins:
  buildx: Docker Buildx (Docker Inc.)
    Version:  v0.39.1
    Path:     /usr/libexec/docker/cli-plugins/docker-buildx
  compose: Docker Compose (Docker Inc.)
    Version:  v5.8.1
    Path:     /usr/libexec/docker/cli-plugins/docker-compose

Server:
 Containers: 0
  Running: 0
  Paused: 0
  Stopped: 0
 Images: 0
 Server Version: 29.10.1
 Storage Driver: overlayfs
  driver-type: io.containerd.snapshotter.v1
 Logging Driver: json-file
 Cgroup Driver: systemd
 Cgroup Version: 2
 Plugins:
  Volume: local
  Network: bridge host ipvlan macvlan null overlay
  Log: awslogs fluentd gcplogs gelf journald json-file local splunk syslog
 CDI spec directories:
  /etc/cdi
  /var/run/cdi
 Swarm: inactive
 Runtimes: runc io.containerd.runc.v2
 Default Runtime: runc
 Init Binary: docker-init
 containerd version: b7a25261e029d68978bbf290df0a62fc819b3c51
 runc version: v1.5.3-0-g46365c62
 init version: de40ad0
 Security Options:
  seccomp
   Profile: builtin
  cgroupns
 Kernel Version: 6.18.33.2-microsoft-standard-WSL2
 Operating System: Ubuntu 26.04.1 LTS
 OSType: linux
 Architecture: x86_64
 CPUs: 16
 Total Memory: 23.4GiB
 Name: PC-20260803TFLF
 ID: 18e518ec-0051-41d5-b5f6-606b525cc2a9
 Docker Root Dir: /var/lib/docker
 Debug Mode: false
 Experimental: false
 Insecure Registries:
  127.0.0.0/8
  ::1/128
 Registry Mirrors:
  https://docker.mirrors.ustc.edu.cn/
  https://docker.xuanyuan.me/
  https://docker.1ms.run/
  https://docker.m.daocloud.io/
 Live Restore Enabled: false
 Firewall Backend: iptables
  EnableUserlandProxy: true
  UserlandProxyPath: /usr/bin/docker-proxy

administrator@PC-20260803TFLF:~$
^Cadministrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ docker network create www-net
permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker network create www-net
f023b137c8c6167c02535dcf986baeba2c61a06d120c62fd86c4d7107a602f29
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker network ls
NETWORK ID     NAME      DRIVER    SCOPE
1a3b9cf0f12c   bridge    bridge    local
4e1fdbdaa88c   host      host      local
9c879f10c46e   none      null      local
f023b137c8c6   www-net   bridge    local
administrator@PC-20260803TFLF:~$
```

## LNMP 安装

编写 4 套独立 Dockerfile（分开目录存放）。建议目录结构（Ubuntu 内）：
```
~/docker-build/
├── php85/
│   └── Dockerfile
├── nginx/
│   └── Dockerfile
├── mysql8/
│   └── Dockerfile
└── redis/
    └── Dockerfile
```

执行过程：
```
administrator@PC-20260803TFLF:~$ sudo cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
games:x:5:60:games:/usr/games:/usr/sbin/nologin
man:x:6:12:man:/var/cache/man:/usr/sbin/nologin
lp:x:7:7:lp:/var/spool/lpd:/usr/sbin/nologin
mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
news:x:9:9:news:/var/spool/news:/usr/sbin/nologin
uucp:x:10:10:uucp:/var/spool/uucp:/usr/sbin/nologin
proxy:x:13:13:proxy:/bin:/usr/sbin/nologin
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
backup:x:34:34:backup:/var/backups:/usr/sbin/nologin
list:x:38:38:Mailing List Manager:/var/list:/usr/sbin/nologin
irc:x:39:39:ircd:/run/ircd:/usr/sbin/nologin
_apt:x:42:65534::/nonexistent:/usr/sbin/nologin
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
systemd-network:x:998:998:systemd Network Management:/:/usr/sbin/nologin
dhcpcd:x:996:996:DHCP Client Daemon:/usr/lib/dhcpcd:/bin/false
messagebus:x:995:995:System Message Bus:/nonexistent:/usr/sbin/nologin
syslog:x:100:101::/nonexistent:/usr/sbin/nologin
systemd-resolve:x:989:989:systemd Resolver:/:/usr/sbin/nologin
_chrony:x:988:988:Chrony Daemon:/var/lib/chrony:/usr/sbin/nologin
landscape:x:101:103::/var/lib/landscape:/usr/sbin/nologin
polkitd:x:987:987:User for polkitd:/:/usr/sbin/nologin
administrator:x:1000:1000::/home/administrator:/bin/bash
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ pwd
/home/administrator
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ ll /home
total 12
drwxr-xr-x  3 root          root          4096 Nov 25 13:47 ./
drwxr-xr-x 19 root          root          4096 Nov 25 13:46 ../
drwxr-x---  5 administrator administrator 4096 Dec  3 11:35 administrator/
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ mkdir docker-build
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ cd docker-build
administrator@PC-20260803TFLF:~/docker-build$
administrator@PC-20260803TFLF:~/docker-build$ mkdir ./php85
administrator@PC-20260803TFLF:~/docker-build$
administrator@PC-20260803TFLF:~/docker-build$ touch ./php85/Dockerfile
administrator@PC-20260803TFLF:~/docker-build$
administrator@PC-20260803TFLF:~/docker-build$ mkdir ./nginx
administrator@PC-20260803TFLF:~/docker-build$
administrator@PC-20260803TFLF:~/docker-build$ touch ./nginx/Dockerfile
administrator@PC-20260803TFLF:~/docker-build$
administrator@PC-20260803TFLF:~/docker-build$ mkdir ./mysql8
administrator@PC-20260803TFLF:~/docker-build$
administrator@PC-20260803TFLF:~/docker-build$ touch ./mysql8/Dockerfile
administrator@PC-20260803TFLF:~/docker-build$
administrator@PC-20260803TFLF:~/docker-build$ mkdir ./redis
administrator@PC-20260803TFLF:~/docker-build$
administrator@PC-20260803TFLF:~/docker-build$ touch ./redis/Dockerfile
administrator@PC-20260803TFLF:~/docker-build$
administrator@PC-20260803TFLF:~/docker-build$ ll
total 24
drwxr-xr-x 6 administrator administrator 4096 Dec  3 13:57 ./
drwxr-x--- 6 administrator administrator 4096 Dec  3 13:54 ../
drwxr-xr-x 2 administrator administrator 4096 Dec  3 13:57 mysql8/
drwxr-xr-x 2 administrator administrator 4096 Dec  3 13:56 nginx/
drwxr-xr-x 2 administrator administrator 4096 Dec  3 13:55 php85/
drwxr-xr-x 2 administrator administrator 4096 Dec  3 13:57 redis/
administrator@PC-20260803TFLF:~/docker-build$
administrator@PC-20260803TFLF:~/docker-build$ ll ./php85
total 8
drwxr-xr-x 2 administrator administrator 4096 Dec  3 13:55 ./
drwxr-xr-x 6 administrator administrator 4096 Dec  3 13:57 ../
-rw-r--r-- 1 administrator administrator    0 Dec  3 13:55 Dockerfile
administrator@PC-20260803TFLF:~/docker-build$
```

逐个写 Dockerfile。

### php85

* 基础镜像：php:8.5-fpm
* 需要扩展：opcache、bcmath、gd、intl、mysqli、pdo_mysql、zip、redis、swoole
* 附带：composer、nodejs24、npm、yarn、git

Dockerfile：
```
FROM php:8.5-fpm

# 时区
ENV TZ=Asia/Shanghai
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

RUN apt-get update && apt-get install -y --no-install-recommends \
    libfreetype6-dev \
    libjpeg62-turbo-dev \
    libpng-dev \
    libzip-dev \
    libicu-dev \
    libonig-dev \
    tzdata \
    git \
    unzip \
    curl \
    wget \
    && rm -rf /var/lib/apt/lists/*

# 编译gd
RUN docker-php-ext-configure gd --with-freetype --with-jpeg

# 安装 PHP 扩展，安装后默认是开启的
RUN docker-php-ext-install -j$(nproc) \
    bcmath \
    gd \
    intl \
    mysqli \
    pdo_mysql \
    zip

# 手动生成扩展加载ini，解决php8.5下不自动生成ini的bug (这里不需要，会报重复加载)
# RUN echo "extension=bcmath.so" > /usr/local/etc/php/conf.d/20-bcmath.ini \
#     && echo "extension=gd.so" > /usr/local/etc/php/conf.d/20-gd.ini \
#     && echo "extension=intl.so" > /usr/local/etc/php/conf.d/20-intl.ini \
#     && echo "extension=mysqli.so" > /usr/local/etc/php/conf.d/20-mysqli.ini \
#     && echo "extension=pdo_mysql.so" > /usr/local/etc/php/conf.d/20-pdo_mysql.ini \
#     && echo "extension=zip.so" > /usr/local/etc/php/conf.d/20-zip.ini

# ctype、fileinfo、mbstring 原生自带并默认开启

# opcache 配置，直接写入自定义ini。只写参数，不要写 zend_extension=opcache.so
RUN echo "opcache.enable=1" >> /usr/local/etc/php/conf.d/99-custom.ini \
    && echo "opcache.enable_cli=1" >> /usr/local/etc/php/conf.d/99-custom.ini \
    && echo "opcache.memory_consumption=128" >> /usr/local/etc/php/conf.d/99-custom.ini \
    && echo "opcache.max_accelerated_files=15000" >> /usr/local/etc/php/conf.d/99-custom.ini \
    && echo "opcache.max_wasted_percentage=10" >> /usr/local/etc/php/conf.d/99-custom.ini \
    && echo "opcache.revalidate_freq=60" >> /usr/local/etc/php/conf.d/99-custom.ini \
    && echo "opcache.validate_timestamps=1" >> /usr/local/etc/php/conf.d/99-custom.ini \
    && echo "opcache.save_comments=1" >> /usr/local/etc/php/conf.d/99-custom.ini

# 安装 Redis 扩展
RUN pecl install redis-6.3.0
# 启用 Redis 扩展
RUN docker-php-ext-enable redis
# RUN echo "extension=redis.so" >> /usr/local/etc/php/conf.d/20-redis.ini

# 安装 composer （从 Docker 镜像内直接复制二进制）
COPY --from=composer/composer:2-bin /composer /usr/bin/composer
RUN chmod +x /usr/bin/composer
# 优先官方源，如果需要可配置国内镜像源（建议在容器内进行修改）
RUN composer config -g repo.packagist composer https://mirrors.aliyun.com/composer/

# 安装 Node
RUN curl -fsSL https://deb.nodesource.com/setup_24.x | bash - \
    && apt-get install -y nodejs \
    && rm -rf /var/lib/apt/lists/*

# 配置npm镜像源为npmmirror，并下载yarn的镜像及配置镜像源
RUN npm config set registry https://registry.npmmirror.com \
    && npm install -g yarn \
    && yarn config set registry https://registry.npmmirror.com \
    && yarn config set sass_binary_site https://npmmirror.com/mirrors/node-sass/ \
    && yarn config set ignore-engines true

# 工作目录
WORKDIR /var/www

# 开放fpm端口
EXPOSE 9000
```

构建命令：
```
cd ~/docker-build/php85
docker build -t php85:latest .
```

php的构建是出问题最多的地方，具体问题具体解决。这里构建时间很长，至少要半小时以上。

### nginx

Dockerfile：
```
FROM nginx:stable
ENV TZ=Asia/Shanghai
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# 把默认配置目录暴露，方便WSL挂载
WORKDIR /var/www
EXPOSE 80 443
```

构建命令：
```
cd ~/docker-build/nginx
docker build -t nginx:latest .
```

**配套：catchadmin nginx 站点配置（catchadmin.conf）**

放到 Ubuntu 某个目录，比如 `~/docker-build/nginx/conf/catchadmin.conf` ：
```
server {
    listen 80;
    server_name catchadmin.test;
    root /var/www/catchadmin/public;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass php85:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

### mysql8

Dockerfile：
```
FROM mysql:8.0
ENV TZ=Asia/Shanghai
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone
EXPOSE 3306
```

构建命令：
```
cd ~/docker-build/mysql8
docker build -t mysql8:latest .
```

### redis

Dockerfile：
```
FROM redis:7-alpine
ENV TZ=Asia/Shanghai
EXPOSE 6379
```

构建命令：
```
cd ~/docker-build/redis
docker build -t redis:latest .
```

执行过程：
```
administrator@PC-20260803TFLF:~$ cd ~/docker-build/php85
administrator@PC-20260803TFLF:~/docker-build/php85$ 
administrator@PC-20260803TFLF:~/docker-build/php85$ sudo docker build -t php85:latest .
[+] Building 506.6s (3/3) FINISHED                                                         docker:default
 => [internal] load build definition from Dockerfile                                                 0.0s
 => => transferring dockerfile: 3.24kB                                                               0.0s
 => [internal] load metadata for docker.io/composer/composer:2-bin                                  37.0s
 => [internal] load metadata for docker.io/library/php:8.5-fpm                                      31.5s
 => [internal] load .dockerignore                                                                    0.0s
 => => transferring context: 2B                                                                      0.0s
 => [stage-0  1/16] FROM docker.io/library/php:8.5-fpm@sha256:d553ecd923f2c205b416b0823015d9dc15  7781.3s
 => => resolve docker.io/library/php:8.5-fpm@sha256:d553ecd923f2c205b416b0823015d9dc1553ac6f45cc9ed  0.0s
 => => sha256:12eacbaf8bce15f2fd938794501f1abbbc8f8c5183dd32506a3ef9d59a90342e 9.26kB / 9.26kB       2.1s
 => => sha256:bac08ef61bcbe6bb75c85fc9a8f28cf8122a8ca3859e6d3fd5c2cd11eb39a591 244B / 244B           2.1s
 => => sha256:3d603721c2416bf9a67d2e62a007440150cdef421cb6d9153ec606aeddb59fcd 2.45kB / 2.45kB       2.1s
 => => sha256:b80264f63a50747681cfed955a583690f0012a6e741c0524e2cd8cf4d1df319a 15.34MB / 15.34MB    99.6s
 => => sha256:4496679863fd9d29a48d2c3b47134b2f0cb90f2974efffff969c612bb31eea7f 485B / 485B           1.2s
 => => sha256:b673d607733f25f2415c4785e93364001013279a2d25de8b01f442e9520fae9e 14.75MB / 14.75MB   146.6s
 => => sha256:ffe37452aa0010a33a9e5e06a329d2aa678152892c4bd4ca37ae5418db6c56ba 223B / 223B           1.2s
 => => sha256:42e719b7b64e66ab19fc8396b89818636210b95aed510afbe29fff750e3839 117.84MB / 117.84MB  7773.4s
 => => sha256:d02f3ffa05ad356f0f8c20e08104996a198bc37d1d2032026f3beac364256552 225B / 225B           1.5s
 => => extracting sha256:d02f3ffa05ad356f0f8c20e08104996a198bc37d1d2032026f3beac364256552            0.0s
 => => extracting sha256:42e719b7b64e66ab19fc8396b89818636210b95aed510afbe29fff750e3839d2            2.6s
 => => extracting sha256:ffe37452aa0010a33a9e5e06a329d2aa678152892c4bd4ca37ae5418db6c56ba            0.0s
 => => extracting sha256:b673d607733f25f2415c4785e93364001013279a2d25de8b01f442e9520fae9e            0.1s
 => => extracting sha256:4496679863fd9d29a48d2c3b47134b2f0cb90f2974efffff969c612bb31eea7f            0.0s
 => => extracting sha256:b80264f63a50747681cfed955a583690f0012a6e741c0524e2cd8cf4d1df319a            0.5s
 => => extracting sha256:3d603721c2416bf9a67d2e62a007440150cdef421cb6d9153ec606aeddb59fcd            0.0s
 => => extracting sha256:bac08ef61bcbe6bb75c85fc9a8f28cf8122a8ca3859e6d3fd5c2cd11eb39a591            0.0s
 => => extracting sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1            0.0s
 => => extracting sha256:12eacbaf8bce15f2fd938794501f1abbbc8f8c5183dd32506a3ef9d59a90342e            0.0s
 => FROM docker.io/composer/composer:2-bin@sha256:2990de2e55e336422625cdac47b76dcf66a19e5b624d9c8b2  8.0s
 => => resolve docker.io/composer/composer:2-bin@sha256:2990de2e55e336422625cdac47b76dcf66a19e5b624  0.0s
 => => sha256:3014aedd6974b0cfaa114b0c6cca556ebd6c9aa725528607e8cb3715466d0cbb 880.86kB / 880.86kB   7.9s
 => => extracting sha256:3014aedd6974b0cfaa114b0c6cca556ebd6c9aa725528607e8cb3715466d0cbb            0.0s
 => [stage-0  2/16] RUN ln -snf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime && echo Asia/Shang  0.6s
 => [stage-0  3/16] RUN apt-get update && apt-get install -y --no-install-recommends     libfreety  10.9s
 => [stage-0  4/16] RUN docker-php-ext-configure gd --with-freetype --with-jpeg                      3.0s
 => [stage-0  5/16] RUN docker-php-ext-install -j$(nproc)     bcmath     gd     intl     mysqli     35.5s
 => [stage-0  6/16] RUN echo "extension=bcmath.so" > /usr/local/etc/php/conf.d/20-bcmath.ini     &&  0.2s
 => [stage-0  7/16] RUN echo "zend_extension=opcache.so" > /usr/local/etc/php/conf.d/99-custom.ini   0.3s
 => [stage-0  8/16] RUN pecl install redis-6.3.0                                                    18.4s
 => [stage-0  9/16] RUN docker-php-ext-enable redis                                                  0.2s
 => [stage-0 10/16] RUN echo "extension=redis.so" >> /usr/local/etc/php/conf.d/20-redis.ini          0.2s
 => [stage-0 11/16] COPY --from=composer/composer:2-bin /composer /usr/bin/composer                  0.1s
 => [stage-0 12/16] RUN chmod +x /usr/bin/composer                                                   0.2s
 => [stage-0 13/16] RUN composer config -g repo.packagist composer https://mirrors.aliyun.com/compo  0.3s
 => [stage-0 14/16] RUN curl -fsSL https://deb.nodesource.com/setup_24.x | bash -     && apt-get i  20.3s
 => [stage-0 15/16] RUN npm config set registry https://registry.npmmirror.com     && npm install -  1.7s
 => [stage-0 16/16] WORKDIR /var/www                                                                 0.1s
 => exporting to image                                                                              10.7s
 => => exporting layers                                                                              6.2s
 => => exporting manifest sha256:53f5dd79c507104c73b0be883bd9ff8db481def4da9fda586111e7c88f79972f    0.0s
 => => exporting config sha256:f275d67e6316c115569d97ca6246c70bcb307a4f3d85c13d6b45f0902823fdc9      0.0s
 => => exporting attestation manifest sha256:22f27e0df21e37badb0015e89b712da3612d90601c1a3fa2041b24  0.0s
 => => exporting manifest list sha256:562596fa2589a2e4e2bbe238f26e8e1cbb7de4453e35a9bf2e6656af0b955  0.0s
 => => naming to docker.io/library/php85:latest                                                      0.0s
 => => unpacking to docker.io/library/php85:latest                                                   4.3s
administrator@PC-20260803TFLF:~/docker-build/php85$
administrator@PC-20260803TFLF:~/docker-build/php85$
administrator@PC-20260803TFLF:~/docker-build/php85$ sudo docker images
[sudo: authenticate] Password:
                                                                                      i Info →   U  In Use
IMAGE           ID             DISK USAGE   CONTENT SIZE   EXTRA
php85:latest    562596fa2589       1.55GB          341MB
administrator@PC-20260803TFLF:~/docker-build/php85$
administrator@PC-20260803TFLF:~$ sudo docker images
                                                                                i Info →   U  In Use
IMAGE   ID             DISK USAGE   CONTENT SIZE   EXTRA
php85:latest    562596fa2589       1.55GB          341MB
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ cd ~/docker-build/nginx
administrator@PC-20260803TFLF:~/docker-build/nginx$
administrator@PC-20260803TFLF:~/docker-build/nginx$ sudo docker build -t nginx:latest .
[+] Building 295.0s (7/7) FINISHED                                                         docker:default
 => [internal] load build definition from Dockerfile                                                 0.0s
 => => transferring dockerfile: 244B                                                                 0.0s
 => [internal] load metadata for docker.io/library/nginx:stable                                    218.0s
 => [internal] load .dockerignore                                                                    0.0s
 => => transferring context: 2B                                                                      0.0s
 => [1/3] FROM docker.io/library/nginx:stable@sha256:755983e0e0e568e4c86297cc91485d7a6f9fb73e42d8a  76.3s
 => => resolve docker.io/library/nginx:stable@sha256:755983e0e0e568e4c86297cc91485d7a6f9fb73e42d8a1  0.0s
 => => sha256:8dca759e8d6f162ae92b15c3298cc79da8c841f3c75f8484bd6f1cccb6c0984a 1.40kB / 1.40kB      31.3s
 => => sha256:6666119ed60630ef702be4ba4ecf472fa7479206fec559d9f360376214f3dbe7 1.21kB / 1.21kB      31.4s
 => => sha256:3228aab0b81dbbfdf28db9cc1d3b74c85dedf6290d8d2f3bb7ca21170d1380b2 404B / 404B          31.3s
 => => sha256:ee1d33bfeafb03647646c943d303ca3962d66353876f36cc60a279074e586b29 965B / 965B          31.4s
 => => sha256:2aa14e7b2c461a6bbcbc9129ec499c564291b64972e680ef7f94d57a0c07ed8e 629B / 629B          31.5s
 => => sha256:6ceef181c6145b27e864df5db732bcd9c1158bac884a90edda00be8d3b198923 33.76MB / 33.76MB    44.3s
 => => sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861 29.84MB / 29.84MB    37.7s
 => => extracting sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861            0.6s
 => => extracting sha256:6ceef181c6145b27e864df5db732bcd9c1158bac884a90edda00be8d3b198923            0.5s
 => => extracting sha256:2aa14e7b2c461a6bbcbc9129ec499c564291b64972e680ef7f94d57a0c07ed8e            0.0s
 => => extracting sha256:ee1d33bfeafb03647646c943d303ca3962d66353876f36cc60a279074e586b29            0.0s
 => => extracting sha256:3228aab0b81dbbfdf28db9cc1d3b74c85dedf6290d8d2f3bb7ca21170d1380b2            0.0s
 => => extracting sha256:6666119ed60630ef702be4ba4ecf472fa7479206fec559d9f360376214f3dbe7            0.0s
 => => extracting sha256:8dca759e8d6f162ae92b15c3298cc79da8c841f3c75f8484bd6f1cccb6c0984a            0.0s
 => [2/3] RUN ln -snf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime && echo Asia/Shanghai > /etc  0.4s
 => [3/3] WORKDIR /var/www                                                                           0.0s
 => exporting to image                                                                               0.2s
 => => exporting layers                                                                              0.1s
 => => exporting manifest sha256:6f212aa177cac8c11f1122f8c70ed988b9df691f4bbc70c0f58ccb5c2e792c34    0.0s
 => => exporting config sha256:c86e7131383416b87a49bdc3a24b446239322c7573a61b4dc8c6044313675d25      0.0s
 => => exporting attestation manifest sha256:0d946622c4402eab517c08448a7ab31008e805ae10a3bf5165fe41  0.0s
 => => exporting manifest list sha256:ac49758c50a4e324607880d9f302777e32e4dc58b94e9d14a1726df4a4270  0.0s
 => => naming to docker.io/library/nginx:latest                                                      0.0s
 => => unpacking to docker.io/library/nginx:latest                                                   0.0s
administrator@PC-20260803TFLF:~/docker-build/nginx$
administrator@PC-20260803TFLF:~/docker-build/nginx$ cd ~/docker-build/mysql8
administrator@PC-20260803TFLF:~/docker-build/mysql8$
administrator@PC-20260803TFLF:~/docker-build/mysql8$ docker build -t mysql8:latest .
ERROR: permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
administrator@PC-20260803TFLF:~/docker-build/mysql8$
administrator@PC-20260803TFLF:~/docker-build/mysql8$ sudo docker images -a
                                                                                      i Info →   U  In Use
IMAGE          ID             DISK USAGE   CONTENT SIZE   EXTRA
php85:latest    562596fa2589       1.55GB          341MB
nginx:latest   ac49758c50a4        239MB         63.6MB
[+] Building 236.6s (6/6) FINISHED                                                         docker:default
 => [internal] load build definition from Dockerfile                                                 0.0s
 => => transferring dockerfile: 170B                                                                 0.0s
 => [internal] load metadata for docker.io/library/mysql:8.0                                       127.1s
 => [internal] load .dockerignore                                                                    0.0s
 => => transferring context: 2B                                                                      0.0s
 => [1/2] FROM docker.io/library/mysql:8.0@sha256:7dcddc01f13bab2f15cde676d44d01f61fc9f99fe7785e8  108.5s
 => => resolve docker.io/library/mysql:8.0@sha256:7dcddc01f13bab2f15cde676d44d01f61fc9f99fe7785e861  0.0s
 => => sha256:96d30d9fbee877d823d9807f43df6c030983d61d7a645d0f5ac2c7154a8abd12 120B / 120B          31.3s
 => => sha256:ab24264a27e9ec0085b30b83b81272417504c9e231d006975e9956af3526a3ab 5.33kB / 5.33kB      31.4s
 => => sha256:49ec2dab01d93d549839d59c815b48a834beca654fc9d45a86eaddc8fd82cc5a 129.37MB / 129.37MB  46.8s
 => => sha256:7534d1db9f8dcc7acdd28f0655c93bd0b045dee128866ff2809c833a6462eaf1 316B / 316B          31.3s
 => => sha256:a63160a5eda1f2bc97de740813d14908519eba5d1d59da5f7f6934126d33ce17 49.93MB / 49.93MB    37.2s
 => => sha256:4c8a3e0d4e4b216b443a3125ae3f947d8d0e9df399ba4af9bbb5823703c95c1f 335B / 335B          31.3s
 => => sha256:297d04cfe4705c95a7d1a6abb5831e3637edfebdb6b639661c8c66ff2220cd64 2.61kB / 2.61kB      33.8s
 => => sha256:0d74d296605b0eb8f94dd83441a08a413f4ae4f2aafa9e7d1e2da5adcdade645 6.17MB / 6.17MB      31.1s
 => => sha256:e3e5d1ac74c19e81a17008c972f1ca25e9c4dc509307c3eee1382e7301f0f7a4 783.56kB / 783.56kB  30.6s
 => => sha256:6ef6c7b50a938e4f81a40ed970b0a1b4d6409d55032d50c0d8a30042b484226f 884B / 884B          30.5s
 => => sha256:edf85873f64e24f7d5f7e8a2fc498afd54aa646dbf1bc7d5a2f1bf03b096d973 47.31MB / 47.31MB    35.2s
 => => extracting sha256:edf85873f64e24f7d5f7e8a2fc498afd54aa646dbf1bc7d5a2f1bf03b096d973            0.7s
 => => extracting sha256:6ef6c7b50a938e4f81a40ed970b0a1b4d6409d55032d50c0d8a30042b484226f            0.0s
 => => extracting sha256:e3e5d1ac74c19e81a17008c972f1ca25e9c4dc509307c3eee1382e7301f0f7a4            0.0s
 => => extracting sha256:0d74d296605b0eb8f94dd83441a08a413f4ae4f2aafa9e7d1e2da5adcdade645            0.1s
 => => extracting sha256:297d04cfe4705c95a7d1a6abb5831e3637edfebdb6b639661c8c66ff2220cd64            0.0s
 => => extracting sha256:4c8a3e0d4e4b216b443a3125ae3f947d8d0e9df399ba4af9bbb5823703c95c1f            0.0s
 => => extracting sha256:a63160a5eda1f2bc97de740813d14908519eba5d1d59da5f7f6934126d33ce17            0.6s
 => => extracting sha256:7534d1db9f8dcc7acdd28f0655c93bd0b045dee128866ff2809c833a6462eaf1            0.0s
 => => extracting sha256:49ec2dab01d93d549839d59c815b48a834beca654fc9d45a86eaddc8fd82cc5a            3.2s
 => => extracting sha256:ab24264a27e9ec0085b30b83b81272417504c9e231d006975e9956af3526a3ab            0.0s
 => => extracting sha256:96d30d9fbee877d823d9807f43df6c030983d61d7a645d0f5ac2c7154a8abd12            0.0s
 => [2/2] RUN ln -snf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime && echo Asia/Shanghai > /etc  0.7s
 => exporting to image                                                                               0.1s
 => => exporting layers                                                                              0.1s
 => => exporting manifest sha256:3c2fb57062c16af1ec0ebfc739b59a3ab351128cc986fc6e82cd04df481f46e4    0.0s
 => => exporting config sha256:d7dd85f0f0bcd4515d665b3b2cfcf0e7df8df5a4590c51f4b5c2edcf86405a83      0.0s
 => => exporting attestation manifest sha256:2be245d06d5ed8d8586210f350c7de8850a092716dd149d1c28378  0.0s
 => => exporting manifest list sha256:d696d7c03fb7fb76f91b171c8613e6d6b1bd5ff7cc435c89b6fe112432f0e  0.0s
 => => naming to docker.io/library/mysql8:latest                                                     0.0s
 => => unpacking to docker.io/library/mysql8:latest                                                  0.0s
administrator@PC-20260803TFLF:~/docker-build/mysql8$
administrator@PC-20260803TFLF:~/docker-build/mysql8$
administrator@PC-20260803TFLF:~/docker-build/redis$ sudo docker build -t redis:latest .
[sudo: authenticate] Password:
[+] Building 193.0s (5/5) FINISHED                                                         docker:default
 => [internal] load build definition from Dockerfile                                                 0.0s
 => => transferring dockerfile: 93B                                                                  0.0s
 => [internal] load metadata for docker.io/library/redis:7-alpine                                  126.9s
 => [internal] load .dockerignore                                                                    0.0s
 => => transferring context: 2B                                                                      0.0s
 => [1/1] FROM docker.io/library/redis:7-alpine@sha256:7f7d30b7fdd09467bac58198a1f166dd69789d348d4  65.6s
 => => resolve docker.io/library/redis:7-alpine@sha256:7f7d30b7fdd09467bac58198a1f166dd69789d348d4f  0.0s
 => => sha256:4a603bc2424cb9b79e07c150a37179a1b49afa6d88f59fce2e9fac82a30dae31 600B / 600B          31.4s
 => => sha256:710f3da1112f360bed5d2908205aeee86b9d04ecd471354cf7049a2f0bdb5c72 3.79MB / 3.79MB      32.7s
 => => sha256:0e50696bc1504ed3be4067d4b3651539aa0d54a4b79b8cc6c10ca5140fc16607 99B / 99B            31.4s
 => => sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1 32B / 32B            31.5s
 => => sha256:f5517944864070202c77841874121fc640a0cd8cebbfccc2625308524d0145dd 12.42MB / 12.42MB    34.0s
 => => sha256:ad83137ff0b259c96fe2eb6dca04de6f5ace13d489c1b75e66f7b8331cf43541 200.30kB / 200.30kB  31.9s
 => => sha256:6c0bde7286d070778d7ad43914d69f55f9408843e0ea798d5d6887fe26f68024 948B / 948B          31.5s
 => exporting to image                                                                              65.9s
 => => exporting layers                                                                              0.0s
 => => exporting manifest sha256:c285197a9ca3163796cad21113ca252934e8c6be7948591c002e56812ad8ccc9    0.0s
 => => exporting config sha256:0c1fc1033e4642b90487c1839bb97a3ee6275dd3cd84e95f7d8ce2f97a4c4507      0.0s
 => => exporting attestation manifest sha256:6e6a80fe1458efbc78668a3616548701d7665c387c72f1c22d3836  0.0s
 => => exporting manifest list sha256:9ce3b4536b02201cb72e895c5394a40537ad5c3398b1a23cefc422ba7a584  0.0s
 => => naming to docker.io/library/redis:latest                                                      0.0s
 => => unpacking to docker.io/library/redis:latest                                                  65.9s
administrator@PC-20260803TFLF:~/docker-build/redis$
administrator@PC-20260803TFLF:~/docker-build/redis$
administrator@PC-20260803TFLF:~/docker-build/redis$ sudo docker images
                                                                                      i Info →   U  In Use
IMAGE           ID             DISK USAGE   CONTENT SIZE   EXTRA
php85:latest    562596fa2589       1.55GB          341MB
nginx:latest    ac49758c50a4        239MB         63.6MB
mysql8:latest   d696d7c03fb7       1.09GB          234MB
redis:latest    9ce3b4536b02         58MB         16.4MB
administrator@PC-20260803TFLF:~/docker-build/redis$
```

## 启动容器

关键点：
1. `--network www-net` 加入网桥
2. `-v` 挂载目录，把 WSL 的 `/var/www` 挂载进 php 和 nginx
3. `-p 宿主机端口:容器端口` 映射到 WSL，Win10 访问 WSL.IP + 端口

### 启动 php85

```
docker run -d \
--name php85 \
--network www-net \
--restart unless-stopped \
-v /var/www:/var/www \
-v /etc/localtime:/etc/localtime:ro \
php85:latest
```

进入 php 容器命令：
```
docker exec -it php85 bash
```

进去之后就可以执行 `composer`、`yarn dev`、`php artisan` 等。

### 启动 nginx

```
docker run -d \
--name nginx \
--network www-net \
--restart unless-stopped \
-p 8081:80 \
-v /var/www:/var/www \
-v ~/docker-build/nginx/conf:/etc/nginx/conf.d \
-v /etc/localtime:/etc/localtime:ro \
nginx:latest
```

`-p 8081:80`：WSL 的 8081 端口映射容器 80；Win10 浏览器访问 `http://WSL_IP:8081`

获取 WSL2 IP（Ubuntu 内执行）
> hostname -I

示例输出：`172.27.xxx.xxx`，Win10 浏览器访问 `http://172.27.xxx.xxx:8081`

### 启动 mysql8

端口映射，Win10 Navicat 可连

```
docker run -d \
--name mysql8 \
--network www-net \
--restart unless-stopped \
-p 3306:3306 \
-v ~/docker-data/mysql:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD=123456 \
-e MYSQL_ROOT_HOST=% \
mysql8:latest
```

- Win10 Navicat 连接：
  主机：WSL 的 IP，端口 3306，用户 root，密码 123456
- php 容器内连接数据库 host：`mysql8`（网桥内直接容器名）

### 启动 redis

```
docker run -d \
--name redis \
--network www-net \
--restart unless-stopped \
-p 6379:6379 \
-v ~/docker-data/redis:/data \
redis:latest redis-server --appendonly yes --requirepass "123456"
```

- Win10 Redis 客户端：地址 WSLIP:6379，密码 123456
- php 容器内连接 redis host：`redis`

查看所有运行容器：
```
docker ps -a
```

执行过程：
```
administrator@PC-20260803TFLF:~$ sudo docker run -d \
> --name redis \
twork ww> --network www-net \
> --restart unless-stopped \
> -p 6388:6379 \
> -v ~/docker-data/redis:/data \
> redis:latest redis-server --appendonly yes --requirepass "123456"
72d37c8bb61849f580c79127da92f26bc98db89a52d21ea68bd4fbba85198c6f
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker run -d \
> --name mysql8 \
> --network www-net \
rt unles> --restart unless-stopped \
> -p 3307:3306 \
> -v ~/docker-data/mysql:/var/lib/mysql \
> -e MYSQL_ROOT_PASSWORD=123456 \
> -e MYSQL_ROOT_HOST=% \
> mysql8:latest
443f49209cc393e5bda12a52e9cecce54ea96b70d4830396ee6e97ff1c6c44f1
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker run -d \
> --name nginx \
> --network www-net \
> --restart unless-stopped \
> -p 8081:80 \
> -v /var/www:/var/www \
> -v ~/docker-build/nginx/conf:/etc/nginx/conf.d \
> -v /etc/localtime:/etc/localtime:ro \
x:lates> nginx:latest
27437cc43d8252797253d169e117f0bae61e9c0c15337fd21844863ce9aa1160
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker run -d \
> --name php85 \
> --network www-net \
> --restart unless-stopped \
> -v /var/www:/var/www \
> -v /etc/localtime:/etc/localtime:ro \
> php85:latest
66571b29c95fc3aec1009b8ee4c10529848b40795591896860091c3deaab346e
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ docker images
permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker images
                                                                                                                i Info →   U  In Use
IMAGE           ID             DISK USAGE   CONTENT SIZE   EXTRA
mysql8:latest   d696d7c03fb7       1.09GB          234MB    U
nginx:latest    ac49758c50a4        239MB         63.6MB    U
php85:latest    562596fa2589       1.55GB          341MB    U
redis:latest    9ce3b4536b02         58MB         16.4MB    U
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker ps -a
CONTAINER ID   IMAGE           COMMAND                  CREATED             STATUS             PORTS                                                    NAMES
66571b29c95f   php85:latest    "docker-php-entrypoi…"   14 seconds ago      Up 14 seconds      9000/tcp                                                 php85
443f49209cc3   mysql8:latest   "docker-entrypoint.s…"   About an hour ago   Up About an hour   33060/tcp, 0.0.0.0:3307->3306/tcp, [::]:3307->3306/tcp   mysql8
72d37c8bb618   redis:latest    "docker-entrypoint.s…"   About an hour ago   Up About an hour   0.0.0.0:6388->6379/tcp, [::]:6388->6379/tcp              redis
27437cc43d82   nginx:latest    "/docker-entrypoint.…"   4 hours ago         Up 4 hours         443/tcp, 0.0.0.0:8081->80/tcp, [::]:8081->80/tcp         nginx
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ hostname -I
172.21.61.8 172.17.0.1 172.18.0.1
administrator@PC-20260803TFLF:~$
```

## 宿主机连接 

查看WSL2 IP
> hostname -I

```
administrator@PC-20260803TFLF:~$ hostname -I
172.21.61.8 172.17.0.1 172.18.0.1
administrator@PC-20260803TFLF:~$
```

- `172.21.61.8`：WSL 本身的网卡 IP（宿主机 Windows、WSL 内部都可以用它）
- `172.17.0.1`：docker 默认 bridge `docker0` 的网关
- `172.18.0.1`：自建网桥 `www-net` 的网关

Windows 侧检查保留端口：
> netsh interface ipv4 show excludedportrange protocol=tcp

```
Microsoft Windows [版本 10.0.19045.5131]
(c) Microsoft Corporation。保留所有权利。

C:\Users\Administrator>netsh interface ipv4 show excludedportrange protocol=tcp

协议 tcp 端口排除范围

开始端口    结束端口
----------    --------
      1026        1125
      1862        1961
      1962        2061
     14817       14916
     50000       50059     *

* - 管理的端口排除。

C:\Users\Administrator>
```

在排除范围外，可以连接。

## Web 项目部署

查看一下 PHP 的基本信息：
```
administrator@PC-20260803TFLF:~$ sudo docker exec -it php85 bash
root@66571b29c95f:/var/www#
root@66571b29c95f:/var/www# php -v
PHP 8.5.13 (cli) (built: Nov 24 2026 04:21:01) (NTS)
Copyright (c) The PHP Group
Built by https://github.com/docker-library/php
Zend Engine v4.5.13, Copyright (c) Zend Technologies
    with Zend OPcache v8.5.13, Copyright (c), by Zend Technologies
root@66571b29c95f:/var/www#
root@66571b29c95f:/var/www# php -m
[PHP Modules]
bcmath
Core
ctype
curl
date
dom
fileinfo
filter
gd
hash
iconv
intl
json
lexbor
libxml
mbstring
mysqli
mysqlnd
openssl
pcre
PDO
pdo_mysql
pdo_sqlite
Phar
posix
random
readline
redis
Reflection
session
SimpleXML
sodium
SPL
sqlite3
standard
tokenizer
uri
xml
xmlreader
xmlwriter
Zend OPcache
zip
zlib

[Zend Modules]
Zend OPcache

root@66571b29c95f:/var/www#
root@66571b29c95f:/var/www# php -i | grep opcache.enable
opcache.enable => On => On
opcache.enable_cli => On => On
opcache.enable_file_override => Off => Off
root@66571b29c95f:/var/www#
root@66571b29c95f:/var/www# php --ini
Configuration File (php.ini) Path: "/usr/local/etc/php"
Loaded Configuration File:         (none)
Scan for additional .ini files in: "/usr/local/etc/php/conf.d"
Additional .ini files parsed:      /usr/local/etc/php/conf.d/99-custom.ini,
/usr/local/etc/php/conf.d/docker-fpm.ini,
/usr/local/etc/php/conf.d/docker-php-ext-bcmath.ini,
/usr/local/etc/php/conf.d/docker-php-ext-gd.ini,
/usr/local/etc/php/conf.d/docker-php-ext-intl.ini,
/usr/local/etc/php/conf.d/docker-php-ext-mysqli.ini,
/usr/local/etc/php/conf.d/docker-php-ext-pdo_mysql.ini,
/usr/local/etc/php/conf.d/docker-php-ext-redis.ini,
/usr/local/etc/php/conf.d/docker-php-ext-sodium.ini,
/usr/local/etc/php/conf.d/docker-php-ext-zip.ini

root@66571b29c95f:/var/www#
```

### webadmin 项目测试

在 `\\wsl.localhost\Ubuntu\var\www` 目录下，创建一个 `webadmin` 目录，用于存放 webadmin 项目的代码。

创建文件`index.php`，内容如下：
```php
<?php
phpinfo();
```

在 `\\wsl.localhost\Ubuntu\home\administrator\docker-build\nginx\conf` 目录下，创建一个 `webadmin.conf` 文件，内容如下：
```
server {
    listen 80;
    server_name webadmin.test;
    root /var/www/webadmin;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass php85:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

重启 nginx 服务：
> sudo docker restart nginx

```
administrator@PC-20260803TFLF:~$ pwd
/home/administrator
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker restart nginx
[sudo: authenticate] Password:
nginx
administrator@PC-20260803TFLF:~$
```

在 C:\Windows\System32\drivers\etc\hosts 文件中添加：
```
172.21.61.8 webadmin.test
```

浏览器访问 <http://webadmin.test:8081> ，即可看到 webadmin 项目的首页。

### catchadmin 项目部署

```
# 进入php容器
docker exec -it php85 bash
cd /var/www
# 拉取catchadmin代码
git clone https://gitee.com/catchadmin/catchAdmin.git catchadmin
# 切换 catchadmin 目录
cd catchadmin
# 配置composer镜像
composer config repo.packagist composer https://repo.packagist.org
# 安装依赖
composer install
# 安装catchadmin
php artisan catch:install
```

执行过程：
```
root@66571b29c95f:/var/www# git clone https://gitee.com/catchadmin/catchAdmin.git catchadmin
Cloning into 'catchadmin'...
remote: Enumerating objects: 14245, done.
remote: Counting objects: 100% (12/12), done.
remote: Compressing objects: 100% (12/12), done.
remote: Total 14245 (delta 5), reused 0 (delta 0), pack-reused 14233 (from 1)
Receiving objects: 100% (14245/14245), 11.17 MiB | 3.49 MiB/s, done.
Resolving deltas: 100% (7519/7519), done.
root@66571b29c95f:/var/www#
root@66571b29c95f:/var/www# cd catchadmin
root@66571b29c95f:/var/www/catchadmin#
root@66571b29c95f:/var/www/catchadmin# composer config repo.packagist composer https://repo.packagist.org
root@66571b29c95f:/var/www/catchadmin# 
root@66571b29c95f:/var/www/catchadmin# composer install
No composer.lock file present. Updating dependencies to latest instead of installing from lock file. See https://getcomposer.org/install for more information.
Loading composer repositories with package information
Updating dependencies
Lock file operations: 151 installs, 0 updates, 0 removals
  - Locking brianium/paratest (v7.20.0)
  - Locking brick/math (1.0.0)
  - Locking carbonphp/carbon-doctrine-types (3.2.1)
  - Locking catchadmin/core (1.3.6)
  - Locking catchadmin/plugin (1.2.1)
  - Locking catchadmin/plugin-hook (v0.1.3)
  - Locking catchadmin/plugin-installer (v0.1.0)
  - Locking composer/pcre (3.4.0)
  - Locking composer/semver (3.6.0)
  - Locking composer/xdebug-handler (3.1.0)
  - Locking dflydev/dot-access-data (v3.0.3)
  - Locking doctrine/deprecations (1.2.0)
  - Locking doctrine/inflector (2.1.1)
  - Locking doctrine/lexer (3.0.3)
  - Locking dragonmantank/cron-expression (v3.6.1)
  - Locking egulias/email-validator (4.0.5)
  - Locking ezyang/htmlpurifier (v4.19.1)
  - Locking fakerphp/faker (v1.24.1)
  - Locking fidry/cpu-core-counter (1.5.0)
  - Locking filp/whoops (2.19.4)
  - Locking fruitcake/php-cors (v1.4.0)
  - Locking graham-campbell/result-type (v1.2.0)
  - Locking guzzlehttp/guzzle (7.17.5)
  - Locking guzzlehttp/promises (2.6.2)
  - Locking guzzlehttp/psr7 (2.13.7)
  - Locking guzzlehttp/uri-template (v2.0.1)
  - Locking hamcrest/hamcrest-php (v3.0.0)
  - Locking iamcal/sql-parser (v0.7)
  - Locking intervention/gif (5.0.2)
  - Locking intervention/image (4.4.3)
  - Locking jean85/pretty-package-versions (2.1.1)
  - Locking larastan/larastan (v3.16.0)
  - Locking laravel/boost (v2.4.13)
  - Locking laravel/framework (v13.46.0)
  - Locking laravel/mcp (v0.9.7)
  - Locking laravel/pail (v1.3.0)
  - Locking laravel/pint (v1.32.3)
  - Locking laravel/prompts (v0.3.29)
  - Locking laravel/roster (v0.5.1)
  - Locking laravel/sail (v1.72.0)
  - Locking laravel/sanctum (v4.5.0)
  - Locking laravel/serializable-closure (v2.2.0)
  - Locking laravel/tinker (v3.2.0)
  - Locking league/commonmark (2.10.11)
  - Locking league/config (v1.2.0)
  - Locking league/flysystem (3.36.0)
  - Locking league/flysystem-local (3.35.3)
  - Locking league/mime-type-detection (1.17.0)
  - Locking league/uri (7.10.1)
  - Locking league/uri-interfaces (7.10.1)
  - Locking maatwebsite/excel (3.1.70)
  - Locking maennchen/zipstream-php (3.2.2)
  - Locking markbaker/complex (3.0.2)
  - Locking markbaker/matrix (3.0.1)
  - Locking mews/captcha (3.5.1)
  - Locking mockery/mockery (1.6.15)
  - Locking monolog/monolog (3.13.0)
  - Locking myclabs/deep-copy (1.14.0)
  - Locking nesbot/carbon (3.15.2)
  - Locking nette/php-generator (v4.2.4)
  - Locking nette/schema (v1.4.0)
  - Locking nette/utils (v4.1.6)
  - Locking nikic/php-parser (v5.10.0)
  - Locking nunomaduro/collision (v8.9.6)
  - Locking nunomaduro/termwind (v2.4.1)
  - Locking overtrue/easy-sms (3.2.2)
  - Locking pestphp/pest (v4.7.8)
  - Locking pestphp/pest-plugin (v4.0.0)
  - Locking pestphp/pest-plugin-arch (v4.0.2)
  - Locking pestphp/pest-plugin-mutate (v4.0.1)
  - Locking pestphp/pest-plugin-profanity (v4.2.1)
  - Locking phar-io/manifest (2.0.4)
  - Locking phar-io/version (3.2.1)
  - Locking phpdocumentor/reflection-common (2.2.1)
  - Locking phpdocumentor/reflection-docblock (6.0.3)
  - Locking phpdocumentor/type-resolver (2.1.0)
  - Locking phpoffice/phpspreadsheet (1.30.9)
  - Locking phpoption/phpoption (1.10.0)
  - Locking phpstan/phpdoc-parser (2.6.1)
  - Locking phpstan/phpstan (2.4.0)
  - Locking phpunit/php-code-coverage (12.5.8)
  - Locking phpunit/php-file-iterator (6.0.2)
  - Locking phpunit/php-invoker (6.0.0)
  - Locking phpunit/php-text-template (5.0.1)
  - Locking phpunit/php-timer (8.0.0)
  - Locking phpunit/phpunit (12.5.33)
  - Locking psr/clock (1.0.0)
  - Locking psr/container (2.0.2)
  - Locking psr/event-dispatcher (1.0.0)
  - Locking psr/http-client (1.0.3)
  - Locking psr/http-factory (1.1.0)
  - Locking psr/http-message (2.0)
  - Locking psr/log (3.0.2)
  - Locking psr/simple-cache (3.0.0)
  - Locking psy/psysh (v0.12.24)
  - Locking ralouphie/getallheaders (3.0.3)
  - Locking ramsey/collection (2.1.1)
  - Locking ramsey/uuid (4.10.0)
  - Locking sebastian/cli-parser (4.2.1)
  - Locking sebastian/comparator (7.1.8)
  - Locking sebastian/complexity (5.0.0)
  - Locking sebastian/diff (7.0.1)
  - Locking sebastian/environment (8.1.2)
  - Locking sebastian/exporter (7.0.3)
  - Locking sebastian/global-state (8.0.3)
  - Locking sebastian/lines-of-code (4.0.1)
  - Locking sebastian/object-enumerator (7.0.0)
  - Locking sebastian/object-reflector (5.0.0)
  - Locking sebastian/recursion-context (7.0.1)
  - Locking sebastian/type (6.0.4)
  - Locking sebastian/version (6.0.2)
  - Locking staabm/side-effects-detector (1.0.5)
  - Locking symfony/clock (v7.4.21)
  - Locking symfony/console (v7.4.24)
  - Locking symfony/css-selector (v7.4.22)
  - Locking symfony/deprecation-contracts (v3.8.1)
  - Locking symfony/error-handler (v7.4.22)
  - Locking symfony/event-dispatcher (v7.4.17)
  - Locking symfony/event-dispatcher-contracts (v3.8.1)
  - Locking symfony/finder (v7.4.25)
  - Locking symfony/http-foundation (v7.4.25)
  - Locking symfony/http-kernel (v7.4.25)
  - Locking symfony/mailer (v7.4.24)
  - Locking symfony/mime (v7.4.24)
  - Locking symfony/polyfill-ctype (v1.37.0)
  - Locking symfony/polyfill-intl-grapheme (v1.44.1)
  - Locking symfony/polyfill-intl-idn (v1.43.0)
  - Locking symfony/polyfill-intl-normalizer (v1.43.0)
  - Locking symfony/polyfill-mbstring (v1.44.1)
  - Locking symfony/polyfill-php80 (v1.43.0)
  - Locking symfony/polyfill-php83 (v1.44.1)
  - Locking symfony/polyfill-php84 (v1.43.0)
  - Locking symfony/polyfill-php85 (v1.44.0)
  - Locking symfony/polyfill-php86 (v1.44.1)
  - Locking symfony/polyfill-time (v1.42.0)
  - Locking symfony/polyfill-uuid (v1.43.0)
  - Locking symfony/process (v7.4.24)
  - Locking symfony/routing (v7.4.24)
  - Locking symfony/service-contracts (v3.8.1)
  - Locking symfony/string (v7.4.25)
  - Locking symfony/translation (v7.4.24)
  - Locking symfony/translation-contracts (v3.8.1)
  - Locking symfony/uid (v7.4.21)
  - Locking symfony/var-dumper (v7.4.24)
  - Locking symfony/yaml (v7.4.25)
  - Locking ta-tikoma/phpunit-architecture-test (0.8.7)
  - Locking theseer/tokenizer (2.0.1)
  - Locking tijsverkoyen/css-to-inline-styles (v2.4.0)
  - Locking vlucas/phpdotenv (v5.8.1)
  - Locking voku/portable-ascii (2.1.1)
  - Locking webmozart/assert (2.6.0)
Writing lock file
Installing dependencies from lock file (including require-dev)
Package operations: 151 installs, 0 updates, 0 removals
  - Installing catchadmin/plugin-installer (v0.1.0): Extracting archive
  - Installing catchadmin/plugin-hook (v0.1.3): Extracting archive
  - Installing pestphp/pest-plugin (v4.0.0): Extracting archive
  - Installing nette/utils (v4.1.6): Extracting archive
  - Installing nette/php-generator (v4.2.4): Extracting archive
  - Installing intervention/gif (5.0.2): Extracting archive
  - Installing symfony/polyfill-mbstring (v1.44.1): Extracting archive
  - Installing intervention/image (4.4.3): Extracting archive
  - Installing voku/portable-ascii (2.1.1): Extracting archive
  - Installing symfony/polyfill-php80 (v1.43.0): Extracting archive
  - Installing symfony/polyfill-ctype (v1.37.0): Extracting archive
  - Installing phpoption/phpoption (1.10.0): Extracting archive
  - Installing graham-campbell/result-type (v1.2.0): Extracting archive
  - Installing vlucas/phpdotenv (v5.8.1): Extracting archive
  - Installing symfony/css-selector (v7.4.22): Extracting archive
  - Installing tijsverkoyen/css-to-inline-styles (v2.4.0): Extracting archive
  - Installing symfony/deprecation-contracts (v3.8.1): Extracting archive
  - Installing symfony/var-dumper (v7.4.24): Extracting archive
  - Installing symfony/polyfill-uuid (v1.43.0): Extracting archive
  - Installing symfony/uid (v7.4.21): Extracting archive
  - Installing symfony/routing (v7.4.24): Extracting archive
  - Installing symfony/process (v7.4.24): Extracting archive
  - Installing symfony/polyfill-php86 (v1.44.1): Extracting archive
  - Installing symfony/polyfill-php85 (v1.44.0): Extracting archive
  - Installing symfony/polyfill-php84 (v1.43.0): Extracting archive
  - Installing symfony/polyfill-intl-normalizer (v1.43.0): Extracting archive
  - Installing symfony/polyfill-intl-idn (v1.43.0): Extracting archive
  - Installing symfony/mime (v7.4.24): Extracting archive
  - Installing psr/container (2.0.2): Extracting archive
  - Installing symfony/service-contracts (v3.8.1): Extracting archive
  - Installing psr/event-dispatcher (1.0.0): Extracting archive
  - Installing symfony/event-dispatcher-contracts (v3.8.1): Extracting archive
  - Installing symfony/event-dispatcher (v7.4.17): Extracting archive
  - Installing psr/log (3.0.2): Extracting archive
  - Installing doctrine/lexer (3.0.3): Extracting archive
  - Installing egulias/email-validator (4.0.5): Extracting archive
  - Installing symfony/mailer (v7.4.24): Extracting archive
  - Installing symfony/http-foundation (v7.4.25): Extracting archive
  - Installing symfony/error-handler (v7.4.22): Extracting archive
  - Installing symfony/http-kernel (v7.4.25): Extracting archive
  - Installing symfony/finder (v7.4.25): Extracting archive
  - Installing symfony/polyfill-intl-grapheme (v1.44.1): Extracting archive
  - Installing symfony/string (v7.4.25): Extracting archive
  - Installing symfony/console (v7.4.24): Extracting archive
  - Installing ramsey/collection (2.1.1): Extracting archive
  - Installing brick/math (1.0.0): Extracting archive
  - Installing ramsey/uuid (4.10.0): Extracting archive
  - Installing psr/simple-cache (3.0.0): Extracting archive
  - Installing psr/http-message (2.0): Extracting archive
  - Installing nunomaduro/termwind (v2.4.1): Extracting archive
  - Installing symfony/translation-contracts (v3.8.1): Extracting archive
  - Installing symfony/translation (v7.4.24): Extracting archive
  - Installing symfony/polyfill-time (v1.42.0): Extracting archive
  - Installing symfony/polyfill-php83 (v1.44.1): Extracting archive
  - Installing psr/clock (1.0.0): Extracting archive
  - Installing symfony/clock (v7.4.21): Extracting archive
  - Installing carbonphp/carbon-doctrine-types (3.2.1): Extracting archive
  - Installing nesbot/carbon (3.15.2): Extracting archive
  - Installing monolog/monolog (3.13.0): Extracting archive
  - Installing psr/http-factory (1.1.0): Extracting archive
  - Installing league/uri-interfaces (7.10.1): Extracting archive
  - Installing league/uri (7.10.1): Extracting archive
  - Installing league/mime-type-detection (1.17.0): Extracting archive
  - Installing league/flysystem-local (3.35.3): Extracting archive
  - Installing league/flysystem (3.36.0): Extracting archive
  - Installing nette/schema (v1.4.0): Extracting archive
  - Installing dflydev/dot-access-data (v3.0.3): Extracting archive
  - Installing league/config (v1.2.0): Extracting archive
  - Installing league/commonmark (2.10.11): Extracting archive
  - Installing laravel/serializable-closure (v2.2.0): Extracting archive
  - Installing laravel/prompts (v0.3.29): Extracting archive
  - Installing guzzlehttp/uri-template (v2.0.1): Extracting archive
  - Installing ralouphie/getallheaders (3.0.3): Extracting archive
  - Installing guzzlehttp/psr7 (2.13.7): Extracting archive
  - Installing guzzlehttp/promises (2.6.2): Extracting archive
  - Installing psr/http-client (1.0.3): Extracting archive
  - Installing guzzlehttp/guzzle (7.17.5): Extracting archive
  - Installing fruitcake/php-cors (v1.4.0): Extracting archive
  - Installing dragonmantank/cron-expression (v3.6.1): Extracting archive
  - Installing doctrine/inflector (2.1.1): Extracting archive
  - Installing laravel/framework (v13.46.0): Extracting archive
  - Installing mews/captcha (3.5.1): Extracting archive
  - Installing markbaker/matrix (3.0.1): Extracting archive
  - Installing markbaker/complex (3.0.2): Extracting archive
  - Installing maennchen/zipstream-php (3.2.2): Extracting archive
  - Installing ezyang/htmlpurifier (v4.19.1): Extracting archive
  - Installing composer/pcre (3.4.0): Extracting archive
  - Installing phpoffice/phpspreadsheet (1.30.9): Extracting archive
  - Installing composer/semver (3.6.0): Extracting archive
  - Installing maatwebsite/excel (3.1.70): Extracting archive
  - Installing laravel/sanctum (v4.5.0): Extracting archive
  - Installing catchadmin/core (1.3.6): Extracting archive
  - Installing symfony/yaml (v7.4.25): Extracting archive
  - Installing laravel/roster (v0.5.1): Extracting archive
  - Installing catchadmin/plugin (1.2.1): Extracting archive
  - Installing fakerphp/faker (v1.24.1): Extracting archive
  - Installing fidry/cpu-core-counter (1.5.0): Extracting archive
  - Installing filp/whoops (2.19.4): Extracting archive
  - Installing jean85/pretty-package-versions (2.1.1): Extracting archive
  - Installing phpstan/phpstan (2.4.0): Extracting archive
  - Installing iamcal/sql-parser (v0.7): Extracting archive
  - Installing larastan/larastan (v3.16.0): Extracting archive
  - Installing laravel/mcp (v0.9.7): Extracting archive
  - Installing laravel/boost (v2.4.13): Extracting archive
  - Installing laravel/pail (v1.3.0): Extracting archive
  - Installing laravel/pint (v1.32.3): Extracting archive
  - Installing laravel/sail (v1.72.0): Extracting archive
  - Installing nikic/php-parser (v5.10.0): Extracting archive
  - Installing psy/psysh (v0.12.24): Extracting archive
  - Installing laravel/tinker (v3.2.0): Extracting archive
  - Installing hamcrest/hamcrest-php (v3.0.0): Extracting archive
  - Installing mockery/mockery (1.6.15): Extracting archive
  - Installing myclabs/deep-copy (1.14.0): Extracting archive
  - Installing overtrue/easy-sms (3.2.2): Extracting archive
  - Installing staabm/side-effects-detector (1.0.5): Extracting archive
  - Installing sebastian/version (6.0.2): Extracting archive
  - Installing sebastian/type (6.0.4): Extracting archive
  - Installing sebastian/recursion-context (7.0.1): Extracting archive
  - Installing sebastian/object-reflector (5.0.0): Extracting archive
  - Installing sebastian/object-enumerator (7.0.0): Extracting archive
  - Installing sebastian/global-state (8.0.3): Extracting archive
  - Installing sebastian/exporter (7.0.3): Extracting archive
  - Installing sebastian/environment (8.1.2): Extracting archive
  - Installing sebastian/diff (7.0.1): Extracting archive
  - Installing sebastian/comparator (7.1.8): Extracting archive
  - Installing sebastian/cli-parser (4.2.1): Extracting archive
  - Installing phpunit/php-timer (8.0.0): Extracting archive
  - Installing phpunit/php-text-template (5.0.1): Extracting archive
  - Installing phpunit/php-invoker (6.0.0): Extracting archive
  - Installing phpunit/php-file-iterator (6.0.2): Extracting archive
  - Installing theseer/tokenizer (2.0.1): Extracting archive
  - Installing sebastian/lines-of-code (4.0.1): Extracting archive
  - Installing sebastian/complexity (5.0.0): Extracting archive
  - Installing phpunit/php-code-coverage (12.5.8): Extracting archive
  - Installing phar-io/version (3.2.1): Extracting archive
  - Installing phar-io/manifest (2.0.4): Extracting archive
  - Installing phpunit/phpunit (12.5.33): Extracting archive
  - Installing pestphp/pest-plugin-profanity (v4.2.1): Extracting archive
  - Installing pestphp/pest-plugin-mutate (v4.0.1): Extracting archive
  - Installing webmozart/assert (2.6.0): Extracting archive
  - Installing phpstan/phpdoc-parser (2.6.1): Extracting archive
  - Installing phpdocumentor/reflection-common (2.2.1): Extracting archive
  - Installing doctrine/deprecations (1.2.0): Extracting archive
  - Installing phpdocumentor/type-resolver (2.1.0): Extracting archive
  - Installing phpdocumentor/reflection-docblock (6.0.3): Extracting archive
  - Installing ta-tikoma/phpunit-architecture-test (0.8.7): Extracting archive
  - Installing pestphp/pest-plugin-arch (v4.0.2): Extracting archive
  - Installing nunomaduro/collision (v8.9.6): Extracting archive
  - Installing composer/xdebug-handler (3.1.0): Extracting archive
  - Installing brianium/paratest (v7.20.0): Extracting archive
  - Installing pestphp/pest (v4.7.8): Extracting archive
65 package suggestions were added by new dependencies, use `composer suggest` to see details.
Generating optimized autoload files
Class McpTokensTestCase located in ./tests/Feature/McpTokensTest.php does not comply with psr-4 autoloading standard (rule: Tests\ => ./tests). Skipping.
> Illuminate\Foundation\ComposerScripts::postAutoloadDump
> @php artisan package:discover --ansi

Deprecated: Constant PDO::MYSQL_ATTR_SSL_CA is deprecated since 8.5, use Pdo\Mysql::ATTR_SSL_CA instead in /var/www/catchadmin/config/database.php on line 62

Deprecated: Constant PDO::MYSQL_ATTR_SSL_CA is deprecated since 8.5, use Pdo\Mysql::ATTR_SSL_CA instead in /var/www/catchadmin/config/database.php on line 82

   INFO  Discovering packages.

  catchadmin/core ............................................................................................... DONE
  catchadmin/plugin ............................................................................................. DONE
  laravel/boost ................................................................................................. DONE
  laravel/mcp ................................................................................................... DONE
  laravel/pail .................................................................................................. DONE
  laravel/roster ................................................................................................ DONE
  laravel/sail .................................................................................................. DONE
  laravel/sanctum ............................................................................................... DONE
  laravel/tinker ................................................................................................ DONE
  maatwebsite/excel ............................................................................................. DONE
  mews/captcha .................................................................................................. DONE
  nesbot/carbon ................................................................................................. DONE
  nunomaduro/collision .......................................................................................... DONE
  nunomaduro/termwind ........................................................................................... DONE

97 packages you are using are looking for funding.
Use the `composer fund` command to find out more!
> @php artisan vendor:publish --tag=laravel-assets --ansi --force

Deprecated: Constant PDO::MYSQL_ATTR_SSL_CA is deprecated since 8.5, use Pdo\Mysql::ATTR_SSL_CA instead in /var/www/catchadmin/config/database.php on line 62

Deprecated: Constant PDO::MYSQL_ATTR_SSL_CA is deprecated since 8.5, use Pdo\Mysql::ATTR_SSL_CA instead in /var/www/catchadmin/config/database.php on line 82

   INFO  No publishable resources for tag [laravel-assets].

root@66571b29c95f:/var/www/catchadmin#
root@66571b29c95f:/var/www/catchadmin# php artisan catch:install

 ┌ 请输入应用名称 ──────────────────────────────────────────────┐
 │ catchadmin                                                   │
 └──────────────────────────────────────────────────────────────┘

 ┌ 请配置应用的 URL ────────────────────────────────────────────┐
 │ http://catchadmin.test:8081                                  │
 └──────────────────────────────────────────────────────────────┘

 ┌ 选择数据库驱动 ──────────────────────────────────────────────┐
 │ mysql                                                        │
 └──────────────────────────────────────────────────────────────┘

 ┌ 请输入数据库名称 ────────────────────────────────────────────┐
 │ catchadmin                                                   │
 └──────────────────────────────────────────────────────────────┘

 ┌ 请输入数据库表前缀 ──────────────────────────────────────────┐
 │ ca                                                           │
 └──────────────────────────────────────────────────────────────┘

 ┌ 请输入数据库主机地址 ────────────────────────────────────────┐
 │ mysql8                                                       │
 └──────────────────────────────────────────────────────────────┘

 ┌ 请输入数据库主机端口 ────────────────────────────────────────┐
 │ 3306                                                         │
 └──────────────────────────────────────────────────────────────┘

 ┌ 请输入数据的用户名 ──────────────────────────────────────────┐
 │ root                                                         │
 └──────────────────────────────────────────────────────────────┘

 ┌ 请输入数据库密码 ────────────────────────────────────────────┐
 │ 123456                                                       │
 └──────────────────────────────────────────────────────────────┘

 CatchAdmin  正在创建数据库[catchadmin]...
 CatchAdmin  创建数据库[catchadmin] 成功
 CatchAdmin  开始下载前端项目
Cloning into 'web'...
remote: Enumerating objects: 6076, done.
remote: Counting objects: 100% (38/38), done.
remote: Compressing objects: 100% (36/36), done.
remote: Total 6076 (delta 11), reused 0 (delta 0), pack-reused 6038 (from 1)
Receiving objects: 100% (6076/6076), 3.65 MiB | 3.17 MiB/s, done.
Resolving deltas: 100% (2981/2981), done.

 ┌ 安装前端依赖 ────────────────────────────────────────────────┐
 │ ████████████████████████████████████████████████████████████ │
 └─────────────────────────────────────────────────── 100 / 100 ┘

 CatchAdmin  composer dump autoload..., 请耐心等待
 CatchAdmin  🎉 CatchAdmin 已安装, 欢迎!

 [INFO]
         /------------------------ welcome ----------------------------\
        |               __       __       ___       __          _      |
        |   _________ _/ /______/ /_     /   | ____/ /___ ___  (_)___  |
        |  / ___/ __ `/ __/ ___/ __ \   / /| |/ __  / __ `__ \/ / __ \ |
        | / /__/ /_/ / /_/ /__/ / / /  / ___ / /_/ / / / / / / / / / / |
        | \___/\__,_/\__/\___/_/ /_/  /_/  |_\__,_/_/ /_/ /_/_/_/ /_/  |
        |                                                              |
         \ __ __ __ __ _ __ _ __ enjoy it ! _ __ __ __ __ __ __ ___ _ @
         版本: 🚀 5.x
         初始账号: catch@admin.com
         初始密码: catchadmin


 CatchAdmin  非常感谢支持我们! 是否打开文档 [yes]  Yes  OR  No  : y

sh: 1: xdg-open: not found
 CatchAdmin  官 网: https://catchadmin.com
 CatchAdmin  文 档: https://doc.catchadmin.com/docs/5.0/intro
 CatchAdmin  启动 Go: composer run dev
root@66571b29c95f:/var/www/catchadmin#
```

权限相关操作：
```
# 查看容器中 php-fpm 是哪个用户在运行
sudo docker exec php85 grep -E '^user|^group' /usr/local/etc/php-fpm.d/www.conf
# 查看 catchadmin 目录下 storage 权限
sudo docker exec php85 ls -ld /var/www/catchadmin/storage
# 改变 catchadmin 目录下 storage 权限为 www-data:www-data
sudo docker exec php85 chown -R www-data:www-data /var/www/catchadmin/storage
```

执行过程：
```
administrator@PC-20260803TFLF:/var/www/catchadmin$ sudo docker exec php85 grep -E '^user|^group' /usr/local/etc/php-fpm.d/www.conf
user = www-data
group = www-data
administrator@PC-20260803TFLF:/var/www/catchadmin$
administrator@PC-20260803TFLF:/var/www/catchadmin$ sudo docker exec php85 ls -ld /var/www/catchadmin/storage
drwxr-xr-x 8 root root 4096 Dec 10 16:11 /var/www/catchadmin/storage
administrator@PC-20260803TFLF:/var/www/catchadmin$
administrator@PC-20260803TFLF:/var/www/catchadmin$ sudo docker exec php85 chown -R www-data:www-data /var/www/catchadmin/storage
administrator@PC-20260803TFLF:/var/www/catchadmin$
administrator@PC-20260803TFLF:/var/www/catchadmin$ sudo docker exec php85 ls -ld /var/www/catchadmin/storage
drwxr-xr-x 8 www-data www-data 4096 Dec 10 16:11 /var/www/catchadmin/storage
administrator@PC-20260803TFLF:/var/www/catchadmin$
```

修改宿主机 hosts 文件后，浏览器访问：http://catchadmin.test:8081 ，查看项目首页。

可能报错：
```
Deprecated: Constant PDO::MYSQL_ATTR_SSL_CA is deprecated since 8.5, use Pdo\Mysql::ATTR_SSL_CA instead in/var/www/catchadmin/config/database.phpon line62

Deprecated: Constant PDO::MYSQL_ATTR_SSL_CA is deprecated since 8.5, use Pdo\Mysql::ATTR_SSL_CA instead in/var/www/catchadmin/config/database.phpon line82
```

打开 `catchadmin/config/database.php`，找到第 62、82 行：
```
# 原内容
PDO::MYSQL_ATTR_SSL_CA => env('MYSQL_ATTR_SSL_CA'),
# 替换为
Pdo\Mysql::ATTR_SSL_CA => env('MYSQL_ATTR_SSL_CA'),
```

### 搭建前端

一般是在开发状态中，需要  yarn dev 热启动。前端 web 目录 yarn dev 热启动：
```
# 切换到 web 目录
cd web
# 切国内源
yarn config set registry https://registry.npmmirror.com
# 安装依赖
yarn install --ignore-engines
# 热启动
yarn dev --host 0.0.0.0 --no-open
```

vite 热服务需要端口映射！如果要宿主机访问 vite，启动 php 的时候追加 `-p 10086:10086` 。

我们上面 php85 容器启动时并没有这个端口映射，需要添加。先把 php85 容器停止并删除，重新创建容器：
```
# 停止 php85 容器
docker stop php85
# 删除 php85 容器
docker rm php85

# 重新创建 php85 容器
sudo docker run -d \
--name php85 \
--network www-net \
--restart unless-stopped \
-p 10086:10086 \
-v /var/www:/var/www \
-v /etc/localtime:/etc/localtime:ro \
php85:latest
```

执行过程：
```
administrator@PC-20260803TFLF:~$ sudo docker ps -a
[sudo: authenticate] Password:
CONTAINER ID   IMAGE           COMMAND                  CREATED        STATUS             PORTS                                                    NAMES
66571b29c95f   php85:latest    "docker-php-entrypoi…"   19 hours ago   Up 19 hours        9000/tcp                                                 php85
443f49209cc3   mysql8:latest   "docker-entrypoint.s…"   20 hours ago   Up 20 hours        33060/tcp, 0.0.0.0:3307->3306/tcp, [::]:3307->3306/tcp   mysql8
72d37c8bb618   redis:latest    "docker-entrypoint.s…"   20 hours ago   Up 20 hours        0.0.0.0:6388->6379/tcp, [::]:6388->6379/tcp              redis
27437cc43d82   nginx:latest    "/docker-entrypoint.…"   22 hours ago   Up About an hour   443/tcp, 0.0.0.0:8081->80/tcp, [::]:8081->80/tcp         nginx
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker stop php85
php85
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker rm php85
php85
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker run -d \
> --name php85 \
> --network www-net \
> --restart unless-stopped \
> -p 10086:10086 \
> -v /var/www:/var/www \
> -v /etc/localtime:/etc/localtime:ro \
> php85:latest
ad9ba4eec8f0b445bf46747aed192ac02d69b24bfda41f20dbbdebe9743c47d1
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker ps -a
CONTAINER ID   IMAGE           COMMAND                  CREATED         STATUS             PORTS                                                       NAMES
ad9ba4eec8f0   php85:latest    "docker-php-entrypoi…"   6 seconds ago   Up 5 seconds       9000/tcp, 0.0.0.0:10086->10086/tcp, [::]:10086->10086/tcp   php85
443f49209cc3   mysql8:latest   "docker-entrypoint.s…"   20 hours ago    Up 20 hours        33060/tcp, 0.0.0.0:3307->3306/tcp, [::]:3307->3306/tcp      mysql8
72d37c8bb618   redis:latest    "docker-entrypoint.s…"   20 hours ago    Up 20 hours        0.0.0.0:6388->6379/tcp, [::]:6388->6379/tcp                 redis
27437cc43d82   nginx:latest    "/docker-entrypoint.…"   22 hours ago    Up About an hour   443/tcp, 0.0.0.0:8081->80/tcp, [::]:8081->80/tcp            nginx
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ sudo docker exec -it php85 bash
root@ad9ba4eec8f0:/var/www#
root@ad9ba4eec8f0:/var/www# cd catchadmin/web/
root@ad9ba4eec8f0:/var/www/catchadmin/web#
root@ad9ba4eec8f0:/var/www/catchadmin/web#
root@ad9ba4eec8f0:/var/www/catchadmin/web# yarn config set registry https://registry.npmmirror.com
yarn config v1.22.22
success Set "registry" to "https://registry.npmmirror.com".
Done in 0.04s.
root@ad9ba4eec8f0:/var/www/catchadmin/web#
root@ad9ba4eec8f0:/var/www/catchadmin/web# yarn install --ignore-engines
yarn install v1.22.22
[1/4] Resolving packages...
success Already up-to-date.
Done in 0.17s.
root@ad9ba4eec8f0:/var/www/catchadmin/web#
root@ad9ba4eec8f0:/var/www/catchadmin/web# yarn dev --host 0.0.0.0
yarn run v1.22.22
$ vite --host 0.0.0.0

  VITE v8.0.5  ready in 780 ms

  ➜  Local:   http://localhost:10086/
  ➜  Network: http://172.18.0.5:10086/
  ➜  press h + enter to show help
Error: spawn xdg-open ENOENT
    at ChildProcess._handle.onexit (node:internal/child_process:316:19)
    at onErrorNT (node:internal/child_process:554:16)
    at process.processTicksAndRejections (node:internal/process/task_queues:90:21)
^C
root@ad9ba4eec8f0:/var/www/catchadmin/web# yarn dev --host 0.0.0.0 --no-open
yarn run v1.22.22
$ vite --host 0.0.0.0 --no-open

  VITE v8.0.5  ready in 761 ms

  ➜  Local:   http://localhost:10086/
  ➜  Network: http://172.18.0.5:10086/
  ➜  press h + enter to show help
```

浏览器访问：http://172.21.61.8:10086/

如果是在生产状态中，需要 yarn build 构建。输出到项目根目录的 public/admin/ 。
部署时为 public/admin/ 配置前端静态站点，将 API 请求转发到 Laravel 的 public/ 入口，并同步设置前端 API 地址。

## 常用维护命令

停止 / 删除单个容器（不会删镜像）
```
docker stop php85
docker rm php85
```

查看容器日志
```
docker logs -f nginx
```

重建镜像（修改 Dockerfile 后）
```
cd ~/docker-build/php85
docker build -t php85:latest .
```

网桥信息
```
docker network inspect www-net
```

## 坑点说明

1. **WSL2 重启后 IP 会变！**
  每次电脑重启，WSL 的 IP 会变化，Navicat、浏览器、hosts 都要重新填新 IP；
  解决方案：或者 Windows 用 WSL 的 hostname 访问：`http://ubuntu:8081`（部分环境支持）
2. 文件权限：`\\wsl.localhost\Ubuntu\var\www` 在 Windows 直接编辑文件没问题，但是 php 写入（日志、缓存）注意 Linux 权限，必要时 `chmod -R 777 /var/www/catchadmin/storage`
3. 容器互通：**只有加入同一个 www-net 网桥，才能用容器名字通信**，不在网桥里是 ping 不通的
4. 端口冲突：如果宿主机（WSL）本身占用 80/3306，改 - p 后面的端口，例如 `-p 3307:3306`
5. swoole、redis 扩展编译：php8.5 新版本 pecl 偶尔版本兼容问题，编译失败可以换 redis/swoole 指定版本 `pecl install redis-6.1.0`

## 访问链路总结

1. Win10 浏览器 → WSL2 IP:8081 → nginx 容器 → 网桥 www-net → php85 容器（fpm）
2. php85 容器 → 网桥 → mysql8 /redis 容器
3. Win10 Navicat/RDM → WSL2 IP:3306 / 6379 → 转发到 mysql、redis 容器

## 一键启动脚本

### 不删除旧容器

下面这个脚本：**不主动stop、不rm容器**，只尝试启动已存在的容器；容器本来就在运行则跳过，不存在会提示，不会新建容器（适合WSL开机后一键拉起原有容器）。
文件名：`~/restart_all.sh`

```bash
#!/bin/bash
set -e

echo "==================== 批量启动已有容器 ===================="
containers=("php85" "nginx" "mysql8" "redis")

for c in "${containers[@]}"; do
    if docker inspect "$c" >/dev/null 2>&1; then
        status=$(docker inspect --format '{{.State.Running}}' "$c")
        if [ "$status" = "true" ]; then
            echo "[*] $c 已经在运行，跳过"
        else
            echo "[+] 启动 $c"
            docker start "$c"
        fi
    else
        echo "[!] 容器 $c 不存在，跳过（需要先run创建）"
    fi
done

echo -e "\n==================== 完成 ===================="
WSL_IP=$(hostname -I | awk '{print $1}')
echo "WSL IP: $WSL_IP"
echo "网站访问：http://${WSL_IP}:8081"
echo "Navicat：${WSL_IP}:3306  root / 123456"
echo "Redis：${WSL_IP}:6379"
echo "进入php容器：docker exec -it php85 bash"
```

使用方式

1. 写入文件
```bash
nano ~/restart_all.sh
```
粘贴代码，`Ctrl+O` 保存，`Ctrl+X` 退出
2. 加执行权限
```bash
chmod +x ~/restart_all.sh
```
3. 一键拉起
```bash
./restart_all.sh
```

配套：只停止、不删除的脚本 `~/stop_all.sh`（之前的优化版）
```bash
#!/bin/bash
echo "==================== 批量停止容器 ===================="
containers=("php85" "nginx" "mysql8" "redis")
for c in "${containers[@]}"; do
    if docker inspect "$c" >/dev/null 2>&1; then
        echo "[+] 停止 $c"
        docker stop "$c"
    else
        echo "[!] $c 不存在"
    fi
done
echo "全部停止完毕"
```
```bash
chmod +x ~/stop_all.sh
./stop_all.sh
```

逻辑说明
- 只会执行 `docker start`，**不会执行 docker run，不会重建、不会删除容器**
- 容器已经在运行 → 跳过
- 容器存在但是停止状态 → 启动
- 容器从来没创建过 → 提示跳过
- 网桥 `www-net` 在第一次 `docker run` 创建容器的时候就已经加入了，start 不需要重新处理网络

> 适用场景：WSL2关机/重启后，容器全部stop了，执行这个脚本一键恢复整套环境，原有数据、挂载、配置全部保留。

### 删除旧容器

下面这份 bash 脚本，**不使用 docker-compose**，按顺序创建网桥、依次启动 4 个容器，每次启动前会先停止+删除旧同名容器（避免名称冲突），直接在 Ubuntu（WSL2）里面运行。

> 脚本存放位置：`~/start_all.sh`
> 注意：之前已经构建好四个镜像：`php85:latest`、`nginx-custom:latest`、`mysql8:latest`、`redis:latest`
> 网桥名字：`www-net`

```bash
#!/bin/bash
set -e

echo "==================== 开始启动容器 ===================="
# 1. 创建网桥（不存在才创建，存在会跳过报错）
if ! docker network inspect www-net >/dev/null 2>&1; then
    echo "[+] 创建网桥 www-net"
    docker network create www-net
else
    echo "[*] 网桥 www-net 已存在，跳过创建"
fi

# 停止并删除旧容器
echo "[+] 清理旧容器（如果存在）"
docker stop php85 nginx mysql8 redis 2>/dev/null || true
docker rm php85 nginx mysql8 redis 2>/dev/null || true

# 2. 启动 php85
echo "[+] 启动 php85 容器"
docker run -d \
--name php85 \
--network www-net \
--restart unless-stopped \
-v /var/www:/var/www \
-v /etc/localtime:/etc/localtime:ro \
php85:latest

# 3. 启动 nginx
echo "[+] 启动 nginx 容器"
docker run -d \
--name nginx \
--network www-net \
--restart unless-stopped \
-p 8081:80 \
-v /var/www:/var/www \
-v ~/docker-build/nginx/conf:/etc/nginx/conf.d \
-v /etc/localtime:/etc/localtime:ro \
nginx-custom:latest

# 4. 启动 mysql8
echo "[+] 启动 mysql8 容器"
docker run -d \
--name mysql8 \
--network www-net \
--restart unless-stopped \
-p 3306:3306 \
-v ~/docker-data/mysql:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD=123456 \
-e MYSQL_DATABASE=catchdb \
-e MYSQL_ROOT_HOST=% \
mysql8:latest

# 5. 启动 redis
echo "[+] 启动 redis 容器"
docker run -d \
--name redis \
--network www-net \
--restart unless-stopped \
-p 6379:6379 \
-v ~/docker-data/redis:/data \
redis:latest redis-server --appendonly yes

echo -e "\n==================== 启动完成 ===================="
echo "查看容器列表：docker ps"
WSL_IP=$(hostname -I | awk '{print $1}')
echo "WSL IP: $WSL_IP"
echo "浏览器访问地址：http://${WSL_IP}:8081"
echo "Navicat连接：${WSL_IP}:3306  root / 123456"
echo "Redis客户端连接：${WSL_IP}:6379"
echo "进入php容器：docker exec -it php85 bash"
```

使用步骤

1. 在Ubuntu终端写入文件
```bash
nano ~/start_all.sh
```
粘贴全部内容，`Ctrl+O` 保存，`Ctrl+X` 退出

2. 赋予执行权限
```bash
chmod +x ~/start_all.sh
```

3. 一键启动
```bash
./start_all.sh
```

配套：停止全部容器脚本 `~/stop_all.sh`

```bash
#!/bin/bash
echo "[+] 停止所有容器"
docker stop php85 nginx mysql8 redis
echo "已停止"
```
```bash
chmod +x ~/stop_all.sh
./stop_all.sh
```

配套：删除全部容器脚本 `~/clean_all_container.sh`（只删容器，镜像、数据卷保留）

```bash
#!/bin/bash
echo "[+] 删除容器"
docker stop php85 nginx mysql8 redis 2>/dev/null || true
docker rm php85 nginx mysql8 redis 2>/dev/null || true
echo "容器清理完成"
```
```bash
chmod +x ~/clean_all_container.sh
./clean_all_container.sh
```

补充说明

1. 如果你需要前端 vite `yarn dev` 热更新，需要在 php85 的 run 命令里增加端口映射 `-p 10086:10086`，我给你改好 php85 那一段，替换脚本里php85部分即可：
```bash
# 2. 启动 php85（带vite端口映射版本）
echo "[+] 启动 php85 容器（带10086 vite端口）"
docker run -d \
--name php85 \
--network www-net \
--restart unless-stopped \
-p 10086:10086 \
-v /var/www:/var/www \
-v /etc/localtime:/etc/localtime:ro \
php85:latest
```
2. 脚本只会**删除容器**，mysql、redis的数据挂载在 `~/docker-data/`，不会丢失；镜像也不会删除。
3. WSL2 重启后，直接执行 `./start_all.sh` 拉起整套环境即可。

如果你想要，我再给一个**重建镜像+一键拉起**的合并脚本（修改Dockerfile后一键重新build+启动）。









<br/><br/><br/><br/><br/>
## 参考资料



