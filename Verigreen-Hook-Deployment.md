# Verigreen Hook Deployment  
The Verigreen hook a pre-receive git hook that communicates all push operations to the Verigreen collector. The verigreen collector detects any pushes to one of its protected branches. Then, the Verigreen hook:  
* Creates a new temporary branch for the newly pushed commit  
* Rejects the commit with a notification that the push was submitted for verification by Verigreen.  

Please follow below instructions to deploy the Verigreen hook, and configure it to communicate with the Verigreen collector.  

## Requirements
* A git provider supporting synchronous pre-receive hooks.  
* Java 7 version 55+.  
* tar or [7zip](http://www.7-zip.org/).

## Download Hook Files  
Please download the following files:  

1. The latest hook binaries are [here](https://github.com/Verigreen/verigreen/releases/download/verigreen-2.5.2/verigreen-git-hook.tar.gz)  
1. Shell scripts are recommended when configuring pre-receive hooks. The Verigreen repository contains the following sample scripts:  
    * A [Linux shell script](https://raw.githubusercontent.com/Verigreen/verigreen/master/utils/hooks/generic-shell/sample-hook.bat).  
    * A [Windows batch script](https://raw.githubusercontent.com/Verigreen/verigreen/master/utils/hooks/generic-shell/sample-hook.sh).  
    * A [groovy script](https://raw.githubusercontent.com/Verigreen/verigreen/master/utils/hooks/gitblit-only/verigreen.groovy) for [Gitblit](http://gitblit.com/).   

## Installation  
1. Extract the hook files from the tar. Verify   
For this example the /opt/verigreen/ folder will be used.  
Note: The user which is used to run the git provider (Bitbucket/Gitblit/GitLab/etc.) must have execute permissions for the hook files.  
    `mkdir /opt/verigreen/2.5.2`  
    `cd /opt/verigreen/2.5.2`  
    `wget https://github.com/Verigreen/verigreen/releases/download/verigreen-2.5.2/verigreen-git-hook.tar.gz`  
    `tar -xzf verigreen-git-hook.tar.gz`  
    `chmod 755 .`  
1. Modify the hook.properties file. The files contains one parameter - the Verigreen collector address.  
`vi hook.properties`  
Set **collector.address** to the URL of the collector using this format: **http://{collectorHost}:{collectorPort}/rest**.  
1. 