# Installation and usage

## On an own computer

When you want to use docker containers on your computer, an easy way is to install docker. It will require `root` privileges

### Installation
```bash
## First, set up the repository
sudo apt-get update
dpkg -l curl (to check if it is installed)
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   bionic \
   stable"

## Then, install docker
sudo apt-get update
sudo apt-get install docker-ce
sudo docker run hello-world

## Add user to docker group
sudo groupadd docker
sudo usermod -aG docker $USER
su - $USER

## Testing installation 
docker --version
docker info
```
### Basic usage of docker
```bash
## Inspect containers
$ docker ps   #shows running containers
$ docker inspect   #info on a container (incl. IP address)
$ docker logs   #gets logs from container
$ docker events   #gets events from container
$ docker port   #shows public facing port of container
$ docker top   #shows running processes in container
$ docker diff   #shows changed files in container's FS
$ docker stats   #shows metrics, memory, cpu, filsystem

# General run options (from galaxy)
docker run \                # runs the image
-d \                        # start in daemon mode
-p 8080:80 \                # connection to host
-v /my_sw/:/docker_sw/ \    # mount local storage in image
--name my_named_dock \      # set a name to your container
--cpus="6" \                # number of system CPUs to be used
DOCK_PATH=docker_sw/a/bin/  # export variables into image
bgruening/galaxy-stable     # image to load or install

## start and stop the container
docker start my_named_dock
docker stop my_named_dock

## start the container in interactive mode (also -it)
# attach container’s STDIN
docker start --interactive my_named_dock
# to open an interactive shell to the container
docker exec -it my_named_dock bash

## Command to restart the container
docker exec my_named_dock restart
```

## Using docker images at an HPC server

"HPC environments are typically multi-user systems where users should only have access to their own data. For all practical purposes, docker gives superuser privileges. It’s hard to give someone limited Docker access. Singularity effectively runs as the running user and doesn’t result in elevated access. There are other concerns, like scheduling, that make Singularity better in HPC" [_Source_](https://www.reddit.com/r/docker/comments/7y2yp2/why_is_singularity_used_as_opposed_to_docker_in).

[Singularity documentation](https://www.sylabs.io/docs/)

"Singularity can be used with Docker images."

### Singularity at CESGA

They have a module for Singularity
```bash
$ module avail singularity

-------------------------- Core ---------------------------
   singularity/2.5.2 (D)
```

### Basic usage of Singularity
```bash
singularity shell docker://ubuntu:latest

singularity run docker://ubuntu:latest

singularity exec docker://ubuntu:latest echo "Hello Dinosaur!"


singularity pull docker://ubuntu:latest

singularity build ubuntu.img docker://ubuntu:latest
```