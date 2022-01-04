*此文档参考[这个链接](https://github.com/Alvin9999/new-pac/wiki)（[备用地址1](https://tr1.freeair888.club/)，[备用地址2](https://hub.fastgit.org/Alvin9999/new-pac/wiki)）。*
- 根据作者集成在压缩包内的4种代理工具，这里推荐clash和v2ray。
---
- 首先是clash的使用方法。
- 在[clash官网](https://github.com/Dreamacro/clash/releases)下载软件。
- 把`clash-windows-amd64.exe`、`config.yaml`、`Country.mmdb`放入`clash`目录。
- 创建`run.bat`，内容如下：
```
.\clash-windows-amd64.exe -d .
```
- 定期更新`config.yaml`。[更新地址1](https://gitlab.com/free9999/ipupdate/-/raw/master/clash/config.yaml)，[更新地址2](https://cdn.jsdelivr.net/gh/Alvin9999/pac2@latest/clash/config.yaml)，[更新地址3](https://gitlab.com/free9999/ipupdate/-/raw/master/clash/2/config.yaml)，[更新地址4](https://cdn.jsdelivr.net/gh/Alvin9999/pac2@latest/clash/2/config.yaml)，[更新地址5](https://gitlab.com/free9999/ipupdate/-/raw/master/clash/3/config.yaml)，[更新地址6](https://cdn.jsdelivr.net/gh/Alvin9999/pac2@latest/clash/3/config.yaml)。
- 在[aria2官网](https://github.com/aria2/aria2/releases)下载`aria2c.exe`并放入`update`目录。
- 在`update`目录创建`update.bat`，内容如下：
```
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; rv:68.0) Gecko/20100101 Firefox/68.0" --out="config1.yaml" "https://gitlab.com/free9999/ipupdate/-/raw/master/clash/config.yaml"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; rv:68.0) Gecko/20100101 Firefox/68.0" --out="config2.yaml" "https://cdn.jsdelivr.net/gh/Alvin9999/pac2@latest/clash/config.yaml"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; rv:68.0) Gecko/20100101 Firefox/68.0" --out="config3.yaml" "https://gitlab.com/free9999/ipupdate/-/raw/master/clash/2/config.yaml"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; rv:68.0) Gecko/20100101 Firefox/68.0" --out="config4.yaml" "https://cdn.jsdelivr.net/gh/Alvin9999/pac2@latest/clash/2/config.yaml"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; rv:68.0) Gecko/20100101 Firefox/68.0" --out="config5.yaml" "https://gitlab.com/free9999/ipupdate/-/raw/master/clash/3/config.yaml"
.\aria2c.exe --continue --max-connection-per-server=10 --user-agent="Mozilla/5.0 (Windows NT 10.0; rv:68.0) Gecko/20100101 Firefox/68.0" --out="config6.yaml" "https://cdn.jsdelivr.net/gh/Alvin9999/pac2@latest/clash/3/config.yaml"
```
- 把上述任意一个文件放入`clash`目录并改成`config.yaml`即可。
- 如果在终端看到有任何节点不好用的，可以在`config.yaml`中删除`proxies`中的相关节点以及`proxy-groups`中的对应内容。
---
