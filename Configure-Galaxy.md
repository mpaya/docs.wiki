## Install tools
[Galaxy docs](https://galaxyproject.org/admin/tools/add-tool-from-toolshed-tutorial/). As administrator, tools from the Tool Shed can be manually installed from the Admin panel. But when there are many tools, this process can be tedious. There is a way to automate this process, using `ansible-playbook`. Ansible is already installed in Docker-galaxy, and a [ready-to-use playbook](https://github.com/afgane/galaxy-tools-playbook) is available on GitHub.
1. Create `my_tool_list.yaml`

Avoid using the name `tool_list.yaml` or the playbook will install a huge sample list. In this file, tools and data managers are specified.
```
tools:
- name: fastqc
  owner: devteam
  tool_panel_section_label: 'NGS: QC and Manipulation'
  revisions:
  - '9da02be9c6cc'  # v0.72
- name: data_manager_manual
  owner: iuc
  tool_shed_url: https://toolshed.g2.bx.psu.edu
  revisions:
  - 6524e573d9c2
```
Put this file into a location recognized by Galaxy.
```
cp my_tool_list.yaml ~/DockerFolders/galaxy_v1/
```

2. Install tools with playbook
```bash
## prepare environment
docker exec -it galaxy_mytools bash
cd /export
git clone https://github.com/afgane/galaxy-tools-playbook.git
cd galaxy-tools-playbook && ansible-galaxy install -f -r requirements_roles.yml -p roles

## copy my tool list to files and modify tools.yml
mv ../my_tool_list.yaml files/
vim tools.yml
cat tools.yml
- hosts: localhost
  gather_facts: False
  connection: local
  vars:
      galaxy_tools_tool_list_files: [ "files/my_tool_list.yaml" ]
      galaxy_tools_galaxy_instance_url: http://127.0.0.1:8090/
      galaxy_tools_api_key: admin  # master key is HSNiugRFvgT574F43jZ7N9F3
  roles:
      - galaxyprojectdotorg.galaxy-tools

ansible-playbook tools.yml
```
Wait and check installation success.

3. Install workflows

On the downloaded role there is a script to install workflows. Copy desired workflows into a Galaxy-shared location, such as a new directory `~/DockerFolders/my_files`.
```
for f in /export/my_files/*.ga; 
do
    python /export/galaxy-tools-playbook/roles/galaxyprojectdotorg.galaxy-tools/files/install_workflow.py \
    -w $f -g http://127.0.0.1:8090/ -a admin
done
```
##### Ephemeris
Ephemeris is a python package that includes commands to also install tools, workflows and data managers, among other functions ([link to documentation](https://ephemeris.readthedocs.io/en/latest/commands.html)).
```bash
## install tools
shed-tools install -g "http://localhost:80" -a admin -t my_tool_list.yaml

## install workflows
workflow-install -u admin@galaxy.org -p admin -a admin -w files/*.ga
```
In galaxy-stable, a wrapper is provided so that `install-tools my_tool_list.yaml` in docker-build will create a galaxy instance and install tools with the command `shed-tools install -g "http://localhost:$PORT" -a admin -t "$1"`.

### Change tool order
This can be achieved by changing section order in integrated tool panel. After restart, sections should keep the new order. 
```bash
vim /home/$USER/DockerFolders/galaxy_v1/galaxy-central/integrated_tool_panel.xml
```

### Parallelize Galaxy tools
By default, tools on Galaxy run on a single core. To speed up the process, some of them can be multithreaded (like bowtie2). Some lines can be added to `job_conf.xml`.
```bash
cd ~/DockerFolders/galaxy_v1/galaxy-central/config
sudo cp job_conf.xml.docker_sample job_conf.xml
```
Added a new multi-threaded destination
```xml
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

## Create a library recognized by Galaxy in Docker
When we mounted Galaxy, we mapped the local directory `~/DockerFolders/galaxy_v1` to `/export` within docker. Thus, with `sudo` privileges, we can create a `libraries` directory where Galaxy was installed that will be recognized and can store our sequences, indexes, databases, etc.
```
sudo mkdir -p ~/DockerFolders/galaxy_v1/libraries/uniprot/uniprot_sprot
```
If we had a blast database at this location, we could introduce it on Galaxy data managers like this:
```
{"data_tables": {"blastdb_p": [{"path": "/export/libraries/uniprot/uniprot_sprot", 
                                "name": "UniProtKB_Swiss-Prot", 
                                "value": "uniprot_sprot"}]
```

## Local installation of a tool in Docker-Galaxy
Instructions followed from [Galaxy](https://galaxyproject.org/admin/tools/add-tool-tutorial/) and [docker-galaxy](https://github.com/bgruening/docker-galaxy-stable#integrating-non-tool-shed-tools-into-the-container--toc)

To start with the integration of the new tool, a directory to store local tools is created that will be later mapped to docker. Here, local tools will be administered from `~/DockerFolders/my_galaxy_tools/`
```bash
mkdir -p ~/DockerFolders/my_galaxy_tools/${my_tool}
```

To inform Galaxy of the execution details of our tool, we need to generate a tool definition file, `tool_wrapper.xml` within the created directory. All tools are wrapped, these wrappers can be used as guidance.
```bash
touch ~/DockerFolders/my_galaxy_tools/${my_tool}/tool_wrapper.xml
```

A configuration file is created for Galaxy to find the tool. As example, this code can be added to `~/DockerFolders/my_galaxy_tools/my_tools.xml` 
```xml
<?xml version='1.0' encoding='utf-8'?>
<toolbox monitor="true">
 <section name="MyTools" id="myTools">
    <tool file="/local_tools/${my_tool}/tool_wrapper.xml" />
 </section>
</toolbox>
```

* To get the tools directory into the container, it is mounted with a separate `-v /home/user/my_galaxy_tools/:/local_tools`. Docker-Galaxy has prepared a `/local_tools` directory with this purpose.
* To add the new tool config file to the Galaxy configuration, the path is added to `tool_config_file`, which is by default `#tool_config_file = config/tool_conf.xml,config/shed_tool_conf.xml`.
```bash
docker run -d -p 8090:80  \
-v /home/$USER/DockerFolders/galaxy_v1/:/export/  \
-v /home/$USER/DockerFolders/my_galaxy_tools/:/local_tools/ \
-e GALAXY_CONFIG_TOOL_CONFIG_FILE=config/tool_conf.xml.sample,config/shed_tool_conf.xml,/local_tools/my_tools.xml \
--name galaxy_mytools --cpus="6" quay.io/bgruening/galaxy 
```

While editing the wrapper, some changes are directly seen in the Galaxy instance, but when copying or moving files Galaxy needs to be restarted, such as with this code
```bash
docker exec galaxy_mytools restart
```

### PLANEMO 
Galaxy best practices to write a new tool wrapper and test before publishing recommend the use of [Planemo](https://planemo.readthedocs.io/en/latest/). This was installed from a Terminal inside the container.

```bash
## open a terminal to docker image
docker exec -it galaxy_mytools bash

## install planemo within container
pip install planemo

## run the verification steps
planemo lint /local_tools/${my_tool}/
planemo test /local_tools/${my_tool}/
planemo serve /local_tools/${my_tool}/

serving on http://127.0.0.1:9090

## after finishing
exit
```

The port 9090 is not exposed or mapped to a local one (with the regular docker run). I tried to manually enable exposition of this port with no success, but here is the code I used.
```bash
## first, stop the container and find the container ID
docker stop galaxy_mytools
docker ps -a

## find where configuration files are and modify to integrate the ports
sudo find /var/lib/docker/ -name hostconfig.json

sudo vim /var/lib/docker/containers/bc57bdbc2cb090aa2aa85362a45570a436342a5d214be0575db2e4665bd21b56/hostconfig.json
"PortBindings":{"80/tcp":[{"HostIp":"","HostPort":"8090"}],"9090/tcp":[{"HostIp":"","HostPort":"8095"}]}

sudo vim /var/lib/docker/containers/bc57bdbc2cb090aa2aa85362a45570a436342a5d214be0575db2e4665bd21b56/config.v2.json
"ExposedPorts":{"21/tcp":{},"443/tcp":{},"80/tcp":{},"8800/tcp":{},"9002/tcp":{},"9090/tcp":{}}

## restart docker to integrate the changes
systemctl stop docker
systemctl start docker

## re-run docker and try again planemo serve
docker start galaxy_mytools
docker exec -it galaxy_mytools bash
planemo serve local_tools/${my_tool}/
```
Also, running docker adding `-p 1234:9090`did not help, although the port seems to be mapped and exposed in this case. I may ask about it.