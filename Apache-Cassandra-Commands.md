### Installation
- Download tar for Cassandra 2.2.4
    - http://apache.claz.org/cassandra/2.2.4/apache-cassandra-2.2.4-bin.tar.gz
```
wget http://apache.claz.org/cassandra/2.2.4/apache-cassandra-2.2.4-bin.tar.gz
```
- Setup log directories http://wiki.apache.org/cassandra/GettingStarted
- Start Cassandra ```$./CASSANDRA_HOME/bin/cassandra ```
- Stop Cassandra using kill

### Useful Commands
- Start/Stop/Status of Cassandra service
    - ```sudo service cassandra start|stop|status```
- Node status
    - ```nodetool status```

### CQLSH
- http://docs.datastax.com/en/cql/3.3/cql/cql_using/useAboutCQL.html