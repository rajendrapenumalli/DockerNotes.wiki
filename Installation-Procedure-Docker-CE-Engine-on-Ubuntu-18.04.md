### Installation Procedure Docker CE Engine on Ubuntu 18.04 

### Installing Docker On Ubuntu

* _**sudo apt-get update**_
* _**sudo apt-get remove docker docker-engine docker.io**_
* _**sudo apt install docker.io**_
* _**sudo systemctl start docker**_
* _**sudo systemctl enable docker**_
* _**docker --version**_

* Add the docker group if it doesn't already exist:

     *  _**sudo groupadd docker**_

*  Add the connected user "$USER" to the docker group. Change the user name to match your preferred user if you do not want to use your current user:

     *  **_sudo gpasswd -a $USER docker_**

* Either do a _**newgrp docker**_ or log out/in to activate the changes to groups, Run Test Container to check if you can run docker without sudo.

     *  **_docker run hello-world_**