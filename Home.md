## Install Docker
  1. Download Docker CE.
  2. Install docker bash completion:  https://docs.docker.com/docker-for-mac/#installing-bash-completion

## Docker Commands
  1. **docker version** - Shows the version of docker CLI and docker engine. Run this command to check if docker is up and running.
  2. **docker info** - Information regarding the docker engine.
  3. **docker container commands** - 
     1. _docker container run --publish 80:80 nginx_ - Downloads the latest docker image and runs it. The publish option is to map traffic of local port 80 to docker container port 80. The process runs in foreground.
     2. _docker container run --publish 80:80 --detach nginx_ - Runs the docker container in background by returning the container id.
     3. _docker container ls_ - Lists all the docker containers.
     4. 
 