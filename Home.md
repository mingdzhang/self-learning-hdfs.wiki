Welcome to the self-learning-hdfs wiki!

HDFS version: 2.10.1

DataNode

> Datanode Information界面DataNode Http Address显示localhost？如果使用域名？

编辑`hdfs-site.xml`
```xml
<property>
    <name>dfs.datanode.hostname</name>
    <value>域名</value>
</property>
```

***

> 本地程序如何连接远端(公有云)HDFS?

使用域名访问HDFS
1. 本地编辑`/etc/hosts`配置HDFS域名ip对应关系
2. 云端hdfs-site.xml添加
```xml
<property>
    <name>dfs.datanode.use.datanode.hostname</name>
    <value>true</value>
</property>
```
3. 本地hdfs-site.xml添加
```xml
<property>
    <name>dfs.client.use.datanode.hostname</name>
    <value>true</value>
</property>
```