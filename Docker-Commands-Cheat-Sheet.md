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


### Docker volumes

|
### Docker system



***
### References:
1. https://www.linode.com/docs/applications/containers/docker-commands-quick-reference-cheat-sheet/
