**更新于2022年5月9日**  
~~*此文档参考[这个链接](https://github.com/Alvin9999/new-pac/wiki)（[备用地址1](https://tr1.freeair888.club/)，[备用地址2](https://hub.fastgit.org/Alvin9999/new-pac/wiki)）。根据作者集成在压缩包内的4种代理工具，这里推荐clash和v2ray。*~~
## 1. clash
- 在[clash官网](https://github.com/Dreamacro/clash/releases)下载`clash-windows-386.exe`，在[这个链接](https://github.com/Dreamacro/maxmind-geoip/releases)下载`Country.mmdb`，在[aria2官网](https://github.com/aria2/aria2/releases)下载`aria2c.exe`，通过`update.bat`下载`config.yaml`。`update.bat`内容如下：
```
.\aria2c.exe --out="config.yaml" "url"
```
- 把`clash-windows-386.exe`、`config.yaml`、`Country.mmdb`放入同一目录。创建`run.bat`，内容如下：
```
.\clash-windows-386.exe -d .
```
- 如果在终端看到有任何节点不好用的，可以在`config.yaml`中删除`proxies`中的相关节点以及`proxy-groups`中的对应内容。
- 通过[链接1](https://www.youtube.com/c/%E9%98%BF%E4%BC%9F%E7%A7%91%E6%8A%80/videos)和[链接2](https://www.youtube.com/channel/UCX0G0TLANlxVDugOTw-hsNw/videos)也可以找到免费节点配置文件。
## 2. v2ray
- 在[v2ray官网](https://github.com/v2fly/v2ray-core/releases)下载压缩包并解压，在[aria2官网](https://github.com/aria2/aria2/releases)下载`aria2c.exe`，通过`update.bat`下载`config.json`。`update.bat`内容如下：
```
.\aria2c.exe --out="config.json" "url"
```
- 把`config.json`放入解压后的文件夹中。创建`run.bat`，内容如下：
```
.\v2ray.exe
```
## 3. WinXray
- [下载地址](https://www.winxray.com/%e4%b8%8b%e8%bd%bd%e4%b8%ad%e5%bf%83)。[官网](https://github.com/TheMRLL/WinXray)有详细使用方法。
- [订阅项目1](https://github.com/learnhard-cn/free_proxy_ss)：
```
https://cdn.jsdelivr.net/gh/learnhard-cn/free_proxy_ss@main/clash/config.yaml
https://cdn.jsdelivr.net/gh/learnhard-cn/free_proxy_ss@main/clash/clash.provider.yaml
```
- [订阅项目2](https://github.com/skywolf627/ProxiesActions)：
```
https://raw.fastgit.org/skywolf627/VmessActions/main/subscribe/vmess.txt
```
- [订阅项目3](https://github.com/freefq/free)：
```
https://raw.fastgit.org/freefq/free/master/v2
```
- [订阅项目4](https://github.com/ThekingMX1998/free-v2ray-code)：
```
https://dllx.tk/GreenFishYYDS
https://dllx.tk/GreenFishYYDS-Clash
```
- [订阅项目5](https://github.com/UmeLabs/node.umelabs.dev)：
```
https://raw.githubusercontent.com/umelabs/node.umelabs.dev/master/Subscribe/v2ray.md
```
- [订阅项目6](https://github.com/TiantianPython/fan_qiang)：
```
https://proxies.bihai.cf/
https://kf03.kingfu.cf/
https://fq.lonxin.net/
https://proxy.leefake.xyz/
```