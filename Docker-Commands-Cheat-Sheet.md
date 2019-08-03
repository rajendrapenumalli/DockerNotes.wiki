### Docker Hub 
| Command  | Description |
| ------------- | ------------- |
|docker search searchterm|Search Docker Hub for images.|
|docker pull user/image	| Downloads an image from Docker Hub.|
|docker login	| Authenticate to Docker Hub (or other Docker registry).|
|docker push user/image	|Uploads an image to Docker Hub. You must be authenticated to run this command.|

### Docker Images

| Command  | Description |
| ------------- | ------------- |
|docker images|Lists all images on the local machine.|
|docker history user/image|Lists the history of an image|
|docker run -it user/image| Runs an image, creating a container and changing the terminal to the terminal within the container. |
|docker run -p $HOSTPORT:$CONTAINERPORT -d user/image | Run an image in detached mode with port forwarding.|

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


### Docker volumes

|
### Docker system



***
### References:
1. https://www.linode.com/docs/applications/containers/docker-commands-quick-reference-cheat-sheet/
