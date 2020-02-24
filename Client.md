*本教程旨在使科研学习等合法活动更加便捷，禁止非法使用！*
# 目录
- [科学上网简介](#-%E7%A7%91%E5%AD%A6%E4%B8%8A%E7%BD%91%E7%AE%80%E4%BB%8B)
- [Brook](#-brook)
- [geph](#-geph)
- [Tor](#-tor)
---
# ※ 科学上网简介
基本内容查看维基百科的[突破网络审查](https://zh.wikipedia.org/zh-cn/%E7%AA%81%E7%A0%B4%E7%BD%91%E7%BB%9C%E5%AE%A1%E6%9F%A5)词条。本教程涉及的方法属于[代理服务器](https://zh.wikipedia.org/zh-cn/%E7%AA%81%E7%A0%B4%E7%BD%91%E7%BB%9C%E5%AE%A1%E6%9F%A5#%E4%BB%A3%E7%90%86%E6%9C%8D%E5%8A%A1%E5%99%A8)。其中[Brook](#-brook)一般需要自己搭建服务器，相关教程参见[这个](https://github.com/anonymousuo/How2BreakGFW/wiki/Server)，[geph](#-geph)和[Tor](#-tor)则无需自己搭建服务器。
# ※ Brook
## 1. 介绍
基本用法参考[官方GitHub](https://github.com/txthinking/brook)，更多内容参考[官方Wiki](https://github.com/txthinking/brook/wiki)。
## 2. 下载
**[下载页面](https://github.com/txthinking/brook/releases)**  
[Windows客户端（CLI）](https://github.com/txthinking/brook/releases/download/v20200201/brook_windows_amd64.exe)  
[Windows客户端（GUI）](https://github.com/txthinking/brook/releases/download/v20200201/Brook.msi)  
[Android客户端（GUI）](https://github.com/txthinking/brook/releases/download/v20200102/Brook.apk)  
[iOS客户端（GUI）](https://apps.apple.com/us/app/brook-a-cross-platform-proxy/id1216002642)（只能用**非中国大陆**账户登录App Store下载）  
[Linux客户端（CLI）](https://github.com/txthinking/brook/releases/download/v20200201/brook)
## 3. 推荐用法（Windows）
下载[Windows客户端（CLI）](https://github.com/txthinking/brook/releases/download/v20200201/brook_windows_amd64.exe)，在同目录新建一个`.bat`文件，参考[官方说明](https://github.com/txthinking/brook#client)输入如下代码：  
***
`@echo off`  
`.\brook_windows_amd64.exe client -l 127.0.0.1:1080 -i 127.0.0.1 -s server_address:port -p password`  
***
使用时双击运行即可。  

- 为了使科学上网的体验更加，推荐如下使用浏览器插件[SwitchyOmega](https://github.com/FelisCatus/SwitchyOmega)：  
① Chrome浏览器点击[这个页面](https://chrome.google.com/webstore/detail/proxy-switchyomega/padekgcemlokbadohgkifijomclgjgif)安装，FireFox浏览器点击[这个页面](https://addons.mozilla.org/zh-CN/firefox/addon/switchyomega/)安装。  
② 安装好浏览器插件后打开插件设置页面，点击左侧栏 **+新建情景模式...**。  
③ 在弹出的框中设置情景模式名称为 **brook**（名称随意）并选择情景模式的类型为 **代理服务器**。  
④ 设置"brook"情景模式，代理协议：SOCKS5，代理服务器：127.0.0.1，代理端口：1080。  
⑤ 点击左侧栏 **+新建情景模式...**，在弹出的框中设置情景模式名称为 **auto switch**（名称随意）并选择情景模式的类型为 **自动切换模式**。  
⑥ 点击 **+添加规则列表**，并设置**auto switch**自动切换模式。在 **(按照规则列表匹配请求)** 选择 **proxy**，在 **默认情景模式** 选择 **直接连接**，在 **规则列表网址** 中填入`https://raw.githubusercontent.com/gfwlist/gfwlist/master/gfwlist.txt`。    
⑦ 点击左侧栏 **界面**，并将 **切换选项** 中的 **初始情景模式** 设置为 **auto switch**。  
⑧ 点击浏览器插件栏中的插件图标并选择 **auto switch**。
# ※ geph
## 1. 介绍
基本用法参考[官网](https://geph.io/zhs/)和[官方GitHub](https://github.com/geph-official/geph2)，更多内容参考[官方Wiki](https://github.com/geph-official/geph2/wiki)。
## 2. 下载
下载页面：**[CLI](https://github.com/geph-official/gephng-binaries/tree/master/build)** **[GUI](https://geph.io/zhs/#download-links)**  
[Windows客户端（CLI）](https://github.com/geph-official/gephng-binaries/raw/master/build/geph-client-windows-i386-v0.18.4.exe)  
[Windows客户端（GUI）](https://dl.geph.io/desktop-builds/geph-windows-3.4.2-setup.exe)  
[Android客户端（GUI）](https://dl.geph.io/android-builds/geph-android-3.4.2.apk)  
[Linux客户端（CLI）](https://github.com/geph-official/gephng-binaries/raw/master/build/geph-client-linux-amd64-v0.18.4)
## 3. 推荐用法（Windows）
下载[Windows客户端（CLI）](https://github.com/geph-official/gephng-binaries/raw/master/build/geph-client-windows-i386-v0.18.4.exe)，在同目录新建一个`.bat`文件，参考[官方说明](https://github.com/geph-official/geph2/wiki/Advanced-usage#using-geph-client-on-the-official-network)输入如下代码（可以参考[这份文件](https://raw.githubusercontent.com/geph-official/gephgui/master/src/pages/exitList.js)更改服务器）：  
***
`@echo off`  
`.\geph-client-windows-i386.exe geph-client -exitName jp-tyo-01.exits.geph.io -exitKey 107b64be61eef80a863362b84c7ebc730f81e903697c6e632f2908a62a60163d`  
***
使用时双击运行即可。  

- 程序默认的SOCKS5代理端口是9909，因此在使用SwitchyOmega插件时应修改代理端口为9909。
# ※ Tor
## 1. 介绍
基本用法参考[官网](https://www.torproject.org/zh-CN/)，更多内容参考[官方手册](https://2019.www.torproject.org/docs/tor-manual.html.en)。
## 2. 下载
下载页面：**[CLI](https://www.torproject.org/zh-CN/download/tor/)** **[GUI](https://www.torproject.org/zh-CN/download/languages/)**  
[Windows客户端（CLI）](https://www.torproject.org/dist/torbrowser/9.0.5/tor-win32-0.4.2.6.zip)  
[Windows客户端（GUI）](https://www.torproject.org/dist/torbrowser/9.0.5/torbrowser-install-win64-9.0.5_zh-CN.exe)  
[Android客户端（GUI）](https://www.torproject.org/zh-CN/download/#android)  
[Linux客户端（GUI）](https://www.torproject.org/dist/torbrowser/9.0.5/tor-browser-linux64-9.0.5_zh-CN.tar.xz)
## 3. 推荐用法（Windows）
下载[Windows客户端（CLI）](https://www.torproject.org/dist/torbrowser/9.0.5/tor-win32-0.4.2.6.zip)，解压后如下操作：  
① 在`Tor`文件夹中新建一个`Data`文件夹。  
② 把原`Data\Tor`文件夹中的`geoip`和`geoip6`复制到新的`Data`文件夹中。  
③ 在新`Data`文件夹中新建一个`torrc`文件，参考[官方说明](https://2019.www.torproject.org/docs/tor-manual.html.en)输入如下代码（若使用Brook作为前置代理则`port=1080`，若使用geph作为前置代理则`port=9909`）： 
***
`Socks5Proxy 127.0.0.1:port`  
`GeoIPFile .\Data\geoip`  
`GeoIPv6File .\Data\geoip6`  
`ExcludeNodes {cn},{hk},{mo},{kp},{ir},{sy},{pk},{cu},{vn},{ru},{by}`
*** 
④ 删除原`Data`文件夹。  
⑤ 在`Tor`文件夹中新建一个`.bat`文件，参考[官方说明](https://2019.www.torproject.org/docs/tor-manual.html.en)输入如下代码： 
***
`@echo off`  
`.\tor.exe -f .\Data\torrc --DataDirectory .\Data`  
***
使用时先运行Brook或geph再双击运行该`bat`文件即可。