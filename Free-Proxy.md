**更新于2022年1月11日**  
~~*此文档参考[这个链接](https://github.com/Alvin9999/new-pac/wiki)（[备用地址1](https://tr1.freeair888.club/)，[备用地址2](https://hub.fastgit.org/Alvin9999/new-pac/wiki)）。根据作者集成在压缩包内的4种代理工具，这里推荐clash和v2ray。*~~

---
1. WinXray
- [下载地址](https://www.winxray.com/%e4%b8%8b%e8%bd%bd%e4%b8%ad%e5%bf%83)。[官网](https://github.com/TheMRLL/WinXray)有详细使用方法。
- 订阅链接如下：
```
https://cdn.jsdelivr.net/gh/freefq/free@master/v2
https://api.buliang0.cf/easyclash
https://dllx.tk/GreenFishYYDS
https://dllx.tk/GreenFishYYDS-Clash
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
---
1. clash
- 在[clash官网](https://github.com/Dreamacro/clash/releases)（[镜像](https://hub.gothub.ga/Dreamacro/clash/releases)）下载`clash-windows-amd64.exe`，在[这个链接](https://github.com/Dreamacro/maxmind-geoip/releases)（[镜像](https://hub.gothub.ga/Dreamacro/maxmind-geoip/releases)）下载`Country.mmdb`，在[aria2官网](https://github.com/aria2/aria2/releases)（[镜像](https://hub.gothub.ga/aria2/aria2/releases)）下载`aria2c.exe`，通过`update.bat`下载`config.yaml`。`update.bat`内容如下：
```
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:95.0) Gecko/20100101 Firefox/95.0" --out="GreenFishYYDS.yaml" "https://dllx.tk/GreenFishYYDS-Clash"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:95.0) Gecko/20100101 Firefox/95.0" --out="GreenFishStream.yaml" "https://dllx.tk/GreenFishStream-Clash"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:95.0) Gecko/20100101 Firefox/95.0" --out="GreenFishTemporary.yaml" "https://dllx.tk/GreenFishTemp-Clash"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:95.0) Gecko/20100101 Firefox/95.0" --out="config1.yaml" "https://gitlab.com/free9999/ipupdate/-/raw/master/clash/config.yaml"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:95.0) Gecko/20100101 Firefox/95.0" --out="config2.yaml" "https://cdn.jsdelivr.net/gh/Alvin9999/pac2@latest/clash/config.yaml"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:95.0) Gecko/20100101 Firefox/95.0" --out="config3.yaml" "https://gitlab.com/free9999/ipupdate/-/raw/master/clash/2/config.yaml"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:95.0) Gecko/20100101 Firefox/95.0" --out="config4.yaml" "https://cdn.jsdelivr.net/gh/Alvin9999/pac2@latest/clash/2/config.yaml"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:95.0) Gecko/20100101 Firefox/95.0" --out="config5.yaml" "https://gitlab.com/free9999/ipupdate/-/raw/master/clash/3/config.yaml"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:95.0) Gecko/20100101 Firefox/95.0" --out="config6.yaml" "https://cdn.jsdelivr.net/gh/Alvin9999/pac2@latest/clash/3/config.yaml"
```
- 把`clash-windows-amd64.exe`、`config.yaml`、`Country.mmdb`放入同一目录。创建`run.bat`，内容如下：
```
.\clash-windows-amd64.exe -d .
```
- 如果在终端看到有任何节点不好用的，可以在`config.yaml`中删除`proxies`中的相关节点以及`proxy-groups`中的对应内容。
- 通过[这个链接](https://www.youtube.com/c/%E9%98%BF%E4%BC%9F%E7%A7%91%E6%8A%80/videos)也可以找到免费节点配置文件。
---
2. v2ray
- 在[v2ray官网](https://github.com/v2fly/v2ray-core/releases)（[镜像](https://hub.gothub.ga/v2fly/v2ray-core/releases)）下载压缩包并解压，在[aria2官网](https://github.com/aria2/aria2/releases)（[镜像](https://hub.gothub.ga/aria2/aria2/releases)）下载`aria2c.exe`，通过`update.bat`下载`config.json`。`update.bat`内容如下：
```
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:95.0) Gecko/20100101 Firefox/95.0" --out="config1.json" "https://gitlab.com/free9999/ipupdate/-/raw/master/v2rayN/config.json"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:95.0) Gecko/20100101 Firefox/95.0" --out="config2.json" "https://cdn.jsdelivr.net/gh/Alvin9999/PAC@latest/config.json"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:95.0) Gecko/20100101 Firefox/95.0" --out="config3.json" "https://gitlab.com/free9999/ipupdate/-/raw/master/v2rayN/2/config.json"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:95.0) Gecko/20100101 Firefox/95.0" --out="config4.json" "https://cdn.jsdelivr.net/gh/Alvin9999/PAC@latest/2/config.json"
```
- 把`config.json`放入解压后的文件夹中。创建`run.bat`，内容如下：
```
.\v2ray.exe
```