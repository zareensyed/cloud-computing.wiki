### Docker
Docker is an open-source engine that automates the deployment of applications
into containers. 

### Docker vs. VMs
- Light Weight
    - Uses the same operating system on a machine
    - filesystems can share common files
    - Efficient use of RAM
- Docker is like Java, **WRITE ONCE RUN ANYWHERE**
- Docker is like Git, **Tiny footprint with lightning fast performance**
- **Separation of concerns**: Dev team is concerned with things inside the container whereas Ops team is concerned with things outside the container

![](https://cloud.githubusercontent.com/assets/2145176/12004496/9fdd10be-ab2b-11e5-8149-0e393e35917b.png)
Reference: http://pointful.github.io/docker-intro/#/13

### Hypervisor vs Containers
- Hypervisors virtualize hardware, containers work on top of single operating system
- Hypervisor abstracts an entire device, containers just abstract the operating system kernel
- Can run greater density of containers vs. VMs on hardware

### Docker vs. AWS AMI [2]
- AMI can only be run on Amazon, Docker can run on any linux server
- Using snapshots is one way that companies would prep their deployments prior to Docker. It works, but the process is not as efficient or cost effective.
- Speed: Launching a new Amazon instance is a lot slower than launching a Docker container (Time=$)
- Cost: Extra AWS cost in storing your snapshots.
- Maintainability: Using snapshots for this type of process takes too much time to maintain. Every time you need to make a change, your going to have to launch a new instance, make your changes, then create a new snapshot - When you create a new snapshot, you'll need to update your deployment tools to use the new AMI ID. It's not so bad when it's only one or two, but dozens/hundreds....
- Code creep: It's hard to track the changes you've made to your snapshots. Especially if there is more than one admin making changes over several months/years.

### Docker Containers
- The container has a network, IP address, and a bridge interface to talk to the local host.

### Docker Concepts and Terminology
#### Images
- Docker images are files with docker souce code/ templates with run time environment
- A Docker image is made up of filesystems layered over each other
- Images can be layered on top of each other
- Containers: Containers are launched from images and can contain one or more running processes

![](https://cloud.githubusercontent.com/assets/2145176/12004741/e0ba7652-ab40-11e5-9b3b-61392e9bc3d5.png)

Image: The Docker Filesystem Layers
	
#### Copy on write [1]
When Docker first starts a container, the initial read-write layer is empty. As changes occur, they are applied to this layer; for example, if you want to change a file, then that file will be copied from the read-only layer below into the readwrite layer. The read-only version of the file will still exist but is now hidden underneath the copy.
This pattern is traditionally called "copy on write" and is one of the features that makes Docker so powerful. Each read-only image layer is read-only; this image never changes. When a container is created, Docker builds from the stack of images and then adds the read-write layer on top. That layer, combined with the knowledge of the image layers below it and some configuration data, form the container.

### Docker Installation
- https://docs.docker.com/engine/installation/ubuntulinux/

### References
1. http://www.amazon.com/The-Docker-Book-Containerization-virtualization-ebook/dp/B00LRROTI4
2. https://forums.docker.com/t/how-would-you-differentiate-between-docker-vs-ec2-image/1235
3. http://blog.scottlowe.org/2014/03/11/a-quick-introduction-to-docker/
4. http://pointful.github.io/docker-intro/#/11
5. https://blog.codeship.com/docker-machine-compose-and-swarm-how-they-work-together/
6. List of Docker Resources https://github.com/veggiemonk/awesome-docker