*安全上网*
|目录|
|:--|
|[浏览器](#-%E6%B5%8F%E8%A7%88%E5%99%A8)|
|[代理](#-%E4%BB%A3%E7%90%86)|
|[虚拟机或沙盒](#-%E8%99%9A%E6%8B%9F%E6%9C%BA%E6%88%96%E6%B2%99%E7%9B%92)|
# ※ 浏览器
## 1. 介绍
- 推荐使用[Firefox ESR](https://support.mozilla.org/zh-CN/kb/switch-to-firefox-extended-support-release-esr)，它与[Firefox](https://www.mozilla.org/zh-CN/firefox/new/)的不同之处可以看[这里](https://support.mozilla.org/zh-CN/kb/%E5%A6%82%E4%BD%95%E9%80%89%E6%8B%A9Firefox%E5%8D%87%E7%BA%A7%E6%B8%A0%E9%81%93)。可以通过设置[`user.js`](http://kb.mozillazine.org/User.js_file)的方式让Firefox ESR更安全。推荐阅读官方文档《[保护您的隐私
](https://support.mozilla.org/zh-CN/products/firefox/protect-your-privacy)》和《[如何安全上网](https://support.mozilla.org/zh-CN/kb/%E5%A6%82%E4%BD%95%E5%AE%89%E5%85%A8%E4%B8%8A%E7%BD%91)》。
- 不想自己配置浏览器的话推荐使用[Tor Browser](https://www.torproject.org/zh-CN/)。
## 2. 下载
- Firefox ESR的官方下载链接是[这个](https://download.mozilla.org/?product=firefox-esr-latest-ssl&os=win64&lang=zh-CN)，下载页面在[这里](https://www.mozilla.org/zh-CN/firefox/all/#product-desktop-esr)。也可以选择[便携版Firefox ESR](https://portableapps.com/apps/internet/firefox-portable-esr)。
- Tor Browser的下载页面在[这里](https://www.torproject.org/zh-CN/download/languages/)。
## 3. 推荐用法
若使用Firefox ESR，不论是安装版还是便携版，都推荐参考[`pyllyukko user.js`](https://raw.githubusercontent.com/pyllyukko/user.js/master/user.js)和[`arkenfox user.js`](https://raw.githubusercontent.com/arkenfox/user.js/master/user.js)配置`user.js`。也推荐阅读[这篇文章](https://restoreprivacy.com/firefox-privacy/)进行一些配置。
***
若使用便携版Firefox ESR，推荐按照如下的方法进行配置：  
**①** 下载安装包并运行，得到一个`FirefoxPortableESR`文件夹。  
**②** 把设置好的`user.js`复制到`FirefoxPortableESR`文件夹中。  
**③** 在`FirefoxPortableESR`文件夹下新建一个`.bat`文件，比如`setup.bat`，输入如下代码并双击运行：
```
md .\Data\profilesafe
move .\user.js .\Data\profilesafe
del %0
```
**④** 在`FirefoxPortableESR`文件夹下新建一个`.bat`文件，比如`safe.bat`，输入如下代码并双击运行：
```
.\App\Firefox64\firefox.exe -no-remote -profile .\Data\profilesafe
```
- Firefox的更多命令行参数参考[官方说明](https://developer.mozilla.org/en-US/docs/Mozilla/Command_Line_Options)和[ghacks.net](https://www.ghacks.net/2017/10/08/the-most-important-firefox-command-line-options/)。

**⑤** 使用浏览器时双击运行`safe.bat`即可。  
**⑥** 可以在`FirefoxPortableESR`文件夹下新建一个`.bat`文件，比如`clean.bat`，输入如下代码并双击运行：
```
rd /s /q .\App\Firefox
del .\FirefoxPortable.exe
del .\help.html
```
`clean.bat`可以删除一些无用的文件，有助于节省硬盘空间。（每次下载安装包更新后都需要运行`clean.bat`，若浏览器设置了自动更新则不需要。）
***
若使用Tor Browser，可以参考[官方用户手册](https://tb-manual.torproject.org/)。
# ※ 代理
## 1. 介绍
- 自建代理服务要注意：① 目标网站知道代理服务器的IP地址，可以通过连接Tor规避这一点；② 服务器提供商可能知道你的公网IP，因此要选择靠谱的服务器提供商或连接公共网络增加隐匿性。  
使用免费代理服务要注意：① 无法规避免费代理服务器知道你的公网IP，可以连接公共网络增加隐匿性；② 免费代理服务器知道你访问过哪些网站，可以通过连接Tor规避这一点。
- [这个教程](https://github.com/anonymousuo/How2BreakGFW/wiki/Client)介绍了多种代理服务。推荐通过“（前置）代理+Tor”的方法匿名上网。
## 2. 下载
- [这个教程](https://github.com/anonymousuo/How2BreakGFW/wiki/Client)提供了多种代理服务的下载地址。
- 使用Firefox ESR时需要下载Tor的[Windows 专家套件](https://www.torproject.org/zh-CN/download/tor/)，使用Tor Browser时无需下载Tor的Windows 专家套件。
## 3. 推荐用法（Windows）
参考[这个教程](https://github.com/anonymousuo/How2BreakGFW/wiki/Client)中多种代理服务的使用方法。
***
使用Firefox ESR时Tor的配置和运行参考如下操作：   
**①** 下载Tor的Windows 专家套件并解压，得到2个文件夹，分别是`Data`和`Tor`。  
**②** 在`Data`和`Tor`文件夹的同路径新建一个`.bat`文件，比如`setup.bat`，输入如下代码并双击运行：
```
md .\Tor\Data
move .\Data\Tor\geoip .\Tor\Data
move .\Data\Tor\geoip6 .\Tor\Data
rd /s /q .\Data
del %0
```
**③** 在`Tor\Data`文件夹中新建一个`torrc`文件，参考[官方说明](https://2019.www.torproject.org/docs/tor-manual.html.en)的 **GENERAL OPTIONS**  和 **CLIENT OPTIONS** 输入如下代码（`port`表示代理服务的本地监听端口）：
```
DataDirectory .\Data
Socks5Proxy 127.0.0.1:port
GeoIPFile .\Data\geoip
GeoIPv6File .\Data\geoip6
ExcludeNodes {cn},{hk},{mo},{kp},{ir},{sy},{pk},{cu},{vn},{ru},{by}
```
- 如果对节点有要求，可以用`EntryNodes`规定入口节点，`MiddleNodes`规定中间节点，`ExitNodes`规定出口节点。

**④** 在`Tor`文件夹中新建一个`.bat`文件，比如`tor.bat`，参考[官方说明](https://2019.www.torproject.org/docs/tor-manual.html.en)的 **COMMAND-LINE OPTIONS** 输入如下代码：
```
.\tor.exe -f .\Data\torrc
```
使用时先运行代理服务再双击运行`tor.bat`即可。
***
使用Tor Browser时需要先运行代理服务再设置Tor Browser的网桥和代理。
# ※ 虚拟机或沙盒
## 1. 介绍
通过代理可以匿名上网，为了防止黑客入侵推荐使用虚拟机或沙盒安全上网。Windows下可以选择[Hyper-V](https://docs.microsoft.com/zh-cn/virtualization/hyper-v-on-windows/)或[VirtualBox](https://www.virtualbox.org/)虚拟机，也可以选择[Windows 沙盒](https://docs.microsoft.com/zh-cn/windows-insider/at-home/whats-new-wip-at-home-1903#windows-%E6%B2%99%E7%9B%92windows-sandbox)或[Sandboxie-Plus](https://sandboxie-plus.com/)沙盒。
## 2. 下载
- Hyper-V内置于 **Windows 10 企业版、专业版或教育版**，无需单独下载；Windows 沙盒随 **Windows 10 专业版和企业版** 一起提供，也无需单独下载。
- VirtualBox在[这个页面](https://www.virtualbox.org/wiki/Downloads)下载，Sandboxie在[这个页面](https://github.com/sandboxie-plus/Sandboxie/releases)下载。