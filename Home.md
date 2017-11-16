Windows

要求64位Windows 7或更高版本

从Releases下载最新的预编译压缩包，仅提供64位版本。
解压缩
运行ss-qt5.exe
Linux

Fedora

目前支持RHEL 7, Fedora

使用dnf添加shadowsocks的Copr源： sudo dnf copr enable librehat/shadowsocks
使用dnf更新cache并安装：
sudo dnf update
sudo dnf install shadowsocks-qt5
如果使用传统的yum包管理工具的话，需要从Copr下载相应版本的repo文件放到/etc/yum.repos.d/下，然后通过yum安装：

sudo yum update
sudo yum install shadowsocks-qt5
RHEL/CentOS请确认已经添加了EPEL源。

Ubuntu

通过PPA源安装，仅支持Ubuntu 14.04或更高版本。

sudo add-apt-repository ppa:hzwhuang/ss-qt5
sudo apt-get update
sudo apt-get install shadowsocks-qt5
Debian

可以尝试安装Ubuntu PPA源的deb包，如果不行，请自行编译（dpkg-buildpackage -uc -us -b），在上级目录中将会生成shadowsocks-qt5的deb包，通过sudo dpkg -i来安装。

注意：你可能需要安装好的依赖关系：sudo apt-get install qt5-qmake qtbase5-dev libqrencode-dev libqtshadowsocks-dev libappindicator-dev libzbar-dev libbotan1.10-dev

Arch

官方Community源

Gentoo

gentoo-zh，由microcai维护

其他发行版

可以Google搜一下看有没有现成的二进制包或者安装源。我个人只维护Feodra和Ubuntu的源，如果您已经在维护其他发行版的源，请开issue提交到这个Wiki页面。

Mac OS X

目前需要自行从源码编译

从源码编译

参见Compiling


Build Dependencies

Make sure you've installed all dependent development packages (with -dev or -devel).

