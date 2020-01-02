*本教程旨在使科研学习等合法活动更加便捷，禁止非法使用！*
# 目录
- [什么是科学上网？](#-%E4%BB%80%E4%B9%88%E6%98%AF%E7%A7%91%E5%AD%A6%E4%B8%8A%E7%BD%91)
- [Brook - 主推的代理软件](#-brook---%E4%B8%BB%E6%8E%A8%E7%9A%84%E4%BB%A3%E7%90%86%E8%BD%AF%E4%BB%B6)
---
# ※ 什么是科学上网？
1. [中文维基百科对科学上网的介绍](https://zh.wikipedia.org/zh-cn/%E7%AA%81%E7%A0%B4%E7%BD%91%E7%BB%9C%E5%AE%A1%E6%9F%A5)（[网页截图](https://github.com/anonymousuo/Storage/raw/master/image/Wiki_%E7%BF%BB%E5%A2%99.png)）
2. [中文维基百科对科学上网方法的总结](https://zh.wikipedia.org/zh-cn/Template:%E7%AA%81%E7%A0%B4%E7%BD%91%E7%BB%9C%E5%B0%81%E9%94%81%E6%8A%80%E6%9C%AF)
# ※ Brook - 主推的代理软件
## 1. 介绍
[Brook的GitHub主页](https://github.com/txthinking/brook)
## 2. 下载
一般而言点击**备份**可以不用梯子下载：  
1. [Windows客户端（命令行版本）](https://github.com/txthinking/brook/releases/download/v20200102/brook_windows_amd64.exe)（[下载页面](https://github.com/txthinking/brook/releases)，[备份](https://github.com/anonymousuo/Storage/raw/master/software/brook)） 
2. [Android客户端](https://github.com/txthinking/brook/releases/download/v20200102/Brook.apk)（[下载页面](https://github.com/txthinking/brook/releases)）  
3. [iOS客户端](https://apps.apple.com/us/app/brook-a-cross-platform-proxy/id1216002642)（只能用**非中国大陆**账户登录App Store下载）
4. [Debian客户端](https://github.com/txthinking/brook/releases/download/v20200102/brook)（[下载页面](https://github.com/txthinking/brook/releases)，[备份](https://github.com/anonymousuo/Storage/raw/master/software/brook_windows_amd64.exe)）
## 3. Windows客户端使用方法（命令行版本）
1. 参考[官方说明](https://github.com/txthinking/brook#client)，在客户端同一目录新建文本文档，输入`brook_windows_amd64.exe client -l 127.0.0.1:1080 -i 127.0.0.1 -s server_address:port -p password`，另存为`.bat`格式，用时双击即可。
2. 安装浏览器插件[SwitchyOmega](https://github.com/FelisCatus/SwitchyOmega)。Chrome浏览器点击[这个页面](https://chrome.google.com/webstore/detail/proxy-switchyomega/padekgcemlokbadohgkifijomclgjgif)安装，FireFox浏览器点击[这个页面](https://addons.mozilla.org/zh-CN/firefox/addon/switchyomega/)安装
3. 安装好浏览器插件后打开插件设置页面，点击左侧栏 **+新建情景模式...**
4. 在弹出的框中设置情景模式名称为 **proxy**（名称随意）并选择情景模式的类型为 **代理服务器**
5. 设置"proxy"情景模式，代理协议：SOCKS5，代理服务器：127.0.0.1，代理端口：1080。如下图所示：  
![](https://github.com/anonymousuo/Storage/raw/master/image/proxy.png)
6. 重复步骤3，在弹出的框中设置情景模式名称为 **auto switch**（名称随意）并选择情景模式的类型为 **自动切换模式**
7. 点击 **+添加规则列表**，并设置**auto switch**自动切换模式。在 **(按照规则列表匹配请求)** 选择 **proxy**，在 **默认情景模式** 选择 **直接连接**，在 **规则列表网址** 中填入https://raw.githubusercontent.com/gfwlist/gfwlist/master/gfwlist.txt  
![](https://github.com/anonymousuo/Storage/raw/master/image/auto%20switch.png)
8. 点击左侧栏 **界面**，并将 **切换选项** 中的 **初始情景模式** 设置为 **auto switch**
9. 点击浏览器插件栏中的插件图标并选择 **auto switch**
## 4. Android客户端使用方法  
安装好软件并打开，在 **服务器** 栏填入IP地址和端口号，格式为 **IP:端口**，在 **密码** 栏填入密码，点击 **开启**（和Windows客户端使用方法一致）。您可以通过点击16次版本号开启模式选项，有“全局”、“白名单”、“黑名单”和“TCP-Only”四种模式供选择，建议使用默认的“白名单”模式（参见[官方说明](https://github.com/txthinking/brook/wiki/Mode-in-Brook-GUI-client#android-gui-client)）。如果在“白名单”模式下网页打不开，可以使用“全局模式”，如果仍打不开，则不是GFW的问题。
## 5. iOS客户端使用方法
参考Android客户端使用方法
## 6. Debian客户端使用方法
1. 在终端运行命令`wget https://github.com/txthinking/brook/releases/download/v20190601/brook && chmod +x brook` **或** 直接[下载](#2-%E4%B8%8B%E8%BD%BD)并在客户端同一目录打开终端运行命令`chmod +x brook`
2. 参考[官方说明](https://github.com/txthinking/brook#client)，在客户端同一目录打开终端运行命令`nohup brook client -l 127.0.0.1:1080 -i 127.0.0.1 -s server_address:port -p password`