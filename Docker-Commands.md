### Docker Resources
- https://github.com/wsargent/docker-cheat-sheet
- Docker official image packaging https://github.com/docker-library
- http://rominirani.com/2015/07/31/docker-tutorial-series-part-7-data-volumes/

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
- List docker images
    - ``` sudo docker images ```

### Container Related Commands

- Create and Start an interactive container with tty support
    - ```$sudo docker run --name my_container -i -t ubuntu /bin/bash```
- Attach to a running container with shell access
    - ``` sudo docker exec -i -t my_container bash ```
- Container hostname
    - ```X$: hostname```
- View IP address and Ports of the container
    - IP address: ```sudo docker inspect my_container```
    - Ports ```sudo docker ps ```
- View hosts file
    - ```X$: cat /etc/hosts```
- Check container's processes
    - ```X$: ps -aux```
- Creating a daemonized container
    - ```sudo docker run --name daemon_dave -d ubuntu /bin/sh -c "while true; do echo hello world; sleep 1; done"```
    - '-d' flag tells to detach
    - '-c' run certain command
- View Logs of the container
    - ```sudo docker logs my_container```
    - ```sudo docker logs -f my_container``` (-f similar to tail)
- Start, Stop or attach to a container
    - ```$ sudo docker start/stop/attach my_container```
- Inspect a Container
    - ``` sudo docker inspect my_container ```
- Remove container
    - ``` sudo docker rm my_container ```
- Delete All containers
    - ``` docker rm `docker ps -a -q` ```

### Building Image from DockerFile
- Create a project directory for e.g. my_image
- Create a Dockerfile inside it
- Build command   
    - ```$sudo docker build -t="zareensyed/my_image_name" . ```

#### Debug commands

- Debugging image creation
    - Login to the version of the image created and figure out what went wrong, for e.g. install the right library or dependency
    - ``` sudo docker run -t -i 997485f46ec4 /bin/bash ```
- View how image was created
    - ```$ sudo docker history my_image ```
- Find which port is being used by docker on the host system
    - ```$ sudo docker ps -l```

