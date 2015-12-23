### Map Reduce Data Flow
![](https://cloud.githubusercontent.com/assets/2145176/11984665/348ac550-a98b-11e5-8bf8-6629ca274400.png)

### Map Reduce Count Example
![](https://cloud.githubusercontent.com/assets/2145176/11984371/a05c4496-a988-11e5-9ca2-2c4a79a51213.png)

### HDFS (Hadoop Distributed File System)
- Optimized for reads, sequential writes and appends
- Optimizes Throughput see: [Latency vs. Throughput](https://github.com/zareensyed/cloud-computing/wiki/Glossary/_edit#latency-vs-throughput)
- Not good for low latency applications 
- Not good for a large number of small files as the "name node" stores filesystem metadata in memory. [2]
- Not good for Multiple writers, arbitrary file modifications
- An HDFS cluster has two types of nodes operating in a master−worker pattern: a namenode (the master) and a number of datanodes (workers). The namenode manages the filesystem namespace. It maintains the filesystem tree and the metadata for all thefiles and directories in the tree. 

### YARN
Apache YARN (Yet Another Resource Negotiator) is Hadoop’s cluster resource management system.

### Notes
1. Use combiner function to reduce disk IO and network traffice (if reduce function is both commutative and associative)
2. HDFS Block Caching can be done to optimize [2]

### References
1. [IDE for writing and debugging Hadoop Jobs](http://stackoverflow.com/questions/15337464/ide-for-writing-and-running-hadoop-jobs)
2. http://www.amazon.com/Hadoop-Definitive-Guide-Tom-White-ebook/dp/B0082FE448
