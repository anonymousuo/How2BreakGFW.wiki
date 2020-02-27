*安全上网*
# 目录
- [虚拟机或沙盒](#-%E8%99%9A%E6%8B%9F%E6%9C%BA%E6%88%96%E6%B2%99%E7%9B%92)
- [代理](#-%E4%BB%A3%E7%90%86)
- [浏览器]()
# ※ 虚拟机或沙盒
## 1. 介绍
推荐在虚拟机或沙盒中安全上网。Windows下可以选择[Hyper-V](https://docs.microsoft.com/zh-cn/virtualization/hyper-v-on-windows/)或[VirtualBox](https://www.virtualbox.org/)虚拟机，也可以选择[Windows 沙盒](https://docs.microsoft.com/zh-cn/windows-insider/at-home/whats-new-wip-at-home-1903#windows-%E6%B2%99%E7%9B%92windows-sandbox)或[Sandboxie](https://www.sandboxie.com/)沙盒。
## 2. 下载
Hyper-V内置于 **Windows 10 企业版、专业版或教育版**，无需单独下载；Windows 沙盒随 **Windows 10 专业版和企业版** 一起提供，也无需单独下载。VirtualBox在[这个页面](https://www.virtualbox.org/wiki/Downloads)下载，Sandboxie在[这个页面](https://www.sandboxie.com/DownloadSandboxie)下载。
# ※ 代理
## 1. 介绍
推荐使用 **前置代理+Tor** 进行安全上网。前置代理的选择和使用可以参考本[Wiki](https://github.com/anonymousuo/How2BreakGFW/wiki)的[Client](https://github.com/anonymousuo/How2BreakGFW/wiki/Client)和[Server](https://github.com/anonymousuo/How2BreakGFW/wiki/Server)。Tor的基本用法参考[官网](https://www.torproject.org/zh-CN/)，更多内容参考[官方手册](https://2019.www.torproject.org/docs/tor-manual.html.en)。
## 2. 下载（Tor）
下载页面：**[CLI](https://www.torproject.org/zh-CN/download/tor/)** **[GUI](https://www.torproject.org/zh-CN/download/languages/)**  
[Windows客户端（CLI）](https://www.torproject.org/dist/torbrowser/9.0.5/tor-win32-0.4.2.6.zip)  
[Windows客户端（GUI）](https://www.torproject.org/dist/torbrowser/9.0.5/torbrowser-install-win64-9.0.5_zh-CN.exe)  
[Android客户端（GUI）](https://www.torproject.org/zh-CN/download/#android)  
[Linux客户端（GUI）](https://www.torproject.org/dist/torbrowser/9.0.5/tor-browser-linux64-9.0.5_zh-CN.tar.xz)
## 3. 推荐用法（Windows）
下载[Windows客户端（CLI）](https://www.torproject.org/dist/torbrowser/9.0.5/tor-win32-0.4.2.6.zip)，解压后如下操作：  
① 在`Tor`文件夹中新建一个`Data`文件夹。  
② 把原`Data\Tor`文件夹中的`geoip`和`geoip6`复制到新的`Data`文件夹中。  
③ 在新`Data`文件夹中新建一个`torrc`文件，参考[官方说明](https://2019.www.torproject.org/docs/tor-manual.html.en)输入如下代码（若使用[Brook](https://github.com/anonymousuo/How2BreakGFW/wiki/Client#-brook)作为前置代理则`port=1080`，若使用[geph](https://github.com/anonymousuo/How2BreakGFW/wiki/Client#-geph)作为前置代理则`port=9909`）： 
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
使用时先运行Brook或geph再双击运行`.bat`文件文件即可。
# ※ 浏览器
## 1. 介绍