cmake >= 3.1.0
qt5-qtbase-gui >= 5.2 (qtbase5 in Debian/Ubuntu)
qrencode (libqrencode in Debian/Ubuntu)
libQtShadowsocks >= 1.10.0 (libqtshadowsocks in Debian/Ubuntu. DON'T use the trunk code)
zbar (libzbar0 in Debian/Ubuntu)
libappindicator (libappindicator1 in Debian/Ubuntu)
Check libQtShadowsocks Compiling wiki if you need to build it yourself.

Compiling

GNU/Linux

mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr
make -j4
sudo make install
macOS

Check libQtShadowsocks Building on macOS page before you proceed.

Requirements

Xcode & Command Line Tools
Homebrew
Dependencies

brew update
brew install libqrencode zbar
Installation

mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local
make
make install
To create an Xcode project, use qmake -spec macx-xcode

qt-build-environment
After install dependencies mentioned in Wiki, you need to setup build environment as following:

Add /usr/local/bin to PATH
Add environment variable PKG_CONFIG_PATH with value /path/to/qrencode/pkgconfig
If you got following messages, please refer to corresponding solutions:

Message:

dyld: Symbol not found: __cg_jpeg_resync_to_restart
  Referenced from: /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
  Expected in: /usr/local/lib/libJPEG.dylib
 in /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
The program has unexpectedly finished.
Solution:

➜  ls -l /usr/local/lib/libJPEG.dylib
lrwxr-xr-x  1 hzxie  admin  35 Feb 16 22:57 libJPEG.dylib -> ../Cellar/jpeg/8d/lib/libjpeg.dylib
➜  rm /usr/local/lib/libJPEG.dylib
➜  ln -s /System/Library/Frameworks/ImageIO.framework/Resources/libJPEG.dylib /usr/local/lib/libJPEG.dylib
Message:

dyld: Symbol not found: __cg_TIFFClientOpen
  Referenced from: /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
  Expected in: /usr/local/lib/libTIFF.dylib
 in /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
The program has unexpectedly finished.
Solution:

➜  ls -l /usr/local/lib/libTIFF.dylib
lrwxr-xr-x  1 hzxie  admin  43 Feb 16 22:57 /usr/local/lib/libTIFF.dylib -> ../Cellar/libtiff/4.0.7_2/lib/libtiff.dylib
➜  rm /usr/local/lib/libTIFF.dylib
➜  ln -s /System/Library/Frameworks/ImageIO.framework/Resources/libTIFF.dylib /usr/local/lib/libTIFF.dylib
Message:

dyld: Symbol not found: __cg_png_create_info_struct
  Referenced from: /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
  Expected in: /usr/local/lib/libPng.dylib
 in /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
The program has unexpectedly finished.
Solution:

➜  ls -l /usr/local/lib/libPng.dylib
lrwxr-xr-x  1 hzxie  admin  40 Feb 16 20:34 /usr/local/lib/libPng.dylib -> ../Cellar/libpng/1.6.28/lib/libpng.dylib
➜  rm /usr/local/lib/libPng.dylib
➜  ln -s /System/Library/Frameworks/ImageIO.framework/Resources/libPng.dylib /usr/local/lib/libPng.dylib



内容索引

连接
添加
搜索过滤
编辑配置
测试延迟
流量统计
日志记录
应用程序的代理设置
操作系统设置
开机自动启动
全局代理
从其他客户端迁移
其他说明
注意：本条目内容按照最新发布的Shadowsocks-Qt5进行更新

连接

添加

手动添加

见编辑配置一节

URI

通过ss://开头的URI添加「连接」（该URI可以通过「分享」时获得）。错误的ss://字串将会使输入框变成红色，正确则为绿色。

自二维码图像文件

打开包含Shadowsocks配置的二维码图像文件解码来添加「连接」（实质和ss://是一样的）。

扫描屏幕上的二维码

扫描屏幕上的二维码来添加「连接」，如果屏幕上包含多个二维码，则以最后一个被扫描到的有效二维码为准

用捕获器扫描二维码

弹出一个（半）透明对话框，调整对话框的大小和位置使其遮盖住屏幕上的二维码图像。如二维码有效，对话框将自动关闭并弹出编辑连接的对话框。

搜索过滤

通过 设置 | 显示过滤栏 来开关过滤栏，或者按下键盘快捷键Ctrl+F。在过滤栏键入任何表格视图中的信息来过滤视图中显示的连接，搜索过滤支持通配符“*”。

编辑配置

双击主窗口（「连接编辑器」）列表中未连接的「连接」，或者右键选择「编辑」，或者从菜单栏的「连接」菜单选择「编辑」
添加新的连接时也会打开编辑对话框
配置项	解释
配置名称	「连接」的名称
服务器地址	Shadowsocks服务器的IP地址或者域名
服务器端口	Shadowsocks服务器的端口
密钥	Shadowsocks的加密密钥
本地地址	本地代理服务器监听IP地址
本地端口	本地代理服务器监听端口
本地服务器类型	本地代理服务器的类型
加密方式	Shadowsocks的加密方式
一次验证	对数据包进行校验以提升CCA安全性（实验性功能，需要最新的shadowsocks-libev服务端）
超时	TCP连接的最长空闲时间（秒）
重置数据流量	流量统计中本期的最后一天，超过该天后，本期流量将被重置清零
自动化	程序启动时自动连接（Shadowsocks-Qt5启动时自动激活该「连接」）
调试	日志打开Debug级别的输出
点击确定后，配置文件并不会被马上更新，程序将在退出的时候将配置一次性写入到磁盘。如果程序工作不稳定，您可以点击 文件 | 手动保存 来手动将配置文件更新。

测试延迟*

选中需要测试的「连接」
点击工具栏上的「测试延迟」按钮（或者通过右键菜单或菜单栏）
测试完成后将在主窗口的「延迟」一栏显示结果，如果服务器在3秒钟之内无响应，则视为超时。
*: 延迟测试功能通过对SOCKS连接计时实现（服务器禁止常规的ping不妨碍延迟测试）。

**: 如果显示错误，可能是服务端的shadowsocks未运行或者防火墙配置不当造成的。

流量统计

状态对话框在2.5.0被移除，取而代之的是把流量信息直接放在主窗口的表格视图中。

表头	解释
本期用量	当前使用周期（一般即本月）消耗的流量
累计用量	本连接自创建以来消耗的总流量
重置日期	过了该日期后，本期流量统计将被清零
日志记录

通过右键菜单或者菜单栏的「连接」菜单选择「查看日志」即可打开「日志查看器」对话框。出现连接异常，可以通过查看日志来排查问题所在。注意：日志不会被保存，软件退出后日志将丢失。

应用程序的代理设置

IE浏览器

Internet设置 | 连接 | LAN设置， 代理服务器地址填127.0.0.1，端口为「连接」配置中的「本地端口」。注意「连接」配置中的「本地服务器类型」一定要选择HTTP(S)（IE不支持SOCKS5连接）

Firefox/Chrome/Chromium/国产Chromium套壳浏览器

配置代理服务器的地址为127.0.0.1（即本地地址），端口为「连接」配置中的「本地端口」，连接类型根据「连接」配置中的「本地服务器类型」选择SOCKS5或HTTP(S)（很重要！）

操作系统设置

开机自动启动

Windows Vista/7

请参考微软官方指南设定自启动应用程序： English (US) | 中文（简体）

Windows 8

请参考微软官方指南添加应用程序到自动启动文件夹： English (US) | 中文（繁体）

Linux

不同桌面环境有所差异，但大部分均提供设置自动启动的图形化程序。以下说明链接到英文网页，如需中文请自行搜索。如未收录您所使用的桌面环境请自行搜索。

桌面环境	文档链接
KDE	KDE Forum
Unity	Ask Ubuntu
GNOME 3	Ask Fedora
XFCE	Xubuntu Geek
LXDE	LXDE Wiki
全局代理

Windows下可以使用Proxifier来实现全局代理（参考指南）。 Linux用户若桌面环境支持，可以直接设置全局代理（注意如果代理类型是SOCKS5，请在系统设置的HTTP代理一栏留空。若代理类型是HTTP(S)，请在SOCKS5代理一栏留空）

从其他客户端迁移

旧版Shadowsocks-Qt5和Shadowsocks for Windows

点击菜单栏上的 文件 | 从gui-config.json导入连接
选择gui-config.json文件
注意：只有「连接」会被导入，通用配置项不会被导入。

命令行式的客户端

Python、C-libev、Go、shadowsocks-libqss等版本的配置文件（config.json），通过 连接 | 添加 | 自 config.json 来导入。暂不支持多服务器或者多端口等复杂的config.json，仅支持导入基础的config.json（可以参考shadowsocks-libqss的示例文件）

其他说明

在可以使用SOCKS5代理的情况下尽量使用SOCKS5模式，HTTP(S)代理模式本质上是二重代理（把HTTP请求通过上级SOCKS5代理转发），对性能有一定的影响。

操作变化

2.x中关闭窗口将自动隐藏到系统托盘，最小化将最小化到任务栏。单击系统托盘自动在显示和隐藏之间切换。
启动后自动连接改为每个「连接」的配置项，而非全局设置
可以同时连接多个「连接」，每个「连接」拥有自己独立的「日志」
配置文件从JSON格式改为INI格式（每个「连接」不再明文保存！）


Issues列表中是目前master分支中依然存在的问题，在汇报问题之前请先确保没有和已有的问题（包括已关闭的）重复。请尽可能详尽地描述您的问题、使用环境、版本，以及最重要的一点：稳定重现问题的步骤。

全平台

配置没有保存

2.4.0起在「文件」菜单下提供了「手动保存」的操作，可以手动把配置保存到磁盘文件。
2.6.1起新增、编辑、删除连接或更改常规设置后会自动保存配置文件
Windows

影响范围：仅Windows

支持版本

仅支持64位Windows 7或更高版本（你或许可以自行编译支持32位Windows）

迅雷下载服务导致异常

大量issues证明迅雷会导致shadowsocks端口监听异常。请汇报issue时确认通过卸载迅雷并重启电脑无法解决。

Linux

影响范围：全部Linux平台

不显示系统托盘图标

目前在Unity、XFCE、Pantheon、MATE、Cinnamon桌面环境下会使用Application Indicator，其他桌面环境直接使用Qt系统托盘。如有问题请新开issue说明你的桌面环境（贴出终端运行echo $XDG_CURRENT_DESKTOP的结果）和发行版。

Ubuntu##

影响范围：仅Ubuntu及其衍生发行版（如Linux Mint和elementary OS）

不显示菜单栏

解决办法见#80

Mac OS X

2.7.0起支持Mac OS X（自行编译，未测试）
