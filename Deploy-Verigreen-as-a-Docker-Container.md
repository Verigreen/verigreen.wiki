# Deploy Verigreen as a Docker Container
[Docker](https://www.docker.com/) is a light-weight virtualization solution. Docker allows for quick and easy deployments of application and services.  
The Verigreen release includes a [docker image](https://hub.docker.com/r/verigreen/vg-collector/). Please use this guide to deploy the Verigreen docker image and configure it.  

## Prerequisites
* Ubuntu 14.04 or higher OR CentOs/RHEL 6.5 or higher.
* Docker 1.8.x or higher 
* Git version 1.8.5 or higher
* Internet access  

## Installation  
1. Install Docker as per their [guide](https://docs.docker.com/installation/)  
Note: If proxy configuration is needed, please update the /etc/default/docker file (Ubuntu), and restart the docker service.
1. Install git
    * We recommend configuring SSH keys for the required user, and add the public key to the git provider.  
The git user Verigreen is utilizing must have Write permissions to the required repository.
    * For HTTP(S) authentication, please see below, use use Git's [Credentials Helper](https://www.kernel.org/pub/software/scm/git/docs/v1.7.9/gitcredentials.html)
1. Download the Verigreen docker image
`docker pull verigreen/vg-collector`
1. Create the folders to hold the required data. Three folders are needed:
* The *config* folder, which holds the configuration files
* The *cacheloader* folder, which holds the Verigreen UI cache data  
For example, for a project named "MyProject" and a git repository named "MyRepo":  
`mkdir -p /opt/verigreen/MyProject/config/cacheloader`  
1. Download the *config.properties* file:
`cd /opt/verigreen/MyProject/config`
`wget https://raw.githubusercontent.com/Verigreen/verigreen/master/verigreen-collector-webapp/resources/config.properties`  
1. In the same folder, create a new file named run.yml, as follows:
`echo 'repository:' > run.yml`
`echo '# please provide the git remote repository url used in git clone (e.g. ssh://<user>@<domain>:<port>/path/to/repo.git)' > run.yml`  
`echo 'remote_url: "ssh://git@MyGitHost:port/MyRepo.git"' > run.yml`  
    Note: If using HTTP(S), please provide the user/password pair on the remote URL as follows:  
    `echo ' remote_url: "https://user:password@MyGitHost:port/MyRepo.git"' > run.yml`  
    Usually, different ports are used for each protocol - HTTP, HTTPS or SSH.
1. Now, clone the required git repository Verigreen will protect branches in:
`cd /opt/verigreen/MyProject`  
`git clone ssh://git@MyGitHost:port/MyRepo.git`  