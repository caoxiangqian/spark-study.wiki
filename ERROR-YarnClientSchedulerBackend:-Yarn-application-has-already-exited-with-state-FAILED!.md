参考：[http://dongxicheng.org/mapreduce-nextgen/hadoop-yarn-memory-cpu-scheduling/](http://dongxicheng.org/mapreduce-nextgen/hadoop-yarn-memory-cpu-scheduling/)
### error info
```
17/08/26 22:21:06 ERROR YarnClientSchedulerBackend: Yarn application has already exited with state FAILED!
17/08/26 22:21:24 ERROR SparkContext: Error initializing SparkContext.
```
当spark以yarn方式进行资源调度时，**虚拟机上**经常会出现这个错误，而这个错误一般是出现在spark, hadoop 运行在虚拟机上的时候，因为yarn默认情况下如果资源不够时会杀死提交的任务，如果想在虚拟机上以yarn的方式运行的话，就要对yarn进行配置上的优化，主要是对内存和cpu的优化，也可以只对内存进行优化。

#### ***主要配置yarn.nodemanager.pmem-check-enabled， yarn.nodemanager.vmem-check-enabled这两个属性，全部设为false可以保证一定会申请到资源，而不会杀死任务，亲测有效， 测试环境spark1.6.3, hadoop2.6.5, hive1.2.2。***

### spark与hive整合，在spark-sql中操作hive中的数据，以yarn模式运行成功，之前一直报错
```shell
[hadoop@hadoop1 ~]$ spark-sql --master yarn
17/08/26 22:36:17 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
17/08/26 22:36:18 WARN Connection: BoneCP specified but not present in CLASSPATH (or one of dependencies)
17/08/26 22:36:18 WARN Connection: BoneCP specified but not present in CLASSPATH (or one of dependencies)
17/08/26 22:36:37 WARN ObjectStore: Version information not found in metastore. hive.metastore.schema.verification is not enabled so recording the schema version 1.2.0
17/08/26 22:36:37 WARN ObjectStore: Failed to get database default, returning NoSuchObjectException
SET hive.support.sql11.reserved.keywords=false
17/08/26 22:36:57 WARN Connection: BoneCP specified but not present in CLASSPATH (or one of dependencies)
17/08/26 22:36:57 WARN Connection: BoneCP specified but not present in CLASSPATH (or one of dependencies)
SET spark.sql.hive.version=1.2.1
SET spark.sql.hive.version=1.2.1
spark-sql> show databases;
OK
default
test
Time taken: 2.36 seconds, Fetched 2 row(s)
spark-sql> use test;
OK
Time taken: 0.396 seconds
spark-sql> show tables;
people	false
Time taken: 0.083 seconds, Fetched 1 row(s)
spark-sql> select * from people;
1       Jack    America 44                                                      
2	Aya	Japan	17
3	Avril	Canada	5
4	Jerry	America	44
5	Robin	China	47
6	Mart	America	28
7	Tom	America	22
Time taken: 2.187 seconds, Fetched 7 row(s)
spark-sql> select count(*) addcount, address from people where age > 20 group by address order by addcount;
1       China                                                                   
4	America
Time taken: 7.753 seconds, Fetched 2 row(s)

```

### 在spark-shell中操作hive数据, 通过sqlContext执行sql，之前无法成功初始化sqlContext。
```shell
[hadoop@hadoop1 ~]$ spark-shell --master yarn
17/08/26 23:01:09 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /___/ .__/\_,_/_/ /_/\_\   version 1.6.3
      /_/

Using Scala version 2.10.5 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_131)
Type in expressions to have them evaluated.
Type :help for more information.
Spark context available as sc.
17/08/26 23:01:34 WARN Connection: BoneCP specified but not present in CLASSPATH (or one of dependencies)
17/08/26 23:01:34 WARN Connection: BoneCP specified but not present in CLASSPATH (or one of dependencies)
17/08/26 23:01:53 WARN ObjectStore: Version information not found in metastore. hive.metastore.schema.verification is not enabled so recording the schema version 1.2.0
17/08/26 23:01:53 WARN ObjectStore: Failed to get database default, returning NoSuchObjectException
17/08/26 23:01:57 WARN Connection: BoneCP specified but not present in CLASSPATH (or one of dependencies)
17/08/26 23:01:57 WARN Connection: BoneCP specified but not present in CLASSPATH (or one of dependencies)
SQL context available as sqlContext.

scala> sqlContext.sql("select count(*), address from test.people group by address").show();
+---+-------+                                                                   
|_c0|address|
+---+-------+
|  1| Canada|
|  4|America|
|  1|  China|
|  1|  Japan|
+---+-------+

scala> 

```

### 我的yarn-site.xml配置文件,HADOOP_HOME/etc/hadoop/yarn-site.xml，
```xml
<?xml version="1.0"?>

<configuration>
    <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>
    <property>
        <name>yarn.nodemanager.env-whitelist</name>
        <value>
            JAVA_HOME,HADOOP_COMMON_HOME,HADOOP_HDFS_HOME,HADOOP_CONF_DIR,CLASSPATH_PREPEND_DISTCACHE,HADOOP_YARN_HOME,HADOOP_MAPRED_HOME
        </value>
    </property>

    <property>
        <name>yarn.nodemanager.resource.memory-mb</name>
        <value>4096</value>
        <!--表示该节点上YARN可使用的物理内存总量，默认是8192（MB），注意，如果你的节点内存资源不够8GB，则需要调减小这个值，而YARN不会智能的探测节点的物理内存总量。-->
    </property>
    <property>
        <name>yarn.scheduler.minimum-allocation-mb</name>
        <value>256</value>
        <!--单个任务可申请的最少物理内存量，默认是1024（MB），如果一个任务申请的物理内存量少于该值，则该对应的值改为这个数。-->
    </property>
    <property>
        <name>yarn.scheduler.maximum-allocation-mb</name>
        <value>2048</value>
        <!--单个任务可申请的最多物理内存量，默认是8192（MB）。-->
    </property>
    <property>
        <name>yarn.nodemanager.pmem-check-enabled</name>
        <value>false</value>
        <!--是否启动一个线程检查每个任务正使用的物理内存量，如果任务超出分配值，则直接将其杀掉，默认是true。-->
    </property>
    <property>
        <name>yarn.nodemanager.vmem-check-enabled</name>
        <value>false</value>
        <!--是否启动一个线程检查每个任务正使用的虚拟内存量，如果任务超出分配值，则直接将其杀掉，默认是true。-->
    </property>


    <property>
        <name>yarn.nodemanager.resource.cpu-vcores</name>
        <value>4</value>
    </property>
    <property>
        <name>yarn.scheduler.maximum-allocation-vcores</name>
        <value>4</value>
    </property>

</configuration>

```