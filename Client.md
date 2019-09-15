*本教程旨在使科研学习等合法活动更加便捷，禁止非法使用！*
# 目录
- [什么是科学上网？](#-%E4%BB%80%E4%B9%88%E6%98%AF%E7%A7%91%E5%AD%A6%E4%B8%8A%E7%BD%91)
- [Brook - 主推的代理软件](#-brook---%E4%B8%BB%E6%8E%A8%E7%9A%84%E4%BB%A3%E7%90%86%E8%BD%AF%E4%BB%B6)
- [Tor Browser - 专注于匿名和安全的浏览器](#-tor-browser---%E4%B8%93%E6%B3%A8%E4%BA%8E%E5%8C%BF%E5%90%8D%E5%92%8C%E5%AE%89%E5%85%A8%E7%9A%84%E6%B5%8F%E8%A7%88%E5%99%A8)
---
# ※ 什么是科学上网？
1. [中文维基百科对科学上网的介绍](https://zh.wikipedia.org/zh-cn/%E7%AA%81%E7%A0%B4%E7%BD%91%E7%BB%9C%E5%AE%A1%E6%9F%A5)（[网页截图](https://github.com/anonymousuo/Storage/raw/master/image/FireShot%20Capture%20001%20-%20%E7%AA%81%E7%A0%B4%E7%BD%91%E7%BB%9C%E5%AE%A1%E6%9F%A5%20-%20%E7%BB%B4%E5%9F%BA%E7%99%BE%E7%A7%91%EF%BC%8C%E8%87%AA%E7%94%B1%E7%9A%84%E7%99%BE%E7%A7%91%E5%85%A8%E4%B9%A6%20-%20zh.wikipedia.org.png)）
2. [中文维基百科对科学上网方法的总结](https://zh.wikipedia.org/zh-cn/Template:%E7%AA%81%E7%A0%B4%E7%BD%91%E7%BB%9C%E5%B0%81%E9%94%81%E6%8A%80%E6%9C%AF)
# ※ Brook - 主推的代理软件
## 1. 介绍
[Brook的GitHub主页](https://github.com/txthinking/brook)
## 2. 下载
一般而言点击 *备份* 可以不用梯子下载：  
1. [Windows客户端](https://github.com/txthinking/brook/releases/download/v20190601/Brook.exe)（[下载页面](https://github.com/txthinking/brook/releases)，[备份](https://github.com/anonymousuo/Storage/raw/master/software/Brook.exe)，[v20190401](https://github.com/anonymousuo/Storage/raw/master/software/Brook_v20190401.exe)） 
2. [Android客户端](https://github.com/txthinking/brook/releases/download/v20190601/Brook.apk)（[下载页面](https://github.com/txthinking/brook/releases)，[备份](https://github.com/anonymousuo/Storage/raw/master/software/Brook.apk)）  
3. [iOS客户端](https://apps.apple.com/us/app/brook-a-cross-platform-proxy/id1216002642)（只能用**非中国大陆**账户登录App Store下载）
4. [Debian客户端](https://github.com/txthinking/brook/releases/download/v20190601/brook)（[下载页面](https://github.com/txthinking/brook/releases)，[备份](https://github.com/anonymousuo/Storage/raw/master/software/brook)）
## 3. Windows客户端使用方法
1. 安装软件并双击运行，在第一行填入 **IP:端口**（如1.2.3.4:80），在第二行填入 **密码**，点击 **Connect**。一般而言如果浏览器使用**系统代理**的话就可以直接科学上网了。这里需要说明的是，Brook的Windows客户端默认开启本地的1080端口且使用内置的白名单设置（参见[官方说明](https://github.com/txthinking/brook/wiki/Mode-in-Brook-GUI-client#macoswindows-gui-client)）。虽然官方也在不断更新白名单，但为了使得代理规则具有更高的**可定制性**，您可以参考接下来的步骤进行设定
2. 安装浏览器插件[SwitchyOmega](https://github.com/FelisCatus/SwitchyOmega)。Chrome浏览器点击[这个页面](https://chrome.google.com/webstore/detail/proxy-switchyomega/padekgcemlokbadohgkifijomclgjgif)安装，FireFox浏览器点击[这个页面](https://addons.mozilla.org/zh-CN/firefox/addon/switchyomega/)安装
3. 安装好浏览器插件后打开插件设置页面，点击左侧栏 **+新建情景模式...**
4. 在弹出的框中设置情景模式名称为 **proxy**（名称随意）并选择情景模式的类型为 **代理服务器**
5. 设置"proxy"情景模式，代理协议：SOCKS5，代理服务器：127.0.0.1，代理端口：1080。如下图所示：  
![](https://raw.githubusercontent.com/anonymousuo/Storage/master/image/proxy.jpg)
6. 重复步骤3，在弹出的框中设置情景模式名称为 **auto proxy**（名称随意）并选择情景模式的类型为 **自动切换模式**
7. 点击 **+添加规则列表**，并设置auto brook自动切换模式。在 **(按照规则列表匹配请求)** 选择*proxy*，在 **默认情景模式** 选择*直接连接*，在 **规则列表网址** 中填入https://raw.githubusercontent.com/gfwlist/gfwlist/master/gfwlist.txt  
![](https://raw.githubusercontent.com/anonymousuo/Storage/master/image/auto%20proxy.jpg)
8. 点击左侧栏 **界面**，并将 **切换选项** 中的 **初始情景模式** 设置为 **auto proxy**
9. 点击浏览器插件栏中的插件图标并选择 **auto proxy**
## 4. Android客户端使用方法  
安装好软件并打开，在 **服务器** 栏填入IP地址和端口号，格式为 **IP:端口**，在 **密码** 栏填入密码，点击 **开启**（和Windows客户端使用方法一致）。您可以通过点击16次版本号开启模式选项，有“全局”、“白名单”、“黑名单”和“TCP-Only”四种模式供选择，建议使用默认的“白名单”模式（参见[官方说明](https://github.com/txthinking/brook/wiki/Mode-in-Brook-GUI-client#android-gui-client)）。如果在“白名单”模式下网页打不开，可以使用“全局模式”，如果仍打不开，则不是GFW的问题。
## 5. iOS客户端使用方法
参考Android客户端使用方法【[返回目录](#%E7%9B%AE%E5%BD%95)】
## 6. Debian客户端使用方法
1. 在终端运行命令`wget https://github.com/txthinking/brook/releases/download/v20190601/brook && chmod +x brook` **或** 直接[下载](#2-%E4%B8%8B%E8%BD%BD)并在终端运行命令`chmod +x dir_of_brook`（`dir_of_brook`是brook的文件路径，下同）
2. 在终端运行命令`nohup dir_of_brook client -l 127.0.0.1:1080 -i 127.0.0.1 -s IP:Port -p password`
# ※ Tor Browser - 专注于匿名和安全的浏览器
## 1. 介绍
1. [中文维基百科](https://zh.wikipedia.org/zh-cn/Tor)（[网页截图](https://raw.githubusercontent.com/anonymousuo/Storage/master/image/screencapture-zh-wikipedia-org-wiki-Tor.png)）
2. [官网](https://www.torproject.org/zh-CN/)
## 2. 下载
[Windows客户端](https://www.torproject.org/dist/torbrowser/8.5.5/torbrowser-install-win64-8.5.5_zh-CN.exe)（[下载页面](https://www.torproject.org/zh-CN/download/languages/)）
## 3. Windows客户端使用方法
参考[编程随想的博客](https://program-think.blogspot.com/2018/04/gfw-tor-browser-7.5-meek.html)（[网页截图](https://raw.githubusercontent.com/anonymousuo/Storage/master/image/screencapture-program-think-blogspot-2018-04-gfw-tor-browser-7-5-meek-html.png)）【[返回目录](#%E7%9B%AE%E5%BD%95)】
