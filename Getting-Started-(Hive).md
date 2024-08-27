# Installing Hive from a Stable Release
Start by downloading the most recent stable release of Hive from one of the Apache download mirrors (see [Hive Releases](https://hive.apache.org/downloads.html)).

Next you need to unpack the tarball. This will result in the creation of a subdirectory named hive-x.y.z (where x.y.z is the release number):

```
tar -xzvf hive-x.y.z.tar.gz
```

Set the environment variable HIVE_HOME to point to the installation directory:

```
cd hive-x.y.z
export HIVE_HOME={{pwd}}
```

Finally, add $HIVE_HOME/bin to your PATH:
```
export PATH=$HIVE_HOME/bin:$PATH
```

# Running Hive

Hive uses Hadoop, so:
- you must have Hadoop in your path OR
- export HADOOP_HOME=<hadoop-install-dir>

In addition, you must use below HDFS commands to create /tmp and /user/hive/warehouse (aka hive.metastore.warehouse.dir) and set them chmod g+w before you can create a table in Hive.

```
$HADOOP_HOME/bin/hadoop fs -mkdir       /tmp
$HADOOP_HOME/bin/hadoop fs -mkdir       /user/hive/warehouse
$HADOOP_HOME/bin/hadoop fs -chmod g+w   /tmp
$HADOOP_HOME/bin/hadoop fs -chmod g+w   /user/hive/warehouse
```

Running Hive CLI
To use the Hive [command line interface](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+Cli) (CLI) from the shell:
``` 
$HIVE_HOME/bin/hive
```

***

Remember to remove the **log4j-slf4j-impl-2.17.1.jar.backup** and the **guava-19.0.jar.backup** jar files (the guava file must be replaced with guava-27.0-jre.jar) which you can find in Hadoop shared/lib folder.