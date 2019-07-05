# ubuntu指令备忘
* 查看所有进程 `$ ps -aux` (查看包含fpm字符的进程 `ps -aux | grep fpm`)
* 用top监控进程 `$ top -n 1` (只返回一次结果，将结果放到文本中 `$ top -b -n 1 > ./top.txt` 不加-b可能会出现乱码)
* 查看指定进程的pid `$ pidof -x nginx`
* 杀死pid=234的进程 `$ kill 234` ( 杀死顽固进程`kill -9 233`)

* 创建软连接时后，cat 查看软连接 报 `too many levels of symbolic links` 解决办法：创建时需要用绝对路径

* 进入root权限，`$ sudo su` 退出root权限 `$ exit`

# 查看端口号
* 查看所有占用的端口号 `$ netstat -apn`
* 筛选查看网络 `$ netstat -apn | grep <keyword>`
* 指定端口查看 `$ sudo lsof -i:<Port No.>`
