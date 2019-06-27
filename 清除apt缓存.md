
APT 包管理系统会将下载的 DEB 包缓存在 /var/cache/apt/archives 

1. 查看此缓存的大小
```
sudo du -sh /var/cache/apt
```

2. 清除
```
//对于 APT 缓存我们有两种可选方式对其进行清理，其一为只删除过时的软件包：

sudo apt autoclean

//另一种则是清理整个缓存（释放更多的磁盘空间）：

sudo apt clean
```