[Galaxy Docker on GitHub](https://github.com/bgruening/docker-galaxy-stable)

### Basic installation
This command will install and run the container with our created folder being reachable from both container and user ends. The container will have a random name, and the filesystem will require `sudo` privileges to be modified.
```bash
mkdir -p /home/$USER/DockerFolders/galaxy_v1
docker run -d -p 8090:80 \
-v /home/$USER/DockerFolders/galaxy_v1/:/export/ \
quay.io/bgruening/galaxy

## galaxy will be available on
http://localhost:8090/
```
We can find the images created by docker on:
```bash
docker images
docker ps -a
```
After finding the image name, this container can be de/activated with:
```bash
docker start <container_name>
docker stop <container_name>
```

Here is another example of running the galaxy container but naming it, restricting resources and mapping to a directory for local tool development. 
```bash
docker run -d -p 8090:80  \
-v /home/$USER/DockerFolders/galaxy_v1/:/export/  \
-v /home/$USER/DockerFolders/my_galaxy_tools/:/local_tools/ \
-e GALAXY_CONFIG_TOOL_CONFIG_FILE=config/tool_conf.xml.sample,config/shed_tool_conf.xml,/local_tools/my_tools.xml \
--name galaxy_mytools \
--cpus="6" \
quay.io/bgruening/galaxy 
```
If modifications within the installation are needed, a terminal can be opened inside the container.
```
docker exec -it galaxy_mytools bash
```

#### Admin access
To use administration functions, such as tool installation, the login email needs to be added to `galaxy.yml`. By default, docker-galaxy-stable comes with default user `admin@galaxy.org` and password `admin` ([see Dockerfile](https://github.com/bgruening/docker-galaxy-stable/blob/master/galaxy/Dockerfile)).
```bash
base=/home/$USER/DockerFolders/galaxy_v1/galaxy-central/config
sed 's;.*admin_users:.*;  admin_users: admin@galaxy.org;' "$base"/galaxy.yml.docker_sample | sudo tee "$base"/galaxy.yml > /dev/null
```

#### Cleanup of containers
If multiple containers were started while adjusting parameters, it's good idea to do some cleanup of unwanted ones.
```bash
## to remove one by name
first_column=$(docker ps -a | grep "test" | cut -d' ' -f1)
docker rm ${first_column} -f
## to remove all current containers
docker rm $(docker ps -a -q) -f
```



### Steps to upgrade image 
(Copied from source)
```bash
# upgrade image with new Galaxy release
sudo docker pull bgruening/galaxy-stable
sudo docker stop galaxy-instance
sudo docker rename galaxy-instance galaxy-instance-old
sudo mv /data/galaxy-data /data/galaxy-data-old
sudo docker run -p 8080:80 -v /data/galaxy-data:/export --name galaxy-instance bgruening/galaxy-stable
sudo docker stop galaxy-instance
sudo rm -r /data/galaxy-data/postgresql/
sudo rsync -var /data/galaxy-data-old/postgresql/  /data/galaxy-data/postgresql/
sudo rsync -var /data/galaxy-data-old/galaxy-central/database/files/* /data/galaxy-data/galaxy-central/da
tabase/files/
sudo rsync -var /data/galaxy-data-old/tool_deps/* /data/galaxy-data/tool_deps/
sudo rsync -var /data/galaxy-data-old/shed_tools/* /data/galaxy-data/shed_tools/
sudo rsync -var /data/galaxy-data-old/welcome* /data/galaxy-data/
sudo docker run -it --rm -v /data/galaxy-data:/export bgruening/galaxy-stable /bin/bash
# Startup all processes
> startup &
# Upgrade the database to the most recent version
> sh manage_db.sh upgrade
# Logout
> exit
$ sudo docker start galaxy-instance
```