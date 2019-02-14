sudo apt-get install gparted。


先”swap off”关闭交换空间，然后删除linux-swap，删除extended。然后选择需要调整的盘执行”Resize/Move”命令，调整到需要的大小，同样留下4GB的空间再新建回extended与linux-swap，完成后点对勾应用更改，Partition节下会恢复原来的分区标识，修改完毕再正常进入系统即可。