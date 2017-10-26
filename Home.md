Welcome to the scripts wiki!
## The problems in developmet process:
1. elasticsearch version 5.6.3, when start elasticsearch use command `$ES_HOME/bin/elasticsearch`, then we maybe get the exception:
```java
  [WARN ][o.e.b.ElasticsearchUncaughtExceptionHandler: nodename] uncaught exception in thread [main]:
  org.elastic.search.bootstrap.StartupException: org.elasticsearch.bootstrap.BootstrapException: java.util.zip.ZipException: error in opening zip file
  at org.elasticsearch.bootstrap.Elasticsearch.init(Elasticsearch.java: 136]~[elasticsearch-5.6.3.jar:5.6.3]
  ...
  Caused by: java.util.zip.ZipException: error in opening zip file
          at java.util.zip.ZipFire.open(Nativa Method) ~[?:1.8.0_121]
          at java.util.zip.ZipFile.<init>(ZipFile.java.219
```
Sometimes, this is because of the tar file of elasticsearch directory is made by MacOS, then some temporary files like `._elasticsearch-2.4.1.jar`. You should delete these files using the following command:
```shell
  find $ES_HOME -type f -name "._*" -exec rm -f {} \;
```

2. When use the `repository-hdfs` plugin, we may get some permissions exception. Then we should add the following line in $ES_HOME/conf/jvm.properties
```shell
-Djava.security.policy=file://${ES_HOME}/plugins/repository-hdfs/plugin-security.policy
```
