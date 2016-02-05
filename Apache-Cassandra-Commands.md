### Installation
- Pre-requisite: Java 7 or 8

#### Install Java on Ubuntu
```
sudo add-apt-repository ppa:webupd8team/java -y
sudo apt-get update
sudo apt-get install oracle-java8-installer
sudo apt-get install oracle-java8-set-default # set paths
java -version
```
#### Install Java CentOS
```
sudo wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/jdk/8u66-b17/jdk-8u66-linux-x64.rpm"
sudo rpm -ivh jdk-8u66-linux-x64.rpm
java -version
```
- Download tar for Cassandra 2.2.4
    - http://apache.claz.org/cassandra/2.2.4/apache-cassandra-2.2.4-bin.tar.gz
```
wget http://apache.claz.org/cassandra/2.2.4/apache-cassandra-2.2.4-bin.tar.gz
gzip -d apache-cassandra-2.2.4-bin.tar.gz
tar -xvf apache-cassandra-2.2.4-bin.tar

rm apache-cassandra-2.2.4-bin.tar
```
#### Change Paths (Optional)
- If you've installed Cassandra with a deb or rpm package, the directories that Cassandra will use should already be created an have the correct permissions. Otherwise, you might want to check the following config settings from conf/cassandra.yaml: data_file_directories (/var/lib/cassandra/data), commitlog_directory (/var/lib/cassandra/commitlog), and saved_caches_directory (/var/lib/cassandra/saved_caches). Make sure these directories exist and can be written to.
By default, Cassandra will write its logs in /var/log/cassandra/. Make sure this directory exists and is writeable, or change this line in conf/log4j-server.properies:
- Setup log directories http://wiki.apache.org/cassandra/GettingStarted
- Start Cassandra ```$./CASSANDRA_HOME/bin/cassandra ```
- Stop Cassandra using kill
- To do a fresh restart of Cassandra delete everything in the data directory

#### Configurations
- Set Cassandra.yaml properties
    - set seed: (IP of one or more seed nodes, it could also be the same node if it's the first in the cluster)
    - listen_address: (IP address of the host node, dont use localhost)
    - start_rpc : true
    - rpc_address : set to ip of the curr machine if you want to enable remote access

#### Set CASSANDRA_HOME
```
echo 'export CASSANDRA_HOME=~/cassandra/apache-cassandra-2.2.4' >> ~/.bashrc 
echo 'export PATH=$PATH:$CASSANDRA_HOME/bin:$CASSANDRA_HOME/tools/bin' >> ~/.bashrc
source ~/.bashrc
```
#### Test Installation
- run ```nodetool status ```
- It should give you output like below
```
Datacenter: datacenter1
=======================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address      Load       Tokens       Owns    Host ID                               Rack
UN  x.x.x.x  4.11 GB    256          ?       40f554c6-d3ef-4a7c-87a9-28e35335eebe  rack1
UN  x.x.x.x  4.08 GB    256          ?       90984c16-3d1c-41fb-8a02-57bbaab95586  rack1

```

### Run a Stress Test
- ```cassandra-stress user profile=cass_stress.yaml ops\(testq=1\) -node xx.xx.xx.xx ```

### Stress Test References
- http://www.datastax.com/dev/blog/improved-cassandra-2-1-stress-tool-benchmark-any-schema
- https://docs.datastax.com/en/cassandra/2.0/cassandra/tools/toolsCStressOptions_r.html
- http://stackoverflow.com/questions/25858368/apache-cassandra-how-to-stress-io
- http://techblog.netflix.com/2012/07/benchmarking-high-performance-io-with.html
- http://techblog.netflix.com/2011/11/benchmarking-cassandra-scalability-on.html
- yaml file and command line parameters example https://gist.github.com/tjake/fb166a659e8fe4c8d4a3

### Useful Commands
- Start/Stop/Status of Cassandra service
    - ```sudo service cassandra start|stop|status```
- Node status
    - ```nodetool status```
- Kill all Cassandra processes
    - ``` pkill -f cassandra ```

### CQL
- http://docs.datastax.com/en/cql/3.3/cql/cql_using/useAboutCQL.html
- WHERE clause restrictions: http://www.datastax.com/dev/blog/a-deep-look-to-the-cql-where-clause
- Asynchronous Queries in Cassandra http://www.datastax.com/dev/blog/java-driver-async-queries
- How to use "IN" queries in Cassandra http://stackoverflow.com/questions/26354732/is-it-possible-to-use-complex-boolean-logic-in-a-cql-query
- http://mechanics.flite.com/blog/2014/01/08/the-in-operator-in-cassandra-cql/
- Scanning through all partitions in the table 
    - http://www.myhowto.org/bigdata/2013/11/04/scanning-the-entire-cassandra-column-family-with-cql/
    - http://stackoverflow.com/questions/29836965/issue-in-full-table-scan-in-cassandra
- Selecting based on a non-key column (use Allow Filtering)
    - http://www.datastax.com/dev/blog/allow-filtering-explained-2
- Updating multiple tables in a transaction is an issue http://qnalist.com/questions/5930982/writing-to-multiple-tables
- Update rows without using full primary key http://stackoverflow.com/questions/30168264/using-secondary-indexes-to-update-rows-in-cassandra-2-1

### Implementing Distributed Functionality
- Fully Consistent counting using light weight transactions          - https://github.com/eigengo/opensourcejournal/blob/master/2014.1/cassandra-transactions/lightweight-transactions.md
- Leader Election
    - http://www.datastax.com/dev/blog/consensus-on-cassandra

### Notes about keys
- UPDATE/INSERT/UPSERT requires full primary key (partition key and clustering columns)
- DELETE requires only partition key
- SELECT requires only partition key


### Cassandra Java Driver
- http://www.datastax.com/dev/blog/java-driver-async-queries

### Data Import
- Convert id's to uuids http://stackoverflow.com/questions/17226981/how-to-migrate-complex-rails-database-to-use-uuid-primary-keys-postgresql