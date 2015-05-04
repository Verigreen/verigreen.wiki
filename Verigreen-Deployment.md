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

#Collector Deployment over application server
1. Use the war file for the relevant version
2. Set the EG_HOME environment variable to your preferred path.
3. Copy config.properties to EG_HOME path
4. Verify/update collector parameters in file config.properties
Example:
 
### Jenkins configuration
jenkins.url=https://mydtbld0048.isr.hp.com:8888/jenkins
jenkins.user=qcbuilder
jenkins.password=24e060e10038f66f5026b1e7151401f1
jenkins.jobName=LAB-12-50-PreFlight-Components
jenkins.branchParamName=GIT_BUILD_BRANCH
jenkins.timeoutInSeconds=5400

### Git Configuration
git.repsoritoryLocation=/DATA/git_repo/lt-pcqc-preflight/.git # this is used by EG for merges and remote repositories updates.
# comma separated protected branches
git.protectedBranches=refs/heads/master
git.permittedUsers=eli.dagan1@hp.com #this can be a none existing email so no one is allowed to workaround EG
to send additional parameters to Jenkins, please follow JenkinsParamsDoc and set the relevant parameters in the config.properties according to the doc:
###Jenkins Additional Parameters
jenkinsparam.mode=params
jenkinsparam.longid=false
jenkinsparam.parent=false
jenkinsparam.protected=false
jenkinsparam.commitid=false
jenkinsparam.committer=false


#Collector Deployment with no application server (this will be removed once we'll have executable war file)

if running collector on a different machine from which we build the hooks jar, do No 1 and 2 as well. if not, start from No 4.

1. Clone the repository ssh://git@myd-vm00406:7999/eet/evergreen.git

2. Set the settings.xml (within the repository at install/.m2) as the user's .m2 folder under the home folder (copy to local mvn folder) and run 'mvn clean instal' from root folder

3. If EG needs to connect to jenkins server via SSL, a certificate of the server must be manually imported, by root, to the local java certificate authority.
Run as root:
keytool -importcert -storepass changeit -keystore $JAVA_HOME/jre/lib/security/cacerts -alias alm_jenkins -file <path to jenkins.cer>
4. Set the EG_HOME environment variable to path
5. Copy config.properties to EG_HOME path
6. Verify/update collector parameters in file config.properties
Example:
# Jenkins configuration
jenkins.url=https://mydtbld0048.isr.hp.com:8888/jenkins
jenkins.user=qcbuilder
jenkins.password=24e060e10038f66f5026b1e7151401f1
jenkins.jobName=LAB-12-50-PreFlight-Components
jenkins.branchParamName=GIT_BUILD_BRANCH
jenkins.timeoutInSeconds=5400

# Git Configuration
git.repsoritoryLocation=/DATA/git_repo/lt-pcqc-preflight/.git
# comma separated protected branches
git.protectedBranches=refs/heads/master
git.permittedUsers=eli.dagan1@hp.com #this can be a none existing email so no one is allowed to workaround EG
 to send additional params to Jenkins, please follow JenkinsParamsDoc and set the relevant params in the config.properties according to the doc:
 
#Jenkins Additional Parameters
jenkinsparam.mode=params
jenkinsparam.longid=false
jenkinsparam.parent=false
jenkinsparam.protected=false
jenkinsparam.commitid=false
jenkinsparam.committer=false

7. By default - collector will start in port 8085 - for different port use -Djetty.port=xxxx in the run command (mvn jetty:run -Djetty.port=xxxx).


8. Change into the evergreen-collector-webapp folder and run
./collector_start.sh

---Verification---
Push to protected branch.
Note - some changes in the collector's configuration file doesn't require a collector restart. these lines are comment with:
##############Changes in this field will be effected after save (no restart is needed)################