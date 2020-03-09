*梯子筛选标准：软件开源+用法傻瓜+效果稳定*
# 目录
- [Brook](#-brook)
- [geph](#-geph)
- [Lightsocks](#-lightsocks)
- [Daze](#-daze)
- [goflyway](#-goflyway)
---
# ※ Brook
## 1. 介绍
- 官方没有提供代理服务。自己搭建代理服务参考[这个教程](https://github.com/anonymousuo/How2BreakGFW/wiki/Server)，免费代理服务可以参考[这个](https://gitlab.com/free9999/ipupdate/-/raw/master/brook/brook.bat)。
- 基本用法参考[官方GitHub](https://github.com/txthinking/brook)，更多内容参考[官方Wiki](https://github.com/txthinking/brook/wiki)。
## 2. 下载
**[下载页面](https://github.com/txthinking/brook/releases)**  
[Windows客户端（CLI）](https://github.com/txthinking/brook/releases/download/v20200201/brook_windows_amd64.exe)  
[Windows客户端（GUI）](https://github.com/txthinking/brook/releases/download/v20200201/Brook.msi)  
[Android客户端（GUI）](https://github.com/txthinking/brook/releases/download/v20200102/Brook.apk)  
[iOS客户端（GUI）](https://apps.apple.com/us/app/brook-a-cross-platform-proxy/id1216002642)（只能用**非中国大陆**账户登录App Store下载）  
[Linux客户端（CLI）](https://github.com/txthinking/brook/releases/download/v20200201/brook)
## 3. 推荐用法（Windows）
下载Windows客户端（CLI），在**同路径**新建一个`.bat`文件，如`brook.bat`。自建代理服务时可参考[官方说明](https://github.com/txthinking/brook#client)输入代码：  
***
`@echo off`  
`.\brook_windows_amd64.exe client -l 127.0.0.1:1080 -i 127.0.0.1 -s server_address:port -p password`  
***
使用[免费代理服务](https://gitlab.com/free9999/ipupdate/-/raw/master/brook/brook.bat)时输入代码：  
***
`@echo off`  
`.\brook_windows_amd64.exe wsclient -l 127.0.0.1:1080 -i 127.0.0.1 -s wss://www.free4444.xyz:443 -p dongtaiwang.com`  
***
使用时双击运行`brook.bat`。  
- 为了使科学上网的体验更加方便，推荐如下使用浏览器插件[SwitchyOmega](https://github.com/FelisCatus/SwitchyOmega)：  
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
- 官方提供代理服务，无账号密码可以使用但可能无法配置参数（待验证）。  
- 基本用法参考[官网](https://geph.io/zhs/)和[官方GitHub](https://github.com/geph-official/geph2)，更多内容参考[官方Wiki](https://github.com/geph-official/geph2/wiki)。
## 2. 下载
下载页面：**[CLI](https://github.com/geph-official/gephng-binaries/tree/master/build)** **[GUI](https://geph.io/zhs/#download-links)**  
[Windows客户端（CLI）](https://github.com/geph-official/gephng-binaries/raw/master/build/geph-client-windows-i386-v0.18.9.exe)  
[Windows客户端（GUI）](https://dl.geph.io/desktop-builds/geph-windows-3.4.5-setup.exe)  
[Android客户端（GUI）](https://dl.geph.io/android-builds/geph-android-3.4.5.apk)  
[Linux客户端（CLI）](https://github.com/geph-official/gephng-binaries/raw/master/build/geph-client-linux-amd64-v0.18.9)
## 3. 推荐用法（Windows）
下载Windows客户端（CLI），使用时双击运行。  
- 程序默认的SOCKS5代理端口是9909，因此在使用SwitchyOmega插件时应修改代理端口为9909。
# ※ Lightsocks
## 1. 介绍
- 官方没有提供代理服务。Lightsocks的原理参考[这个](https://github.com/gwuhaolin/blog/issues/12)，有[网友](https://github.com/gwuhaolin/blog/issues/12#issuecomment-354531397)指出“这种加密（简易替换加密）很容易收到统计学方法的攻击”，因此不推荐自己搭建代理服务。免费代理服务可以参考[这个](https://gitlab.com/free9999/ipupdate/-/raw/master/lightsocks2/config.ini)。
- 基本用法参考[官方GitHub](https://github.com/gwuhaolin/lightsocks)。
## 2. 下载
**[下载页面](https://github.com/gwuhaolin/lightsocks/releases)**  
[Windows客户端（CLI）](https://github.com/gwuhaolin/lightsocks/releases/download/1.0.14/lightsocks_1.0.14_windows_amd64.tar.gz)  
[Linux客户端（CLI）](https://github.com/gwuhaolin/lightsocks/releases/download/1.0.14/lightsocks_1.0.14_linux_amd64.tar.gz)
## 3. 推荐用法（Windows）
下载Windows客户端（CLI）并解压缩，我们只需要`lightsocks-local.exe`。双击`lightsocks-local.exe`后会闪退。此时生成了一份配置文件`\Users\username\.lightsocks.json`，内容如下所示：  
***
`{`  
`"listen": ":7448",`  
`"remote": "",`  
`"password": ""`  
`}`
***
使用[免费代理服务](https://gitlab.com/free9999/ipupdate/-/raw/master/lightsocks2/config.ini)时将该文件改成：  
***
`{`  
`"listen": "127.0.0.1:7448",`  
`"remote": "67.21.94.231:909",`  
`"password": "GbYoM6menZCnLod3geHy9uQaFlNm+64tJazV4O+I9c+hpCym3VrxE5UD+SfpH2A+7MDoD8KzavQ0ymHSUkXik7qZVf9eRlCJKbVUhisKmzf8kRFn5bSiZFZDFYx6RH6fe04dBJc1cUI4nBfH45qNvBRKfQcYls2vjtcxR1jL2NA7QQ7eu8xJQHRuPEjIw/Mw03ICXYBrf4rG/nA2HE/96iGqDfqC2wu+Blc6Y00yedp1i3jm7ZjWCcUiyblLALIIYgWobKPc5wythdSgb7DwsT89xM4jUXa47mhZ+HNcEMEmGypl2Xy3EutthNEeXwFpJJLfIKVMW6svOb2/j4OU9w=="`  
`}`
***
使用时双击运行`lightsocks-local.exe`。  
- 免费代理服务的SOCKS5代理端口是7448，因此在使用SwitchyOmega插件时应修改代理端口为7448。
# ※ Daze
## 1. 介绍
- 官方没有提供代理服务。免费代理服务可以参考[这个](https://gitlab.com/free9999/ipupdate/-/raw/master/DAZE/daze.bat)。
- 基本用法参考[官方GitHub](https://github.com/mohanson/daze/blob/master/README_CN.md)。
## 2. 下载
**[下载页面](https://github.com/mohanson/daze/releases)**  
[Windows客户端（CLI）](https://github.com/mohanson/daze/releases/download/v1.13/daze_windows_amd64.exe)  
[Linux客户端（CLI）](https://github.com/mohanson/daze/releases/download/v1.13/daze_linux_amd64)
## 3. 推荐用法（Windows）
下载Windows客户端（CLI），在**同路径**新建一个`.bat`文件，如`daze.bat`。使用[免费代理服务](https://gitlab.com/free9999/ipupdate/-/raw/master/DAZE/daze.bat)时输入代码：  
***
`@echo off`  
`.\daze_windows_amd64.exe client -s 216.244.76.220:443 -k dongtaiwang.com -l 127.0.0.1:3080 -dns 1.1.1.1:53`
***
使用时双击运行`daze.bat`。  
- 免费代理服务的SOCKS5代理端口是3080，因此在使用SwitchyOmega插件时应修改代理端口为3080。
# ※ goflyway
## 1. 介绍
- 官方没有提供代理服务。免费代理服务可以参考[这个](https://gitlab.com/free9999/ipupdate/-/raw/master/goflyway/goflyway.bat)。
- 基本用法参考[官方GitHub](https://github.com/coyove/goflyway/wiki/%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B)。
## 2. 下载
**[下载页面](https://github.com/coyove/goflyway/releases)**  
[Windows客户端（CLI）](https://github.com/coyove/goflyway/releases/download/2.0.0rc1/goflyway_windows_amd64.zip)  
[Linux客户端（CLI）](https://github.com/coyove/goflyway/releases/download/2.0.0rc1/goflyway_linux_amd64.tar.gz)
## 3. 推荐用法（Windows）
下载Windows客户端（CLI）并解压缩，在**同路径**新建一个`.bat`文件，如`goflyway.bat`。使用[免费代理服务](https://gitlab.com/free9999/ipupdate/-/raw/master/goflyway/goflyway.bat)时输入代码：  
***
`@echo off`  
`.\goflyway.exe -l="127.0.0.1:8100" -up="cf://tr1.free99999.com:8880" -k="dongtaiwang.com"`
***
使用时双击运行`goflyway.bat`。  
- 免费代理服务的SOCKS5代理端口是8100，因此在使用SwitchyOmega插件时应修改代理端口为8100。