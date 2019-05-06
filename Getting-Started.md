## Overview
- [Install Apache ZooKeeper](#install-apache-zookeeper)
- [Install Apache Kafka](#install-apache-kafka)
- [References](#references)

## Install Apache ZooKeeper
### Step 1: Verify Java Installation
Use this command to verify the Java environment
```
java -version
```

### Step 2: Install ZooKeeper
#### Step 2.1: Download ZooKeeper
Use this [**link**](http://zookeeper.apache.org/releases.html) for downloading the latest version of ZooKeeper. 

#### Step 2.2: Extract the tar file
```
tar -zxf zookeeper-3.4.14.tar.gz
cd zookeeper-3.4.14
```

#### Step 2.3: Create a directory for data
Create a directory for storing the snapshot
```
mkdir data
```

#### Step 2.4: Create configuration file
Create **zoo.cfg** under the **conf** directory:
```
nano conf/zoo.cfg
```
Set the content of **zoo.cfg**:
```
tickTime = 2000
dataDir = /Users/wuyichen/zookeeper-3.4.14/data     (Change this path for your case, see Step 2.3)
clientPort = 2181
initLimit = 5
syncLimit = 2
```

#### Step 2.5: Start ZooKeeper server
```
sh bin/zkServer.sh start
```
After executing this command, you should see the following message:
```
ZooKeeper JMX enabled by default
Using config: /Users/wuyichen/zookeeper-3.4.14/bin/../conf/zoo.cfg
-n Starting zookeeper ... 
STARTED
```

#### Other useful command
- Start ZooKeeper client: `sh bin/zkCli.sh`
- Stop ZooKeeper server: `sh bin/zkServer.sh stop`
- Check ZooKeeper server status: `sh bin/zkServer.sh status`

---

## Install Apache Kafka


## References
- [Zookeeper Installation](https://www.tutorialspoint.com/zookeeper/zookeeper_installation.htm)
- [Apache ZooKeeper - Command Line Utilities: "zkCli"](http://www.mtitek.com/tutorials/zookeeper/zkCli.php)
- [Apache Kafka - Installation Steps](https://www.tutorialspoint.com/apache_kafka/apache_kafka_installation_steps.htm)
- [Quickstart - Apache Kafka](https://kafka.apache.org/quickstart)