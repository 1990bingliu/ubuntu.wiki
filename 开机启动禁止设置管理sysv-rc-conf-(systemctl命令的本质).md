## 开机自动启用 禁用服务
```
$ sudo systemctl disable xxx
$ sudo systemctl enable xxx
```

## 安装管理程序sysv-rc-conf
```
sudo apt-get. install sysv-rc-conf
```
### 基本使用方式：
* 信息意思
```
0：停机
1：单用户形式，只root进行维护
2：多用户，不能使用net file system
3：完全多用户
5：图形化
6：重启

```
* x表开机启动有效，可通过空格启用或禁用 （无需要保存立即生效）
* 输入`-/+` 按键 表启动或停止当前进程 （立即生效）

## 原理简介
1. 开启启动服务的基本原理实际是调用 `/etc/int.d/`目录下的bash脚本；
2. 实际上开机启动时是通过`/etc/`目录下的 rc0.d ~ rc6.d 目录中的软连接，来指向`/etc/int.d/`目录下的启动脚本的
```
/etc/rcS.d/ 为首先启动的
/etc/rc.local 通常最后启动
1～6表示Linux的运行级别。ubuntu桌面运行级别是2，可以更改rc2.d里面的脚本，需要运行的，文件名前是S，不想运行的文件名前是K。里面有个readme文件，可参考。
```
3. `$ sysv-rc-conf` 实际是就是管理 上面如的几个目录
4. `$ service` 及 `$ systemctl` 也是调用`/etc/int.d/`目录下的脚本的
