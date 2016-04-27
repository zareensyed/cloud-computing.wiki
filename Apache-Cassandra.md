### Cassandra Background
- Started at Facebook
- Apache Project 2010

### Why Cassandra? [7]
1. Extremely Fault Tolerant
   - Provides **masterless cluster**, there is **no single point of failure**.
   - Users will never know if a server, an entire rack of servers, or even if an entire data center fails.
   - Due to masterless nature, there is **no down time** in performing rolling upgrades or other routine maintenance.
2. Reduced Administrative Overhead
    - Relatively **easy to administer**, compared to other databases the administration costs in time and money are very low.
3. Fast Reads and Extremely Fast Writes (Linearly Scalable)
    - Extremely fast, linearly scalable writes
    - Also provides very fast reads. The key to fast reads is a proper data model.
    - Lastly, Cassandra delivers **linear scalability** which means if you know the write performance on a single server you can easily calculate how many servers to add to your cluster to get the required performance levels.

### Cassandra Highlights
- Distributed Database for very large amounts of structured data
- No Single Point of Failure (No Master Slave architecture)
- Linear Scalability 
- Highly Available
- supports multi-data center replication
- Elastic Scalability (Scale out rather than Scale up)
- Dynamic Flexible schema
- Cassandra is optimized for **excellent throughput on writes.**
- **Consistency Tunable:** You can define consistency levels for individual queries which makes it very powerful (See CAP Theorem, you can tune Cassandra from being "AP" -> to being "AC")

### Cassandra Internals
- Partitioned Row Store database
- Cassandra features a peer-to-peer protocol and uses gossip to maintain and keep in sync a list of nodes that are alive or dead.
- **What makes Cassandra fast?** 
    - **Sequential IO:** Cassandra only appends data and avoids reads before writes which are expensive in distributed modes. The inserts and updates are all appended and the one with the most recent timestamp wins. Sequential IO makes it fast. It works extremely well on SSDs.
    - https://www.quora.com/Why-are-the-writes-of-Cassandra-executed-faster-than-MySQLs
- **How Cassandra reads and writes data?**
    - http://docs.datastax.com/en/cassandra/2.2/cassandra/dml/dmlIntro.html
- Data Model
    -	Keyspace (=Database)
    -	Column Families (=Tables)
- ***Light Weight Transactions***: Check a validation condition before updating, for e.g. to avoid a duplicate insert use: INSERT ... IF NOT EXISTS.
- ***Aggregation Functions:*** Cassandra only supports "Counts" in current version (2.1), others (SUM, MIN, MAX, AVG) will be introduced soon. Some alternatives are available by using counters.
- Paxos Protocol
    - http://www.datastax.com/dev/blog/lightweight-transactions-in-cassandra-2-0

### Cassandra Data Model
![](https://cloud.githubusercontent.com/assets/2145176/12025322/abca5394-ad7b-11e5-8e7e-993c3b61c5f9.png)
![](https://cloud.githubusercontent.com/assets/2145176/12067925/a5574696-afd0-11e5-8fdb-ee2d4913f6a8.png)
![](https://cloud.githubusercontent.com/assets/2145176/12068009/7e110f34-afd2-11e5-9f4a-cbf599788dd9.png)

### Data Modeling Notes
1. Define tables based on your queries and also name them accordingly for e.g. videos_by_title_year to query for videos by their titles and year
2. The primary key may be composed of the ***partition key*** and the ***clustering columns***.
3. The ***partition key*** is hashed and determines the node placement, the ***clustering columns*** define the order within the partition. If there are more than one columns the data is sorted by first column and then the second column and so on.
4. To query a table you must use the ***full partition key*** in the ***WHERE*** clause.
5. Logical Mapping Rules: https://academy.datastax.com/courses/ds220-data-modeling/logical-mapping-rules

#### Clustering columns
1. Define order within the partition for a given partition key. The data is sorted by the clustering column value.
2. Can be used in range queries (as the data is sorted)

### Cassandra Counters
- Cassandra Counters are not completely consistent and can't be used for banking operations: http://datastrophic.io/evaluating-cassandra-2-1-counters-consistency/
- Cassandra Counters are not exact: http://stackoverflow.com/questions/14742221/cassandra-get-incremented-value
- Implementing atomic counters: http://www.slideshare.net/edwardcapriolo/counters-for-realtime-statistics?next_slideshow=1

### Cassandra java driver
- http://grokbase.com/t/cassandra/user/1437qkx0pg/driver-documentation-questions


### Notes
1. Most Cassandra clusters built in AWS should use ephemeral storage rather than EBS [1].

### Debugging
1. Diagnosing Cassandra problems in production 
    - Video: https://www.youtube.com/watch?v=7B_w6YDYSwA&feature=youtu.be
    - Slides: http://www.slideshare.net/planetcassandra/webinar-diagnosing-apache-cassandra-problems-in-production-41763220
2. Monitoring Cassandra https://www.datadoghq.com/blog/how-to-monitor-cassandra-performance-metrics/

### Cassandra vs. Others
- Cassandra (Masterless - completely decentralized) vs. MongoDB (Master-Slave)
- Cassandra values **AP** (Availability & Partition Tolerance) whereas Hbase values **CP** (Consistency & Partition Tolerance)

### Related Concepts
- **Atomicity:** All or nothing. If one part of transaction fails, entire transaction fails.
- **Consistency:** Consistency means that you guarantee that your data will be consistent; none of the constraints you have on related data will ever be violated. In distributed data systems like Cassandra, this usually means that once a writer has written, all readers will see that write.
- **Availability:** Clients can read and write at all times
- **Partition Tolerance:** A system can tolerate a node being disconnected from one or other nodes
- **Isolation:** means that one transaction cannot read data from another transaction that is not yet completed. If two transactions are executing concurrently, each one will see the world as if they were executing sequentially, and if one needs to read data that is written by another, it will have to wait until the other is finished.
- **Durability:** means that once a transaction is complete, it is guaranteed that all of the changes have been recorded to a durable medium (such as a hard disk), and the fact that the transaction has been completed is likewise recorded.

### Cassandra Performance Benchmarks
- http://www.planetcassandra.org/nosql-performance-benchmarks/
- https://www.instaclustr.com/significant-performance-improvements-with-cassandra-2-1/

### References:
1. http://www.datastax.com/dev/blog/what-is-the-story-with-aws-storage
2. Cassandra Course & Certification https://academy.datastax.com/courses/ds101-introduction-cassandra/introduction-relational-overview
3. http://www.datastax.com/wp-content/uploads/2012/08/WP-IntrotoCassandra.pdf
4. http://www.amazon.com/Cassandra-Definitive-Guide-Eben-Hewitt/dp/1449390412
5. Tutorials https://academy.datastax.com/tutorials
6. Advice with Cassandra Drivers https://ahappyknockoutmouse.wordpress.com/2014/11/12/246/
7. http://exponential.io/blog/2015/01/13/5-reasons-why-you-should-use-cassandra/