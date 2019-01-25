## How to install docker

`### On an own computer
``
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

### Installing docker on a HCP server
```
