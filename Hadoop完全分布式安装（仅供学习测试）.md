### Hadoop完全分布式安装，仅供学习测试

* Hadoop版本：hadoop-2.6.0-cdh5.13.1
http://archive.cloudera.com/cdh5/cdh/5/

* 安装环境，使用 VMVare虚拟三台虚拟机，并安装Java环境：
```
CentOS Linux release 7.4.1708 (Core) 
Linux hadoop1 3.10.0-693.5.2.el7.x86_64 #1 SMP Fri Oct 20 20:32:50 UTC 2017 x86_64 x86_64 x86_64 GNU/Linux
Java(TM) SE Runtime Environment (build 1.7.0_80-b15)
Java HotSpot(TM) 64-Bit Server VM (build 24.80-b11, mixed mode)
```

* Hadoop集群信息：
```
hadoop1: nameNode, dataNode, rosourceManager, nodeManager, jobHistory
hadoop2: dataNode, secondNameNode, nodeManager
hadoop3: dataNode, nodeManager
```

### 准备工作
* 配置NameNode到DataNode的免密码登录
* 配置ResourceManager到NodeMagager的免密码登录
* 配置环境变量，修改用户目录下的.bash_profile文件，在文件最后加入以下内容
```shell
# java
export JAVA_HOME=/home/hadoop/jdk7
export JRE_HOME=$JAVA_HOME/jre
PATH=$PATH:$JAVA_HOME/bin

# hadoop
export HADOOP_HOME=/home/hadoop/hadoop
PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin

export PATH
```

### 修改Hadoop配置文件etc/hadoop

* 修改hadoop-env.sh，指定JAVA_HOME
```shell
export JAVA_HOME=/home/hadoop/jdk7
```
* core-site.xml
```xml
<configuration>
	<property>
		<name>fs.defaultFS</name>
		<value>hdfs://hadoop1:9000</value>
	</property>
	<property>
		<name>hadoop.tmp.dir</name>
		<value>/hadoop.data.base.dir</value>
	</property>
	<property>
		<name>fs.hdfs.impl</name>
		<value>org.apache.hadoop.hdfs.DistributedFileSystem</value>
		<description>The FileSystem for hdfs: uris.</description>
	</property>

</configuration>
```


### 关闭防火墙，不同的系统关闭方式有点区别：
```shell
systemctl stop firewalld
```
### 使用root用户创建Hadoop数据文件夹，修改所有者，在每台机器上执行同样的操作：
```shell
mkdir /hadoop.data.base.dir
chown hadoop:hadoop /hadoop.data.base.dir
```

