### Installation
- Download tar for Cassandra 2.2.4
    - debian: http://www.planetcassandra.org/cassandra/?dlink=http://downloads.datastax.com/community/dsc-cassandra-2.2.4-bin.tar.gz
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