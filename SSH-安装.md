## ubuntu下安装ssh

1. ssh客户端(openssh-client)，ubuntu16.04默认是自带的，即可正常使用ssh 登录到远程
2. 如远程机无法登录，可能是远程机未安装ssh服务端（默认是不安装ssh服务端的 openssh-server）

*  查看是否运行ssh服务端
```
$ server ssh status //
```
* 查看就否安装ssh服务端
```
$ dpkg -s openssh-server
```

## 安装ssh服务端/客户端
```
$ sudo apt-get install openssh-server
$ sudo apt-get install openssh-client

```