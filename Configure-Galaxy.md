
## Parallelize galaxy:
For bowtie2, maybe other tools, change job_conf.xml
```
cd /home/bioinfo5/DockerFolders/galaxy_v1/galaxy-central/config
sudo cp job_conf.xml.docker_sample job_conf.xml

	<destination id="slurm_2threads" runner="slurm">
	    <param id="docker_sudo" from_environ="GALAXY_DOCKER_SUDO">False</param>	
	    <param id="nativeSpecification" from_environ="NATIVE_SPEC">-n 2 --share</param>
	    <env file="/galaxy_venv/bin/activate"/>
	</destination>

<tools>
	<tool id="bowtie2" destination="slurm_2threads"/>
    <tool id="deeptools"  destination="slurm_2threads" />
</tools>
```

### Custom installation of a package in Galaxy
https://galaxyproject.org/admin/tools/add-tool-tutorial/
To begin the tool integration process, we need to add our script to the tools/ directory, where all tool-related files are stored, within our Galaxy installation. In this example we have create a new subdirectory called myTools within tools/ and then moved to this subdirectory. In here the tool can be copied.

sudo mkdir /home/bioinfo5/DockerFolders/galaxy_v1/galaxy-central/tools/epic2

To inform Galaxy of the execution details of this tool, we need to generate a tool definition file, tool.xml within the tools/myTools directory.

sudo cp ~/Desktop/epic2_wrapper.xml ~/DockerFolders/galaxy_v1/galaxy-central/tools/epic2/

Letting Galaxy know about the new tool is as easy as adding a few lines to the tool_conf.xml file located in the config/ directory of the Galaxy installation. To modify locally managed tools (e.g. from tool_conf.xml) modify that file directly and restart Galaxy. Whenever possible Tool Shed managed tools (e.g. from shed_tool_conf.xml) should be managed from within the Galaxy interface or via its API - but if changes are necessary (such as to hide a tool or re-assign its section) modify that file and restart Galaxy.
 
/home/bioinfo5/DockerFolders/galaxy_v1/galaxy-central/config

I'll create a new /home/bioinfo5/DockerFolders/galaxy_v1/galaxy-central/config/tool_conf.xml and see.
```
<?xml version='1.0' encoding='utf-8'?>
<toolbox monitor="true">
 <section name="MyTools" id="mTools">
    <tool file="epic2/epic2_wrapper.xml" />
 </section>
</toolbox>
```
changing section order in integrated tool panel. After restart, sections keep this order. SUCCESS!! Yay!

I'll have to try the Docker way. There are slightly different instructions.
https://github.com/bgruening/docker-galaxy-stable#integrating-non-tool-shed-tools-into-the-container--toc
Get your tools into the container. Mount your tool directory into the container with a separate -v /home/user/my_galaxy_tools/:/local_tools.
Create a tool_conf.xml file for your tools. We assume you have it stored under /local_tools/my_tools.xml.
Add the new tool config file to the Galaxy configuration. Add the path to tool_config_file, which is by default #tool_config_file = config/tool_conf.xml,config/shed_tool_conf.xml.
```
mkdir ~/DockerFolders/my_galaxy_tools ~/DockerFolders/my_galaxy_tools/epic2
cp ~/Desktop/epic2_wrapper.xml ~/DockerFolders//my_galaxy_tools/epic2
nano ~/DockerFolders/my_galaxy_tools/my_tools.xml
Add previous code modifying  <tool file="/local_tools/epic2/epic2_wrapper.xml" />

docker run -d -p 8090:80  \
-v /home/$USER/DockerFolders/galaxy_v1/:/export/  \
-v /home/$USER/DockerFolders/my_galaxy_tools/:/local_tools/ \
-e GALAXY_CONFIG_TOOL_CONFIG_FILE=config/tool_conf.xml.sample,config/shed_tool_conf.xml,/local_tools/my_tools.xml \
--name galaxy_mytools --cpus="6" quay.io/bgruening/galaxy 

## To introduce changes more easily
docker exec galaxy_mytools restart
```

### PLANEMO ###
```
docker exec -it galaxy_mytools bash
pip install planemo
planemo lint local_tools/epic2/
planemo test local_tools/epic2/
planemo serve local_tools/epic2/
serving on http://127.0.0.1:9090
```

# re-run docker after enabling exposition of port 9090
```
docker stop galaxy_mytools
docker ps -a
sudo find /var/lib/docker/ -name hostconfig.json
sudo vim /var/lib/docker/containers/bc57bdbc2cb090aa2aa85362a45570a436342a5d214be0575db2e4665bd21b56/hostconfig.json
"PortBindings":{"80/tcp":[{"HostIp":"","HostPort":"8090"}],"9090/tcp":[{"HostIp":"","HostPort":"8095"}]}
sudo vim /var/lib/docker/containers/bc57bdbc2cb090aa2aa85362a45570a436342a5d214be0575db2e4665bd21b56/config.v2.json
"ExposedPorts":{"21/tcp":{},"443/tcp":{},"80/tcp":{},"8800/tcp":{},"9002/tcp":{},"9090/tcp":{}}
systemctl stop docker
systemctl start docker
docker start galaxy_mytools
docker exec -it galaxy_mytools bash
planemo serve local_tools/epic2/
```
Didn't work