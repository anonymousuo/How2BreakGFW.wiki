*Debian8服务器端的设置*
# 1. 更改SSH端口
1. 运行命令`vi /etc/ssh/sshd_config`
2. 将`Port 22`改成`Port XXX`（关于vi编辑器的使用方法可以参考[这个页面](https://www.ibm.com/developerworks/cn/linux/l-lpic1-v3-103-8/)）
3. 在*命令模式*运行命令`:wq`
4. 运行命令`service sshd restart`
# 2. 安装TCP-BBR
参考[这篇博客](https://www.moerats.com/archives/523/)
1. 运行命令`wget  -N --no-check-certificate https://raw.githubusercontent.com/iiiiiii1/tcp_nanqinlang-test/master/tcp_nanqinlang-test.sh && chmod +x tcp_nanqinlang-test.sh && bash tcp_nanqinlang-test.sh`
2. 选择**1**，删除内核时选择**No**，运行命令`reboot`
3. 运行命令`bash tcp_nanqinlang-test.sh`并选择**2**
* Tips:如果出现“ERROR: The certificate of XXX is not trusted”的问题，则运行命令`apt-get install ca-certificates -y`（参考[这篇文章](https://www.douban.com/note/647781643/)）
# 3. 安装脚本
1. 若使用Brook，则运行命令`wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubiBackup/doubi/master/brook.sh && chmod +x brook.sh && bash brook.sh`
2. 若使用SSR，则运行命令`wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubiBackup/doubi/master/ssrmu.sh && chmod +x ssrmu.sh && bash ssrmu.sh`
