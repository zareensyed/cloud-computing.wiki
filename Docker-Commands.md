### General Commands:
- Start Docker Service
    - ```sudo service docker start```
- Verify Docker is installed correctly
    - ```sudo docker run hello-world```
- Check status of docker
    - ``` sudo docker status ```
- Docker Information, basic configuration
    - ```sudo docker info```
- List all commands available
    - ```$ docker help ```
- Find docker run flags
    - ```$ docker run help ```
- Get List of all Containers (Stopped/Running)
    - ```$ sudo docker ps -a```

### Container Related Commands

- Create an interactive container with tty support
    - ```$sudo docker run --name my_container -i -t ubuntu /bin/bash```
- Container hostname
    - ```X$: hostname```
- View hosts file
    - ```X$: cat /etc/hosts```
- Check container's processes
    - ```X$: ps -aux```
- Start, Stop or attach to a container
    - ```$ sudo docker start/stop/attach my_container```
- Inspect a Container
    - ``` sudo docker inspect my_container ```
- Remove container
    - ``` sudo docker rm my_container ```