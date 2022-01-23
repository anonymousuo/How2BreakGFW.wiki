**更新于2022年1月23日**  
~~*此文档参考[这个链接](https://github.com/Alvin9999/new-pac/wiki)（[备用地址1](https://tr1.freeair888.club/)，[备用地址2](https://hub.fastgit.org/Alvin9999/new-pac/wiki)）。根据作者集成在压缩包内的4种代理工具，这里推荐clash和v2ray。*~~
## 1. WinXray
- [下载地址](https://www.winxray.com/%e4%b8%8b%e8%bd%bd%e4%b8%ad%e5%bf%83)。[官网](https://github.com/TheMRLL/WinXray)有详细使用方法。
- [订阅项目1](https://github.com/freefq/free)：
```
https://raw.fastgit.org/freefq/free/master/v2
```
- [订阅项目2](https://github.com/learnhard-cn/free_proxy_ss)：
```
https://cdn.jsdelivr.net/gh/learnhard-cn/free_proxy_ss@main/clash/config.yaml
https://cdn.jsdelivr.net/gh/learnhard-cn/free_proxy_ss@main/clash/clash.provider.yaml
```
- [订阅项目3](https://github.com/Alvin9999/new-pac/wiki)：
```
https://gitlab.com/free9999/ipupdate/-/raw/master/v2rayN/config.json
https://gitlab.com/free9999/ipupdate/-/raw/master/v2rayN/2/config.json
https://cdn.jsdelivr.net/gh/Alvin9999/PAC@latest/config.json
https://cdn.jsdelivr.net/gh/Alvin9999/PAC@latest/2/config.json
https://gitlab.com/free9999/ipupdate/-/raw/master/clash/config.yaml
https://gitlab.com/free9999/ipupdate/-/raw/master/clash/2/config.yaml
https://gitlab.com/free9999/ipupdate/-/raw/master/clash/3/config.yaml
https://cdn.jsdelivr.net/gh/Alvin9999/pac2@latest/clash/config.yaml
https://cdn.jsdelivr.net/gh/Alvin9999/pac2@latest/clash/2/config.yaml
https://cdn.jsdelivr.net/gh/Alvin9999/pac2@latest/clash/3/config.yaml
```
- [订阅项目4](https://github.com/ThekingMX1998/free-v2ray-code)：
```
https://dllx.tk/GreenFishYYDS
https://dllx.tk/GreenFishYYDS-Clash
```
- [订阅项目5](https://smart.zxcyec.top/)：
```
https://smart.zxcyec.top/ss/sub
https://smart.zxcyec.top/sip002/sub
https://smart.zxcyec.top/ssr/sub
https://smart.zxcyec.top/vmess/sub
https://smart.zxcyec.top/trojan/sub
```
- [订阅项目6](https://proxies.bihai.cf/)：
```
https://proxies.bihai.cf/clash/proxies
https://proxies.bihai.cf/ss/sub
https://proxies.bihai.cf/sip002/sub
https://proxies.bihai.cf/ssr/sub
https://proxies.bihai.cf/vmess/sub
https://proxies.bihai.cf/trojan/sub
```
- [订阅项目7](https://kf03.kingfu.cf/)：
```
https://free.kingfu.cf/ss/sub
https://free.kingfu.cf/sip002/sub
https://free.kingfu.cf/ssr/sub
https://free.kingfu.cf/vmess/sub
https://free.kingfu.cf/trojan/sub
```
- [订阅项目8](https://fq.lonxin.net/)：
```
https://fq.lonxin.net/ss/sub
https://fq.lonxin.net/sip002/sub
https://fq.lonxin.net/ssr/sub
https://fq.lonxin.net/vmess/sub
https://fq.lonxin.net/trojan/sub
```
## 2. clash
- 在[clash官网](https://github.com/Dreamacro/clash/releases)下载`clash-windows-amd64.exe`，在[这个链接](https://github.com/Dreamacro/maxmind-geoip/releases)下载`Country.mmdb`，在[aria2官网](https://github.com/aria2/aria2/releases)下载`aria2c.exe`，通过`update.bat`下载`config.yaml`。`update.bat`内容如下：
```
.\aria2c.exe --out="config.yaml" "https://dllx.tk/GreenFishYYDS-Clash"
```
- 把`clash-windows-amd64.exe`、`config.yaml`、`Country.mmdb`放入同一目录。创建`run.bat`，内容如下：
```
.\clash-windows-amd64.exe -d .
```
- 如果在终端看到有任何节点不好用的，可以在`config.yaml`中删除`proxies`中的相关节点以及`proxy-groups`中的对应内容。
- 通过[这个链接](https://www.youtube.com/c/%E9%98%BF%E4%BC%9F%E7%A7%91%E6%8A%80/videos)也可以找到免费节点配置文件。
## 3. v2ray
- 在[v2ray官网](https://github.com/v2fly/v2ray-core/releases)下载压缩包并解压，在[aria2官网](https://github.com/aria2/aria2/releases)下载`aria2c.exe`，通过`update.bat`下载`config.json`。`update.bat`内容如下：
```
.\aria2c.exe --out="config.json" "https://dllx.tk/GreenFishYYDS"
```
- 把`config.json`放入解压后的文件夹中。创建`run.bat`，内容如下：
```
.\v2ray.exe
```