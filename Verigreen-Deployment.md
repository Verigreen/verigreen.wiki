## Prerequisites:
Maven <b>3.0.4</b> or higher in your PATH.
 
1.7.21 <= JDK version < 1.7.51 .seems like there is an issue with JDK version <b>1.7.51</b> and up so better choose a lower version. we will solve it soon hopefully.

## Verigreen Build
- Clone Verigreen [repository](https://github.com/Verigreen/verigreen.git), as such 
```
git clone https://github.com/Verigreen/verigreen.git
```
- Set the `JAVA_HOME` environment variable to your Java path.
- Copy `hook.properties` file to `VG_HOOK` path and edit the collector address including port.
- If needed, copy and configure a `settings.xml` under the user's `.m2` folder under the home folder (copy to local mvn folder). Here is a sample `settings.xml`:
```
<settings>
  <activeProfiles>
    <!--make the profile active all the time -->
    <activeProfile>securecentral</activeProfile>
  </activeProfiles>
  <profiles>
    <profile>
      <id>securecentral</id>
      <!--Override the repository (and pluginRepository) "central" from the
         Maven Super POM -->
      <repositories>
        <repository>
          <id>central</id>
          <url>https://repo1.maven.org/maven2</url>
          <releases>
            <enabled>true</enabled>
          </releases>
        </repository>
      </repositories>
      <pluginRepositories>
        <pluginRepository>
          <id>central</id>
          <url>https://repo1.maven.org/maven2</url>
          <releases>
            <enabled>true</enabled>
          </releases>
        </pluginRepository>
      </pluginRepositories>
    </profile>
  </profiles>
  <proxies>
           <proxy>
            <active>true</active>
            <protocol>http</protocol>
            <host>your-proxy.yourcompany.com</host>
            <port>yourport</port>
            <nonProxyHosts>127.0.0.1|localhost</nonProxyHosts>
           </proxy>
        </proxies>
</settings>
```
- Build the entire project from the Verigreen root directory:
```
# if using a settings.xml file
mvn clean install -s $HOME/.m2/settigs.xml
```
or
```
# no settings.xml file
mvn clean install
```

## Verigreen Hook Deployment
- After a successful build, create a folder to hold the hook's jars and run the shell script `copyHook.sh` as such:
```
./copyHook.sh <path to the folder created above>
```
- Log into the Stash server and activate the **External Pre-Receive Hook Plugin**. Alternatively for a pure git environment - configure the pre-receive hook of the bare repo.
- Copy the git hook jars to the Stash server and give `stash` owner/group ownership + execute bit should be on.
- Copy or create a `hook.properties` file in your Stash server that will provide the `collector.address` to push events to the Verigreen Collector. Here is an example of how a `hook.properties` file should look like:
```
#Collector address
collector.address=http://myvgcollector.example.com:8080/rest
```
- On the stash machine, create a caller script file which will run the hook jar when a new commit is being pushed to the protected repository. The caller file must call the specific hook jar configured to the correct collector address, the one which was generated during the build process. Example:
```
#!/bin/bash
export JAVA_HOME=/usr/java/1.7u21
export VG_HOOK=/hook_properties_location 
read LINE;
echo $LINE > /tmp/xxx.log`
java -jar /DATA/stash/hooks/verigreen/xxx/git-hook.jar  $LINE
```
> **Important:** Make sure that the `VG_HOOK` is pointing to the complete `hook.properties` file path in your Stash server.
- Configure the External Pre-Receive Hook plugin on the required repo to protect (or the pre-receive hook) to call the caller script file. For example: `/DATA/stash/hooks/verigreen/agm.sh`
- Pass an argument to the hook. This parameter is an arbitrary one for the script but it better be the repository name, to make sense. For Example: `my-cool-repo,another-repo,..` and so on.

## Collector Deployment over application server
1. Use the war file for the relevant version
2. Set the VG_HOME environment variable to your preferred path.
3. Copy config.properties to VG_HOME path
4. Verify/update collector parameters in file config.properties
Example:
 
### Jenkins configuration
<pre><code>jenkins.url=https://hostname.domain.com:port/jenkins
jenkins.user=username
jenkins.password=jenkins_token
jenkins.jobName=JENKINS_VERIGREEN_JOB_NAME
jenkins.branchParamName=GIT_BUILD_BRANCH
jenkins.timeoutInSeconds=5400
</pre></code>
### Git Configuration
<pre><code>git.repsoritoryLocation=/DATA/git_repo/repo_name/.git # this is used by VG for merges and remote repositories updates.
git.protectedBranches=refs/heads/master
git.permittedUsers=anyuser@domain.com #this can be a non-existing email so no one is allowed to workaround VG
</pre></code>
to send additional parameters to Jenkins, please follow JenkinsParamsDoc and set the relevant parameters in the config.properties according to the doc:

### Jenkins Additional Parameters
<pre><code>jenkinsparam.mode=params 
jenkinsparam.longid=false
jenkinsparam.parent=false
jenkinsparam.protected=false
jenkinsparam.commitid=false
jenkinsparam.committer=false
</pre></code>

# Collector Deployment with no application server

if running collector on a different machine from which we build the hooks jar, do No 1 and 2 as well. if not, start from No 4.

1. Clone the repository https://github.com/Verigreen/verigreen.git (or git@github.com:Verigreen/verigreen.git)
2. Set the settings.xml (within the repository at install/.m2) as the user's .m2 folder under the home folder (copy to local mvn folder) and run 'mvn clean instal' from root folder
3. If VG needs to connect to jenkins server via SSL, a certificate of the server must be manually imported, by root, to the local java certificate authority.
Run as root:
keytool -importcert -storepass changeit -keystore $JAVA_HOME/jre/lib/security/cacerts -alias jenkins_cert -file <path to jenkins.cer>
4. Set the VG_HOME environment variable to path
5. Copy config.properties to VG_HOME path
6. Verify/update collector parameters in file config.properties
Example:

### Jenkins configuration
<pre><code>jenkins.url=https://hostname.domain.com:port/jenkins
jenkins.user=username
jenkins.password=jenkins_token
jenkins.jobName=JENKINS_VERIGREEN_JOB_NAME
jenkins.branchParamName=GIT_BUILD_BRANCH
jenkins.timeoutInSeconds=5400
</pre></code>

### Git Configuration
<pre><code>git.repsoritoryLocation=/DATA/git_repo/repo_name/.git # this is used by VG for merges and remote repositories updates.
git.protectedBranches=refs/heads/master
git.permittedUsers=anyuser@domain.com #this can be a non-existing email so no one is allowed to workaround VG
</pre></code>

to send additional params to Jenkins, please follow JenkinsParamsDoc and set the relevant params in the config.properties according to the doc:
 
### Jenkins Additional Parameters
<pre><code>jenkinsparam.mode=params
jenkinsparam.longid=false
jenkinsparam.parent=false
jenkinsparam.protected=false
jenkinsparam.commitid=false
jenkinsparam.committer=false
</pre></code>

7. By default - collector will start in port 8085 - for different port use -Djetty.port=xxxx in the run command (mvn jetty:run -Djetty.port=xxxx).


8. Change into the verigreen-collector-webapp folder and run
./collector_start.sh

---Verification---
Push to protected branch.
Note - some changes in the collector's configuration file doesn't require a collector restart. these lines are commented with:
##############Changes in this field will be effected after save (no restart is needed)################