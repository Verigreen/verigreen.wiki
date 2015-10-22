# Verigreen Collector Required Settings    
The following parameters must be set in order for the Verigreen collector to work.  
[This page](https://github.com/Verigreen/verigreen/wiki/Verigreen-config.properties-explanations) contains the full description for all of Verigreen's parameters.  
##  
1. Jenkins Settings:  
    * jenkins.url  
    * jenkins.user  
    * jenkins.password  
    * jenkins.jobName
    * jenkins.branchParamName
    * jenkins.timeoutInSeconds  
1. Repository Settings:  
    * git.repositoryLocation - Need only be changed for non-Docker deployments. When using the Verigreen Docker image, simply map the required volume. Use the [Verigreen service script](https://github.com/Verigreen/verigreen/blob/master/utils/service-script/verigreen) to easily configure this.  
    * git.protectedBranches  
1. Email Settings:  
    * email.address  
    * mail.server  
1. Collector Settings:  
    * collectors  
    * collector.address  