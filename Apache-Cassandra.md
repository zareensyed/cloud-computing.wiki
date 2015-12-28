### Cassandra History
- Started at Facebook
- Apache Project 2010

### Cassandra 
Cassandra:
-	Cassandra (Masterless - completely decentralized) vs. MongoDB (Master-Slave)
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
4. http://www.amazon.com/Cassandra-Definitive-Guide-Eben-Hewitt/dp/1449390412