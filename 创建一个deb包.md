# 通过`dpkg -b debDir debName_1.0.0_i386.deb`命令创建deb包
[参考](https://blog.csdn.net/gatieme/article/details/52829907)
1. 安装dpkg 

2. 如何使用deb包
* 安装前查看deb包文件将要安装的路径 `$ dpkg -c xxx.deb`
* 安装后可查看包 `$ dpkg -L debName`
* 安装deb包 `$ dpkg -i xxx.deb` (加参数 --forcep-all可忽略错误强制安装，不推荐)
* 移除deb包 `$ dpkg -r debName`
* 释放（提取）安装内容到dirName目录中 `$ dpkg -X xxx.deb dirName`
* 释放（提取）控制信息到当前目录下的DEBIAN子目录中 `$ dpkg -e xxx.deb`
3. 制作deb包
3.1. 
```
|——mydeb
     |————usr
           |————lib
                 |——可执行文件（安装后，就在你的/usr/lib生成相应的可执行文件）
           |————share
                 |————icons 
                         |——deb.png(图标文件生成到/usr/share/icons/)
                 |————applications                           
                         |——deb.desktop（桌面文件生成到/usr/share/applications/）
     |————DEBIAN(大写、用来制作打包文件)
            |————control(描述deb包的信息必须的文件)
```