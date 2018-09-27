# ubuntu指令备忘
* 查看所有进程 `ps -aux` (查看包含fpm字符的进程 `ps -aux | grep fpm`)
* 查看指定进程的pid `pidof -x nginx`
* 杀死pid=234的进程 `kill 234` ( 杀死顽固进程`kill -9 233`)