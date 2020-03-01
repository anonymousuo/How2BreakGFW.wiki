*在Linux服务器安装Brook*
# 1. 更改SSH端口
① 运行命令`vi /etc/ssh/sshd_config`  
② 将`Port 22`改成`Port XXX`（关于vi编辑器的使用方法可以参考[这个页面](https://www.ibm.com/developerworks/cn/linux/l-lpic1-v3-103-8/)）  
③ 在*命令模式*运行命令`:wq`  
④ 运行命令`service sshd restart`
# 2. 安装BBR魔改脚本
参考[这篇博客](https://www.moerats.com/archives/523/)  
① 运行如下命令：
***
`wget -N --no-check-certificate https://raw.githubusercontent.com/iiiiiii1/tcp_nanqinlang-test/master/tcp_nanqinlang-test.sh && chmod +x tcp_nanqinlang-test.sh && bash tcp_nanqinlang-test.sh`
***
② 选择**1**，删除内核时选择**No**，运行命令`reboot`  
③ 运行命令`bash tcp_nanqinlang-test.sh`并选择**2**
- Tips：如果出现“ERROR: The certificate of XXX is not trusted”的问题，则运行命令`apt-get install ca-certificates -y`（参考[这篇文章](https://www.douban.com/note/647781643/)）
# 3. 安装Brook
参考[官方用法](https://github.com/txthinking/brook/wiki/How-to-run-Brook-Server)运行如下命令：
***
`wget -N --no-check-certificate https://github.com/txthinking/brook/releases/download/vxxx/brook && chmod +x brook && nohup ./brook server -l :port -p password &`
***
或安装ToyoDAdoubi的[一键脚本](https://github.com/ToyoDAdoubi/doubi#brooksh)：
***
`wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubi/doubi/master/brook.sh && chmod +x brook.sh && bash brook.sh`
***