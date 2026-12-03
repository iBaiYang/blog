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

> 环境：Win10 + WSL2 Ubuntu，全部手动 docker 命令 + 独立 Dockerfile
> 网桥名称：`www-net`
> 项目目录：`/var/www`（Windows 访问路径：`\\wsl.localhost\Ubuntu\var\www`）
> 容器清单：
> 1. php85 容器（内置 git、composer、nodejs/npm/yarn、php 扩展：opcache、bcmath、gd、intl、mysqli、pdo_mysql、zip、redis、swoole）
> 2. nginx 容器（独立 Dockerfile）
> 3. mysql8.0 容器（独立 Dockerfile）
> 4. redis 容器（独立 Dockerfile）
> 镜像加速源：`https://registry.docker-cn.com,https://docker.mirrors.ustc.edu.cn,https://docker.xuanyuan.me,https://docker.1ms.run,https://docker.m.daocloud.io`
> 目标：Win10 浏览器访问项目、Win10 客户端（Navicat/DBeaver、Redis Desktop Manager）直连 mysql、redis
> 前置重点：WSL2 的网络是 NAT 模式，Win10 访问容器：**容器端口映射到 WSL2 的端口，Win10 访问 WSL2 的 IP + 端口**；容器之间靠网桥 `www-net` 用容器名互相通信。

## 正文

### 安装 Ubuntu

可以在 微软商店中搜索 Ubuntu 进行安装。安装后系统的根目录在 `\\wsl.localhost\Ubuntu` 下，可以在 `\\wsl$` 下看到入口。

`wsl -d Ubuntu` 进入 Ubuntu 环境，初始需要设置用户名和密码，密码可以简单一些，比如 admin 和 123456。

`hostnamectl` 查看版本。

另外可创建项目如 webadmin 的文件目录 `/var/www/webadmin`，修改权限为 `777`。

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
administrator@PC-20260803TFLF:~$ sudo mkdir -p /var/www/webadmin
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
```

安装 git（Ubuntu 系统层面 git）：
> sudo apt install git -y

```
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
    "https://registry.docker-cn.com",
    "https://docker.mirrors.ustc.edu.cn",
    "https://docker.xuanyuan.me",
    "https://docker.1ms.run",
    "https://docker.m.daocloud.io"
  ]
}
EOF
```

补充区分一句话：
- apt 源：Ubuntu 系统软件包（git、gcc、lib 库）
- docker-ce 源：**docker 本身的安装包**（docker-ce，你现在下载慢的就是它）
- daemon.json registry-mirrors：`docker pull` 拉镜像加速（php、nginx、mysql 这些镜像）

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
docker info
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
>     "https://registry.docker-cn.com",
>     "https://docker.mirrors.ustc.edu.cn",
>     "https://docker.xuanyuan.me",
>     "https://docker.1ms.run",
docker.m>     "https://docker.m.daocloud.io"
>   ]
> }
> EOF
{
  "registry-mirrors": [
    "https://registry.docker-cn.com",
    "https://docker.mirrors.ustc.edu.cn",
    "https://docker.xuanyuan.me",
    "https://docker.1ms.run",
    "https://docker.m.daocloud.io"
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
    "https://registry.docker-cn.com",
    "https://docker.mirrors.ustc.edu.cn",
    "https://docker.xuanyuan.me",
    "https://docker.1ms.run",
    "https://docker.m.daocloud.io"
  ]
}
administrator@PC-20260803TFLF:~$
administrator@PC-20260803TFLF:~$ docker info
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
permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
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






<br/><br/><br/><br/><br/>
## 参考资料



