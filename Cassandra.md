### Cassandra
Cassandra:
-	Cassandra (Masterless) vs. MongoDB (Master-Slave)
-	All nodes are the same (no master slave)
-	Nodes communicate using a Gossip Protocol
-	Data Model
    -	Keyspace (=Database)
    -	Column Families (=Tables)
-	Migration:
    -	http://www.codeproject.com/Articles/279947/Migration-of-Relational-Data-structure-to-Cassandr
    -	Apache SQOOP


### Notes
1. Most Cassandra clusters built in AWS should use ephemeral storage rather than EBS [1].


### References:
1. http://www.datastax.com/dev/blog/what-is-the-story-with-aws-storage
2. Cassandra Course & Certification https://academy.datastax.com/courses/ds101-introduction-cassandra/introduction-relational-overview
3. http://www.datastax.com/wp-content/uploads/2012/08/WP-IntrotoCassandra.pdf
