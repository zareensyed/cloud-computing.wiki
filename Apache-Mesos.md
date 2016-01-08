### Apache Mesos (Cluster Manager)
Apache Mesos is an open-source cluster manager that was developed at the University of California, Berkeley. It "provides efficient resource isolation and sharing across distributed applications, or frameworks".The software enables resource sharing in a fine-grained manner, improving cluster utilization, automatic failure recovery
- Mesos uses Zookeper to keep track of masters, for master node election and to store state

### Marathon (Elastically Scale Applications)
Mesos is the foundation of Marathon framework. Marathon is a popular PaaS or container orchestration system scaling to thousands of physical servers. It is fully REST based and allows canary style deploys and deployment topologies. It's written in Scala and is highly available, elastic, and distributed.
- Service Discovery & Load Balancing
- Deployment and Scaling
    - Scale up or Scale Down

#### Marathon References
1. http://www.lordofthejars.com/2015/04/apache-mesos-marathon-and-java-ee.html

### Zookeeper (Coordinating Distributed Services)
ZooKeeper is a centralized service for maintaining configuration information, naming, providing distributed synchronization, and providing group services. All of these kinds of services are used in some form or another by distributed applications. 

### Mesos Installation (CentOS)
- Enable EPEL http://www.cyberciti.biz/faq/installing-rhel-epel-repo-on-centos-redhat-7-x/
- Installation Steps: https://open.mesosphere.com/getting-started/install/
    - Dont forget to start Zookeeper
- Installation Test: http://frankhinek.com/setup-standalone-mesos-on-ubuntu/
#### Issues
- Configure master's ip https://mail-archives.apache.org/mod_mbox/mesos-user/201502.mbox/%3CetPan.54ed7ac0.6a5f7029.41c@murandy.local%3E
- Configure python packages path: http://spartatek.se/meteor_blog/docker/2015/11/23/apache-mesos.html
- "No module named mesos" : Download and install from http://open.mesosphere.com/downloads/mesos/#apache-mesos-0.26.0

#### Unresolved Issues
- ```$mesos ps``` throws exception "from mesos import http cannot import name http", not sure which http is referenced here see http://wilderness.apache.org/channels/?f=mesos/2014-09-15#1410814261

### Mesos Debugging Notes
- Master
    - Look into Mesos log file for master
- Slave
    - Check service status ``` sudo service mesos-slave status ```
    - To kill Mesos Slave to start a fresh new slave in case of errors in the slave
        - remove folder /tmp/mesos/meta/slaves/xxx_id

### References:
1. https://en.wikipedia.org/wiki/Apache_Mesos
2. Comparison of container orchestration frameworks http://stackoverflow.com/questions/29198840/marathon-vs-kubernetes-vs-docker-swarm-on-mesosphere-with-docker-containers