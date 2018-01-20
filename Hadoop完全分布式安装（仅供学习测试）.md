Hadoop完全分布式安装，仅供学习测试

Hadoop版本：hadoop-2.6.0-cdh5.13.1
http://archive.cloudera.com/cdh5/cdh/5/

安装环境：
```
CentOS Linux release 7.4.1708 (Core) 
Linux hadoop1 3.10.0-693.5.2.el7.x86_64 #1 SMP Fri Oct 20 20:32:50 UTC 2017 x86_64 x86_64 x86_64 GNU/Linux
Java(TM) SE Runtime Environment (build 1.7.0_80-b15)
Java HotSpot(TM) 64-Bit Server VM (build 24.80-b11, mixed mode)
```

Hadoop环境信息：
hadoop1: nameNode, dataNode, rosourceManager, nodeManager
hadoop2: dataNode, secondNameNode, jobHistory, nodeManager
hadoop3: dataNode, nodeManager


配置NameNode到DataNode的免密码登录
配置ResourceManager到NodeMagager的免密码登录

修改配置文件: 仅仅用于学习，所以做最少的配置
hadoop-env.sh: 配置JAVA_HOME

关闭防火墙，不同的系统关闭方式有点区别：
systemctl stop firewalld

使用root用户创建文件夹,修改所有者：
mkdir /hadoop.data.base.dir
chown hadoop:hadoop /hadoop.data.base.dir


