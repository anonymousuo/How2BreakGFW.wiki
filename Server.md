*在Linux服务器安装代理服务*
|目录|
|:--|
|[Brook](#-brook)|
# ※ Brook
## 1. 更改SSH端口
① 运行命令`vim /etc/ssh/sshd_config`。  
② 将`Port 22`改成`Port XXX`（关于vi编辑器的使用方法可以参考[这个页面](https://www.ibm.com/developerworks/cn/linux/l-lpic1-v3-103-8/)）。  
③ 在*命令模式*运行命令`:wq`。  
④ 运行命令`service sshd restart`。
- CentOS可参考[这篇博客](https://www.cnblogs.com/zhoulujun/p/12170309.html)。
## 2. 安装BBR脚本（可选）
参考[这篇博客](https://www.moerats.com/archives/387/)。  
① 运行如下命令：
```
wget -N --no-check-certificate https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh && chmod +x tcp.sh && bash tcp.sh
```
② 在**内核管理**栏位选择一个（删除内核时选择**No**）。  
③ 运行命令`bash tcp.sh`并在**加速管理**栏位选择一个。
- 如果出现“ERROR: The certificate of XXX is not trusted”的问题，则运行命令`apt-get install ca-certificates -y`（参考[这篇文章](https://www.douban.com/note/647781643/)）。
- 更多`wget`命令看[这里](https://www.gnu.org/software/wget/manual/wget.html)。
## 3. 安装Brook
参考[官方用法](https://txthinking.github.io/brook/#/zh-cn/install-cli)运行如下命令：
```
curl -L https://github.com/txthinking/brook/releases/download/v20210401/brook_linux_amd64 -o /usr/bin/brook
chmod +x /usr/bin/brook
nohup brook server --listen :9999 --password hello &
```
官方还推出了基于[nami](https://github.com/txthinking/nami)，[joker](https://github.com/txthinking/joker)和[jinbe](https://github.com/txthinking/jinbe)的教程，更加简便：
```
curl -L https://git.io/getnami | bash && exec -l $SHELL
nami install github.com/txthinking/brook
nami install github.com/txthinking/joker
nami install github.com/txthinking/jinbe
jinbe joker brook server --listen :9999 --password hello
```
---
或安装[Brook服务端安装脚本](https://brook-community.github.io/script/)。
## 4. 更新Brook
```
joker list
joker stop 999
nami upgrade github.com/txthinking/brook
nami upgrade github.com/txthinking/joker
nami upgrade github.com/txthinking/jinbe
nami upgrade github.com/txthinking/nami
jinbe joker brook server --listen :9999 --password hello
reboot
```