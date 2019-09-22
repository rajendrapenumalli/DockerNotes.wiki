### Docker Hub 
* Register : https://hub.docker.com/

| Command  | Description |
| ------------- | ------------- |
|docker search searchterm|Search Docker Hub for images.|
|docker pull user/image	| Downloads an image from Docker Hub.|
|docker login	| Authenticate to Docker Hub (or other Docker registry).|
|docker logout	| Logs out from Docker registry |
|docker push user/image	|Uploads an image to Docker Hub. You must be authenticated to run this command.|

### Docker Images

| Command  | Description |
| ------------- | ------------- |
|docker images|Lists all images on the local machine.|
|docker history user/image|Lists the history of an image|
|docker run -it user/image| Runs an image, creating a container and changing the terminal to the terminal within the container. |
|docker run -p $HOSTPORT:$CONTAINERPORT -d user/image | Run an image in detached mode with port forwarding.|
|docker commit user/image	| Save a container as an image.
|docker save user/image	|Save an image to a tar archive.
|docker build -t sampleuser/ubuntu . |	Builds a Docker image from a Dockerfile in the current directory.|
|docker load |	Loads an image from file.|


### Docker Containers

| Command  | Description |
| ------------- | ------------- |
| docker ps  | List all running containers.  |
| docker ps -a  | List all container instances, with their ID and status.  |
| docker logs [container name or ID]  | Displays the logs from a running container.  |
|docker port [container name or ID]| Displays the exposed port of a running container.|
|docker diff [container name or ID]|Lists the changes made to a container.|
|docker attach [container name or ID] |	Changes the command prompt from the host to a running container.|
|docker start [container name or ID]	| Start a container.|
|docker stop [container name or ID]	| Stop a container. |
|docker rm -f [container name or ID]	| Delete a container.|
|docker exec [container name or ID] shell command |	Executes a command within a running container.|
|docker inspect |looks at all the info on a container (including IP address).|
|docker top |shows running processes in container.|

### Docker volumes

|
### Docker system



##############################################################################
# DOCKER
##############################################################################


* docker build -t friendlyname .              # Create image using this directory's Dockerfile
* docker run -p 4000:80 friendlyname          # Run "friendlyname" mapping port 4000 to 80
* docker run -d -p 4000:80 friendlyname       # Same thing, but in detached mode
* docker exec -it [container-id] bash         # Enter a running container
* docker ps                                   # See a list of all running containers
* docker stop <hash>                          # Gracefully stop the specified container
* docker ps -a                                # See a list of all containers, even the ones not running
* docker kill <hash>                          # Force shutdown of the specified container
* docker rm <hash>                            # Remove the specified container from this machine
* docker rm $(docker ps -a -q)                # Remove all containers from this machine
* docker images -a                            # Show all images on this machine
* docker rmi <imagename>                      # Remove the specified image from this machine
* docker rmi $(docker images -q)              # Remove all images from this machine
* docker login                                # Log in this CLI session using your Docker credentials
* docker tag <image> username/repository:tag  # Tag <image> for upload to registry
* docker push username/repository:tag         # Upload tagged image to registry
* docker run username/repository:tag          # Run image from a registry
* docker system prune                         # Remove all unused containers, networks, images (both dangling and unreferenced), and optionally, volumes. (Docker 17.06.1-ce and superior)
* docker system prune -a                      # Remove all unused containers, networks, images not just dangling ones (Docker 17.06.1-ce and superior)
* docker volume prune                         # Remove all unused local volumes
* docker network prune                        # Remove all unused networks


##############################################################################
# DOCKER COMPOSE
##############################################################################


* docker-compose up                               # Create and start containers
* docker-compose up -d                            # Create and start containers in detached mode
* docker-compose down                             # Stop and remove containers, networks, images, and volumes
* docker-compose logs                             # View output from containers
* docker-compose restart                          # Restart all service
* docker-compose pull                             # Pull all image service 
* docker-compose build                            # Build all image service
* docker-compose config                           # Validate and view the Compose file
* docker-compose scale <service_name>=<replica>   # Scale special service(s)
* docker-compose top                              # Display the running processes
* docker-compose run -rm -p 2022:22 web bash      # Start web service and runs bash as its command, remove old container.

##############################################################################
# DOCKER SERVICES 
##############################################################################


* docker service create <options> <image> <command>   # Create new service
* docker service inspect --pretty <service_name>      # Display detailed information Service(s)
* docker service ls                                   # List Services
* docker service ps                                   # List the tasks of Services
* docker service scale <service_name>=<replica>       # Scale special service(s)
* docker service update <options> <service_name>      # Update Service options


##############################################################################
# DOCKER STACK 
##############################################################################


* docker stack ls                                 # List all running applications on this Docker host
* docker stack deploy -c <composefile> <appname>  # Run the specified Compose file
* docker stack services <appname>                 # List the services associated with an app
* docker stack ps <appname>                       # List the running containers associated with an app
* docker stack rm <appname>                       # Tear down an application


##############################################################################
# DOCKER MACHINE
##############################################################################


* docker-machine create --driver virtualbox myvm1                           # Create a VM (Mac, Win7, Linux)
* docker-machine create -d hyperv --hyperv-virtual-switch "myswitch" myvm1  # Win10
* docker-machine env myvm1                                                  # View basic information about your node
* docker-machine ssh myvm1 "docker node ls"                                 # List the nodes in your swarm
* docker-machine ssh myvm1 "docker node inspect <node ID>"                  # Inspect a node
* docker-machine ssh myvm1 "docker swarm join-token -q worker"              # View join token
* docker-machine ssh myvm1                                                  # Open an SSH session with the VM; type "exit" to end
* docker-machine ssh myvm2 "docker swarm leave"                             # Make the worker leave the swarm
* docker-machine ssh myvm1 "docker swarm leave -f"                          # Make master leave, kill swarm
* docker-machine start myvm1                                                # Start a VM that is currently not running
* docker-machine stop $(docker-machine ls -q)                               # Stop all running VMs
* docker-machine rm $(docker-machine ls -q)                                 # Delete all VMs and their disk images
* docker-machine scp docker-compose.yml myvm1:~                             # Copy file to node's home dir
* docker-machine ssh myvm1 "docker stack deploy -c <file> <app>"            # Deploy an app


***
```
docker build -t friendlyhello .  # Create image using this directory's Dockerfile
docker run -p 4000:80 friendlyhello  # Run "friendlyhello" mapping port 4000 to 80
docker run -d -p 4000:80 friendlyhello         # Same thing, but in detached mode
docker container ls                                # List all running containers
docker container ls -a                     # List all containers, even those not running
docker container stop <hash>               # Gracefully stop the specified container
docker container kill <hash>               # Force shutdown of the specified container
docker container rm <hash>                 # Remove specified container from this machine
docker container rm $(docker container ls -a -q)         # Remove all containers
docker image ls -a                         # List all images on this machine
docker image rm <image id>                 # Remove specified image from this machine
docker image rm $(docker image ls -a -q)   # Remove all images from this machine
docker login                               # Log in this CLI session using your Docker credentials
docker tag <image> username/repository:tag # Tag <image> for upload to registry
docker push username/repository:tag        # Upload tagged image to registry
docker run username/repository:tag         # Run image from a registry
```

### References:
1. https://www.linode.com/docs/applications/containers/docker-commands-quick-reference-cheat-sheet/
