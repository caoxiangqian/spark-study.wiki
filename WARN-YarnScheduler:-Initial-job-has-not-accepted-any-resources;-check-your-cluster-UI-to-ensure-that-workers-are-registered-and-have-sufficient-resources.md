参考
* [http://www.aboutyun.com/thread-9946-1-1.html](http://www.aboutyun.com/thread-9946-1-1.html)
* [http://blog.csdn.net/caimo/article/details/23614041](http://blog.csdn.net/caimo/article/details/23614041)


#### 在虚拟机中运行，虚拟机的配置过低，进而导致yarn的资源过低，而当spark请求的资源过多时，就会导致spark向yarn申请不到资源，而我的yarn又配置了资源不够时不会杀死任务（可参考[https://github.com/caoxiangqian/spark-study/wiki/ERROR-YarnClientSchedulerBackend:-Yarn-application-has-already-exited-with-state-FAILED!](https://github.com/caoxiangqian/spark-study/wiki/ERROR-YarnClientSchedulerBackend:-Yarn-application-has-already-exited-with-state-FAILED!)）。
#### 所以解决此问题的方法是调低spark申请的资源，在spark-env.sh修改以下三个属性的值，反正我是尽量往小了配，毕竟我只是学习，能跑通就OK
```shell
# - SPARK_EXECUTOR_INSTANCES, Number of executors to start (Default: 2)
export SPARK_EXECUTOR_INSTANCES=1
# - SPARK_EXECUTOR_MEMORY, Memory per Executor (e.g. 1000M, 2G) (Default: 1G)
export SPARK_EXECUTOR_MEMORY=512M
# - SPARK_DRIVER_MEMORY, Memory for Driver (e.g. 1000M, 2G) (Default: 1G)
export SPARK_DRIVER_MEMORY=512M
```