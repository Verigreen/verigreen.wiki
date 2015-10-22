# Verigreen Hook Deployment  
The Verigreen hook a pre-receive git hook that communicates all push operations to the Verigreen collector. The verigreen collector detects any pushes to one of its protected branches. Then, the Verigreen hook:  
* Creates a new temporary branch for the newly pushed commit  
* Rejects the commit with a notification that the push was submitted for verification by Verigreen.  

Please follow below instructions to deploy the Verigreen hook, and configure it to communicate with the Verigreen collector.  

## Requirements
* A git provider supporting synchronous pre-receive hooks.  
* Java 7 version 55+.  
* tar or 7zip.

## Download Hook Files  
Please download the following files:  
1. The latest hook binaries are [here](https://github.com/Verigreen/verigreen/releases/download/verigreen-2.5.2/verigreen-git-hook.tar.gz)  
1. Shell scripts are recommended when configuring pre-receive hooks. The Verigreen repository contains the following sample scripts:  
    * A [Linux shell script](https://raw.githubusercontent.com/Verigreen/verigreen/master/utils/hooks/generic-shell/sample-hook.bat).  
    * A [Windows batch script](https://raw.githubusercontent.com/Verigreen/verigreen/master/utils/hooks/generic-shell/sample-hook.sh).  
    * A [groovy script](https://raw.githubusercontent.com/Verigreen/verigreen/master/utils/hooks/gitblit-only/verigreen.groovy) for [Gitblit](http://gitblit.com/).   
1. 