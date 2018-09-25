# 安装出错问题 
* 安装指令 `sudo dpkg -i xxx-x.x.x_xxx.deb`
* 出错点：出现overwrite报错 `trying to overwrite xxxxx which is also in package ABCDEF`
* 原因：问题出在有两个相同的包需要写同一个目录出现了冲突, 所示我们无法安装新的包.
* 解决方案：
 
  方案一，删除提示存在deb包后再安装 `sudo dpkg -P ABCDEF`
 
  方案二，使用强制覆盖命令安装 `dpkg -i --force-overwrite xxx-x.x.x_xxx.deb`