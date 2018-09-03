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
3.1. 首先编译好程许，获得可执行文件
3.2. 创建一个文件夹，如`mydeb`文件夹
3.3. 在`mydeb`文件夹中，创建如下结构的的文件及文件夹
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
DEBIAN目录下可用的文件如下
```
这个目录下面的文件很多，不能一一解释。这里列举几个重要的，也是绝大部分软件必须的：
control文件: 声明很多重要的变量，dpkg通过这些变量来管理软件包
copyright文件: 不用说，版权信息，相当重要
changelog文件: 这是一个必需文件，包含软件版本号，修订号，发行版和优先级。
rules文件: 这实际上是另外一个Makefile脚本，用来给dpkg-buildpackage用的.
compat文件: 这个文件留着是有用的
dirs文件：这个文件指出我们需要的但是在缺省情况下不会自动创建的目录
```

3.4. 修改conrol文件
```
//包名
Package: Internet-of-things
//版本
Version: 1.0.0-2017.05.03
//包分类
Section: tuils 
//优先级
Priority: optional
//依赖软件包
Depends:
//建议
Suggests: 
//目标机架构
Architecture: i386
//安装后大小
Installed-Size: 
//维护者
Maintainer: bigmaning<lingshui2008@qq.com>
//原维护者
Original-Maintainer: bigmaning<lingshui2008@qq.com>
//提供
Provides:  
//包描述
Description: 欢迎来到万物智联
//软件主页
Homepage: http://blog.csdn.net/qq_27818541/
```
3.5. 修改deb.desktop文件(如有) 
deb.desktop可以先建立一个txt文本，输入如下内容：
```
[Desktop Entry]
Name=mydeb                                                        #这个是程序名称
Comment=制作deb的工具                                        #注释
Exec=/usr/bin/deb-creator                                     #可执行文件存放的位置
Icon=/usr/share/icons/deb-creator-icon.png          #图标存放的位置
Terminal=false                                                      #是否使用终端
Type=Application                                                  #应用类型
X-Ubuntu-Touch=true                                            #这个暂时我也不知道是什么用的
Categories=Development                                      #分类的位置
Name[zh_CN]=desktop
```
注意：#的内容都要删除，不要有任何注释等不必要的信息，否则有时会出现启动程序错误。
Categories可以取以下值，表示程序的启动快捷方式放在哪个菜单下：应用菜单Application；Network放在互联网（Internet）；办公 Office；图形 Graphics；声音和视频 AudioVideo；系统工具 System；编程 Development；附件 Utility；影音 AudioVideo；游戏 Game；首选项 Settings（GNOME;GTK;Settings;HardwareSettings;）；系统管理 System;Settings;

3.6. 打包成deb包
```
sudo dpkg -b mydeb mydeb_1.0.0_i386.deb
```
（deb包正确的命名规则program-name_version_architeture.deb。所有的值最好与它们在control文件里对应的语句相
同）

3.7 测试安装、卸载
```
sudo dpkg -i mydeb_1.0.0.deb
sudo dpkg -P mydeb
```