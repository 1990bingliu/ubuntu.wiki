```
#! /bin/bash

basePath="/home/gitlab-runner/java_test"
jar_folder="$basePath/jar_server"
bin_folder="$basePath/bin"
log_folder="$basePath/log"
pid_folder="$basePath/pid"

echo ${basePath}

if [ "_$1" == "_start" ];then
	echo "================================"
	echo "run all jar"
	ls ${jar_folder} | while read line
	do
	  echo "running ${line}"
	  nohup java -jar ${jar_folder}/${line}  > ${log_folder}/${line}.log 2>&1 &
	  echo "$!" > ${pid_folder}/${line}.ipd
	done
	echo "================================"
elif [ "_$1" == "_stop" ];then
	echo "================================"
	echo "stop all jar"
	ls ${pid_folder} | while read line
	do
	  echo "kill ${line}"
	  kill `cat ${pid_folder}/${line}`
	  rm ${pid_folder}/${line}
	done
	echo "================================"
else
	echo "Please make sure the position variable is start or stop."
fi
```

分析
shell 内置参数 $!
上面脚本中$$和$!是内置。 
$$表示的是当前进程id 
$!表示的是上一个后台进程
所以echo "$!"这句一定要放到启动kibana命令的后面。echo "$!" > pid就是将上一个后台进程ID也就是进程id重定向到pid中。 
