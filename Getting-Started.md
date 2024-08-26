## Initial configuration
In case you have not done it yet run the following command to update Ubuntu packages and dependencies.

```
sudo apt-upgrade && sudo apt-install
```

## Install Java 8
Hadoop and Hive require Java 8 to compile therefore our next step is to make sure that we have installing by running 

```
sudo apt-install java-8
```

## Install Hadoop on WSL2
To follow this project/tutorial we suggest you go ahead and download the version of Hadoop and Hive available in the repository
To extract the .tar archive go ahead and run the following command

```
tar -xzf hadoop-3.2.1.tar.gz
```

_note_: you can decide to install Hadoop on opt or home... since this is not a production ready setup it does not matter too much!

## Configure Hadoop 3.2.1
Hadoop 3.2.1 is a quite hold version of Hadoop, and is common knowledge that is affected by certain vulnerabilities so we do not recommend to execute any production workload with this infrastructure. 

First we need to install the following programs.

```
$ sudo apt-get install ssh
$ sudo apt-get install pdsh
```

cd into your Hadoop installation repository and let's start the pseudo-distributed operations configuration of our local cluster.

Locate the etc/hadoop/hdfs-site.xml file and update the configurations properties:

```
<configuration>
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://localhost:9000</value>
    </property>
</configuration>
```

Now locate the etc/hadoop/hdfs-site.xml file and update the configurations properties as follow;

```
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>1</value>
    </property>
</configuration>
```

## Configure passphrase-less SSH access to localhost
Hadoop needs to be able to SSH into the node that is hosting the cluster, in this case our WSL2 running on our local machine.
To make sure that Hadoop can perform the necessary actions run the following command:

```
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 0600 ~/.ssh/authorized_keys
```

Once you generated the key run the following command to uninstall and reinstall openssh-server
```
sudo apt remove openssh-server
sudo apt install openssh-server
sudo service ssh start
sudo service ssh status

```

## Final configuration before we can use Hadoop 3.2.1

1. Format the filesystem running:

```
bin/hdfs namenode -format
```
2. Start NameNode daemon and DataNode daemon:

```
sbin/start-dfs.sh
```

3. Browse the web interface for the NameNode; by default it is available at:

`NameNode - http://localhost:9870/`

4. Test creating a user directory by running the following command:

```
bin/hdfs dfs -mkdir /user
```

5. When you’re done, stop the daemons with:
```
sbin/stop-dfs.sh
```