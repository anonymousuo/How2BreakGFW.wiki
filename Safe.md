*安全上网*
# 目录
- [浏览器](#-%E6%B5%8F%E8%A7%88%E5%99%A8)
- [代理](#-%E4%BB%A3%E7%90%86)
- [虚拟机或沙盒](#-%E8%99%9A%E6%8B%9F%E6%9C%BA%E6%88%96%E6%B2%99%E7%9B%92)
# ※ 浏览器
## 1. 介绍
- 推荐使用[Firefox ESR](https://support.mozilla.org/zh-CN/kb/switch-to-firefox-extended-support-release-esr)，它与[Firefox](https://www.mozilla.org/zh-CN/firefox/new/)的不同之处可以看[这里](如何选择Firefox升级渠道)。可以通过设置`user.js`的方式让Firefox ESR更安全。
- 在需要访问`.onion`网络或不想自己配置浏览器的话推荐使用[Tor Browser](https://www.torproject.org/zh-CN/)。
## 2. 下载
- Firefox ESR的官方下载链接是[这个](https://download.mozilla.org/?product=firefox-esr-latest-ssl&os=win64&lang=zh-CN)，下载页面在[这里](https://www.mozilla.org/zh-CN/firefox/all/#product-desktop-esr)。也可以选择[便携版本（PortableApps.com）](https://portableapps.com/apps/internet/firefox-portable-esr)。
- Tor Browser的下载页面在[这里](https://www.torproject.org/zh-CN/download/languages/)。
## 3. 推荐用法
- 若使用Firefox ESR，可以参考[`ghacks-user.js`](https://github.com/ghacksuserjs/ghacks-user.js/blob/master/user.js)配置`user.js`。也推荐阅读[这篇文章](https://restoreprivacy.com/firefox-privacy/)。
- 若使用Tor Browser，可以参考[官方用户手册](https://tb-manual.torproject.org/)。
# ※ 代理
## 1. 介绍
我们可以把安全上网分成普通模式和严格模式。
- 普通模式下推荐使用[Brook](https://github.com/anonymousuo/How2BreakGFW/wiki/Client#-brook)或[geph](https://github.com/anonymousuo/How2BreakGFW/wiki/Client#-geph)作为浏览器的代理。
- 严格模式下推荐使用**Brook/geph+Tor**的模式。
## 2. 下载
- Brook的下载参考[这个](https://github.com/anonymousuo/How2BreakGFW/wiki/Client#2-%E4%B8%8B%E8%BD%BD)，geph的下载参考[这个](https://github.com/anonymousuo/How2BreakGFW/wiki/Client#2-%E4%B8%8B%E8%BD%BD-1)。
- 使用Firefox ESR时需要下载Tor的[Windows 专家套件](https://www.torproject.org/zh-CN/download/tor/)，使用Tor Browser时无需下载Tor的Windows 专家套件。
## 3. 推荐用法（Windows）
- Brook的推荐用法看[这里](https://github.com/anonymousuo/How2BreakGFW/wiki/Client#3-%E6%8E%A8%E8%8D%90%E7%94%A8%E6%B3%95windows)，geph的推荐用法看[这里](https://github.com/anonymousuo/How2BreakGFW/wiki/Client#3-%E6%8E%A8%E8%8D%90%E7%94%A8%E6%B3%95windows-1)。  
- 在严格模式下使用Firefox ESR时Tor的配置和运行参考如下操作：   
① 下载Tor的[Windows 专家套件](https://www.torproject.org/zh-CN/download/tor/)并解压后在`Tor`文件夹中新建一个`Data`文件夹。  
② 把原`Data\Tor`文件夹中的`geoip`和`geoip6`复制到新的`Data`文件夹中。  
③ 在新`Data`文件夹中新建一个`torrc`文件，参考[官方说明](https://2019.www.torproject.org/docs/tor-manual.html.en)输入如下代码（若使用Brook作为前置代理则`port=1080`，若使用geph作为前置代理则`port=9909`）：  
`Socks5Proxy 127.0.0.1:port`  
`GeoIPFile .\Data\geoip`  
`GeoIPv6File .\Data\geoip6`  
`ExcludeNodes {cn},{hk},{mo},{kp},{ir},{sy},{pk},{cu},{vn},{ru},{by}`  
④ 删除原`Data`文件夹。  
⑤ 在`Tor`文件夹中新建一个`.bat`文件，参考[官方说明](https://2019.www.torproject.org/docs/tor-manual.html.en)输入如下代码：  
`@echo off`  
`.\tor.exe -f .\Data\torrc --DataDirectory .\Data`  
使用时先运行Brook或geph再双击运行`.bat`文件即可。
- 在严格模式下使用Tor Browser时需要先运行Brook或geph再设置Tor Browser的网桥和代理。
# ※ 虚拟机或沙盒
## 1. 介绍
严格模式下推荐在虚拟机或沙盒中安全上网。Windows下可以选择[Hyper-V](https://docs.microsoft.com/zh-cn/virtualization/hyper-v-on-windows/)或[VirtualBox](https://www.virtualbox.org/)虚拟机，也可以选择[Windows 沙盒](https://docs.microsoft.com/zh-cn/windows-insider/at-home/whats-new-wip-at-home-1903#windows-%E6%B2%99%E7%9B%92windows-sandbox)或[Sandboxie](https://www.sandboxie.com/)沙盒。
## 2. 下载
- Hyper-V内置于 **Windows 10 企业版、专业版或教育版**，无需单独下载；Windows 沙盒随 **Windows 10 专业版和企业版** 一起提供，也无需单独下载。
- VirtualBox在[这个页面](https://www.virtualbox.org/wiki/Downloads)下载，Sandboxie在[这个页面](https://www.sandboxie.com/DownloadSandboxie)下载。