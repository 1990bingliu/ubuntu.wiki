# 修改虚拟机文件
```
# 打开cmd命令，找到虚拟机文件的目录(virtualbox中，管理>全局设置> 查看虚拟电脑默认路径)
VBoxManage modifyhd "C:\Users\yuxin\VirtualBox VMs\Dalvik\Dalvik.vdi" –resize 40960
# 注意resize 后面跟的单位为MB
```

# 进入ubuntu虚拟机 安装gparted
```
sudo apt-get install gparted。
```

# 修改硬盘分区
```
先”swap off”关闭交换空间，然后删除linux-swap，删除extended。然后选择需要调整的盘执行”Resize/Move”命令，
调整到需要的大小，同样留下4GB的空间再新建回extended与linux-swap，完成后点对勾应用更改，Partition节下会恢复原来的分区标识，
修改完毕再正常进入系统即可。
```
