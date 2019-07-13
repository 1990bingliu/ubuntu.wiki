### `ps -aux`及`ps ef`的区别
1. `ps -ef`用于查看全格式的全部进程，`ps aux`也是用于查看进程。其中“ps”是在Linux中是查看进程的命令，“-e ”参数代表显示所有进程，“-f”参数代表全格式。

2. `ps -ef`和`ps -aux`，这两者的输出结果差别不大，但展示风格不同。aux是BSD风格，显示的项目有：USER , PID , %CPU , %MEM , VSZ , RSS , TTY , STAT , START , TIME , COMMAND。而`ps -ef`是System V风格，显示的项目有：UID , PID , PPID , C , STIME , TTY , TIME , CMD。

3. COMMADN列如果过长，aux会截断显示，而ef不会。 

综上，如果想查看进程的CPU占用率和内存占用率，可以使用aux ，如果想查看进程的父进程ID和完整的COMMAND命令，可以使用ef。

```
%CPU             执行命令时候进程占用的CPU
%MEM             执行命令时候进程占用的CPU
VSZ              虚拟内存集         
RSS              常住内存集
TTY              终端号,不是从终端启动的进程则显示为 ?
STAT             状态

          R：runing 运行态 
          S：可中断睡眠态 
          D：不可中断睡眠态
          T：停止态
          Z：僵尸态
          s：表示这个进程是个领导者进程
          +：该进程为前台进程
          l：该进程是多线程进程
          N：低优先级进程
          <:高优先级进程 
          []:表示这个一个内核线程
```

### `top`命令
```
VIRT 进程使用的虚拟内存总量，单位kb。VIRT=SWAP+RES
RES 进程使用的、未被换出的物理内存大小，单位kb。RES=CODE+DATA
SHR 共享内存大小，单位kb
```
虚拟内存是一个假象的内存空间，在程序运行过程中虚拟内存空间中需要被访问的部分会被映射到物理内存空间中。虚拟内存空间大只能表示程序运行过程中可访问的空间比较大，不代表物理内存空间占用也大。


