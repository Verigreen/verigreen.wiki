## prerequisites:
Maven 3.0.4 or higher in your PATH.
 
1.7.21 <= JDK version < 1.7.51 .seems like there is an issue with JDK version 1.7.51 and up so better choose a lower version. we will solve it soon hopefully.

#EG Hook Deployment
1. Clone Verigreen repository git@github.com:Verigreen/verigreen.git
2. Set the JAVA_HOME environment variable to your Java path.
3. Set the VG_HOOK environment variable to path
4. Copy hook.properties file to VG_HOOK path and edit the collector address including port.
5. Set the settings.xml (within the repository at install/.m2) as the user's .m2 folder under the home folder (copy to local mvn folder)
Alternatively, run maven with the correct settings.xml from the command line:
mvn clean install -s < path to settings.xml>.
6. Change into the Verigreen repository root and run:
mvn clean install
7. Create a folder to hold the hook's jars and run the shell script copyHook.sh
./copyHook.sh <path to the folder created above>
8. Log into the Stash server and activate the External Pre-Receive Hook plugin.
 Alternatively for a pure git environment - configure the pre-receive hook of the bare repo.
9. The git hook jars must also be copied to stash server and to be given stash owner/group ownership + execute bit should be on.

 On the stash machine, create a caller script file which will run the hook jar when a new commit is being pushed to the protected repository.
 a. Configure the External Pre-Receive Hook plugin on the required repo to protect (or the pre-receive hook) to call the caller script file. 
For example: /DATA/stash/hooks/verigreen/agm.sh

The caller file must call the specific hook jar configured to the correct collector address, the one which was build in No 6. for agm, for example, the content is :
 #!/bin/bash
export JAVA_HOME=/usr/java/1.7u21
export EG_HOOK=/hook_properties_location 
read LINE;
echo $LINE > /tmp/agm.log
java -jar /DATA/stash/hooks/verigreen/agm/git-hook.jar $1 $LINE
 b. Pass an argument to the hook. This parameter is an arbitrary one for the script but it better be the repository name, to make sense .
For Example: lt-pcqc,agm-devops, and so on.
prerequisites:
Maven 3.0.4 or higher in your PATH.
 
1.7.21 <= JDK version < 1.7.51 .seems like there is an issue with JDK version 1.7.51 and up so better choose a lower version. we will solve it soon hopefully.
