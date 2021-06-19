*软件筛选标准：代码开源、用法傻瓜、效果稳定*
|目录|
|:--|
|[Brook](#-brook)|
|[Lightsocks](#-lightsocks)|
|[Daze](#-daze)|
|[goflyway](#-goflyway)|
# ※ Brook
## 1. 介绍
- 官方没有提供代理服务。自己搭建代理服务参考[这个教程](https://github.com/anonymousuo/How2BreakGFW/wiki/Server)，免费代理服务可以参考[这个](https://gitlab.com/free9999/ipupdate/-/raw/master/brook/brook.bat)。
- 基本用法参考[官方GitHub](https://github.com/txthinking/brook)，更多内容参考[官方Wiki](https://github.com/txthinking/brook/wiki)。官方推出了更加简单易懂的[教程](https://talks.txthinking.com/slides/brook.slide)。
## 2. 下载
[下载页面](https://github.com/txthinking/brook/releases)
## 3. 推荐用法（Windows）
下载Windows客户端（CLI），在**同路径**新建一个`.bat`文件，如`brook.bat`。自建代理服务时可参考[官方说明](https://txthinking.github.io/brook/#/zh-cn/brook-client?id=%e8%bf%90%e8%a1%8c-brook-client)输入代码：
```
.\brook_windows_amd64.exe client --server 1.2.3.4:9999 --password hello --socks5 127.0.0.1:1080
```
- 官方默认使用SOCKS5代理，若需要HTTP(S)代理可以参考[官方说明](https://txthinking.github.io/brook/#/zh-cn/brook-socks5tohttp?id=%e8%bf%90%e8%a1%8c-brook-socks5tohttp)。
---
使用[免费代理服务](https://gitlab.com/free9999/ipupdate/-/raw/master/brook/brook.bat)时输入代码：
```
.\brook_windows_amd64.exe client -l 127.0.0.1:2080 -i 127.0.0.1 -s 149.28.67.65:12345 -p dongtaiwang.com
```
使用时双击运行`brook.bat`。
- 上网软件的SOCKS5代理端口应与Brook的本地监听端口一致，如免费代理服务中端口应为2080（建议修改默认本地监听端口）。  
- 为了使科学上网的体验更加方便，推荐使用浏览器插件[SwitchyOmega](https://github.com/FelisCatus/SwitchyOmega)。Chrome浏览器点击[这个页面](https://chrome.google.com/webstore/detail/proxy-switchyomega/padekgcemlokbadohgkifijomclgjgif?hl=zh-CN)安装，FireFox浏览器点击[这个页面](https://addons.mozilla.org/zh-CN/firefox/addon/switchyomega/)安装。推荐使用[gfwlist](https://raw.githubusercontent.com/gfwlist/gfwlist/master/gfwlist.txt)。
# ※ Lightsocks
## 1. 介绍
- 官方没有提供代理服务。Lightsocks的原理参考[这个](https://github.com/gwuhaolin/blog/issues/12)，有[网友](https://github.com/gwuhaolin/blog/issues/12#issuecomment-354531397)指出“这种加密（简易替换加密）很容易收到统计学方法的攻击”，因此不推荐自己搭建代理服务。免费代理服务可以参考[这个](https://gitlab.com/free9999/ipupdate/-/raw/master/lightsocks2/config.ini)。
- 基本用法参考[官方GitHub](https://github.com/gwuhaolin/lightsocks)。
## 2. 下载
[下载页面](https://github.com/gwuhaolin/lightsocks/releases)
## 3. 推荐用法（Windows）
下载Windows客户端（CLI）并解压缩，我们只需要`lightsocks-local.exe`。双击`lightsocks-local.exe`后会闪退。此时生成了一份配置文件`\Users\username\.lightsocks.json`，内容如下所示：
```
{
"listen": ":7448",
"remote": "",
"password": ""
}
```
使用[免费代理服务](https://gitlab.com/free9999/ipupdate/-/raw/master/lightsocks2/config.ini)时将该文件改成：
```
{
"listen": "127.0.0.1:7448",
"remote": "45.66.156.162:23456",
"password": "HXrZKHDdC8K9LuTGqmeusz7NwLjf1P5r8GOPWcqlZsekCh60sNpvyXvRu+dTjCnirwx4vBk3xL4YT/GxP46iXEfSNM9D9iYTyOWWcVXoLwFo4Ut0oflbXZLjWO+bMGTgMYZ33hWN7Cvt/5GJrMOmgAkc+J36UXkWRbfqnu6VEs58IDOf9Ele/UD18mCZuQ+/95rMNgSr0G4HTlII6QBaukwUfTiEYQ2QDpwCchEi5krLo8WHOTUsaesGOoqX2yH7gxuToC12wT1+TQNqVEJWbDLzstypFwWtmH91i1eFiEQQJUFf1db8p4JIYtNltjxGOyRtcyOBtdeo2JRQKh8nGg=="
}
```
使用时双击运行`lightsocks-local.exe`。  
- 上网软件的SOCKS5代理端口应与Lightsocks的本地监听端口一致，如免费代理服务中端口应为7448。
# ※ Daze
## 1. 介绍
- 官方没有提供代理服务。免费代理服务可以参考[这个](https://gitlab.com/free9999/ipupdate/-/raw/master/DAZE/daze.bat)。
- 基本用法参考[官方GitHub](https://github.com/mohanson/daze/blob/master/README_CN.md)。
## 2. 下载
[下载页面](https://github.com/mohanson/daze/releases)
## 3. 推荐用法（Windows）
下载Windows客户端（CLI），在**同路径**新建一个`.bat`文件，如`daze.bat`。使用[免费代理服务](https://gitlab.com/free9999/ipupdate/-/raw/master/DAZE/daze.bat)时输入代码：
```
.\daze_windows_amd64.exe client -s 64.32.6.246:12345 -k dongtaiwang.com -l 127.0.0.1:3080 -dns 8.8.8.8:53
```
使用时双击运行`daze.bat`。  
- 上网软件的SOCKS5代理端口应与Daze的本地监听端口一致，如免费代理服务中端口应为3080。
# ※ goflyway
## 1. 介绍
- 官方没有提供代理服务。免费代理服务可以参考[这个](https://gitlab.com/free9999/ipupdate/-/raw/master/goflyway/goflyway.bat)。
- 基本用法参考[官方GitHub](https://github.com/coyove/goflyway/wiki/%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B)。
## 2. 下载
[下载页面](https://github.com/coyove/goflyway/releases)
## 3. 推荐用法（Windows）
下载Windows客户端（CLI）并解压缩，在**同路径**新建一个`.bat`文件，如`goflyway.bat`。使用[免费代理服务](https://gitlab.com/free9999/ipupdate/-/raw/master/goflyway/goflyway.bat)时输入代码：  
```
.\goflyway.exe -l="127.0.0.1:8100"  -up="45.32.95.113:12345"  -k="dongtaiwang.com 123abc"
```
使用时双击运行`goflyway.bat`。  
- 上网软件的SOCKS5代理端口应与goflyway的本地监听端口一致，如免费代理服务中端口应为8100。