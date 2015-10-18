## Jenkins configuration
- **`jenkins.url`** - Endpoint where Verigreen will find the Jenkins master.  
This need be the same value as the *Jenkins URL* parameter in Jenkins (Manage Jenkins > Configure System).  
Format: `http[s]://<domain>:<port>/<path>`
- **`jenkins.user`** - enter the username of the user that Verigreen will use for authentication when triggering jobs/verifications.
- **`jenkins.password`** - enter the password of the user that Verigreen will use for authentication when triggering jobs/verifications.  
- **`jenkins.jobName`** - enter the name of the job that you want to trigger for running verifications on your project's code. For instance, if you have a continous integration pipeline setup with Jenkins, you may trigger a job that runs your test suite.
- **`jenkins.branchParamName`** - The name of the param in the Jenkins job that will hold the temporary branch – VG is sending to Jenkins temp branch to run the build process on it.
- **`jenkins.timeoutInSeconds`** - How much time to wait for a build before setting TIME_OUT status.

## Git Configuration
- **`git.repositoryLocation`**: enter the *complete* path to the local git repository that Verigreen will use to perform actions on your project's code, such as creating temporary branches that will verify code integration.
- **`git.protectedBranches`**: a comma-separated list containing the names of the branches in your remote git repository that you would like to protect/verify.
- **`git.permittedUsers`**: users that are allowed to bypass Verigreen.

## JGitOperator configuration
- **`commited.by.collector`**: the name of the `JGitOperator` configuration.
- **`email.address`**: the email of the `JGitOperator` configuration.

## Mail configuration
- **`mail.server`**: endpoint for the mail server (e.g. smtp.domain.com).

## CacheCleanerJob and BranchCleanerJob configuration
- **`daysThreashold`** - CacheCleanerJob/BranchCleanerJob[Sonino, Barak]  success process ending with the deletion of the temp branch, if the process failed then the temp branch is kept on the WR and on stash until the threshold reached.

## JobScheduler configuration
- **`repeatHourlyForever`** - JobScheduler, How many hours will pass before checking the threshold again, for example if threshold=3 and RHF=5, then every 5 hours the delete temp branches job will run and will check from that point 3 days before – everything that is older than 3 days will be deleted.
- **`repeatSecondlyForever`** - JobScheduler, The number of seconds that the application is checking if there is an undone item in the commit item list (processes that need to be handle)

## Other Configurations 
- **`collectors`** - collector name, the name that will be display on top of the UI – stands for the application / customer name.
- **`collector.address`** - collector endpoint (rest),The FQDN / public IP for the collector address – we are using it for some private rest api and also in the notification email that is being sent, there is a link to the collector address and this link is created base on that field. 
- **`hash.password`** - Related to the “Force Push” Mechanism – a FAILED process can be pushed by the decision of PM or devops lead. Meaning – there is a failed process that got failed due to a reason that is acceptable on the PM because this push is solving major issue  - so the PM can do a right click on the process ID and choose FORCE PUSH – this operation is protected by password. The password is stored as hash in the config.properties. To create the hash, we supply a jar that gets the password and return the hash.
- **`full.push`** - Enabled / Disabled – By definition, only TIME_OUT, GIT_FAILURE and TRIGGER_FAILED are allowing retry button to be enabled. If the full.push field will be enabled then the retry button will be enabled also for FAILED statuses (due to unstable builds and so). 

## Jenkins Additional Parameters
- **`jenkinsparam.mode`** - Can be ‘param’ or ‘json’ – if part of the below fields are different from false then when VG is triggering Jenkins it will sent additional params. If the below field will be true then the name of the field (for example jenkinsparam.parent) will be sent to Jenkins as is, but if the field will be something else (for example jenkinsparam.parent=MyParent) then the Jenkins param that will be sent is that value (MyParent).
- **`jenkinsparam.longid`**
- **`jenkinsparam.parent`**
- **`jenkinsparam.protected`**
- **`jenkinsparam.commitid`**
- **`jenkinsparam.committer`**

## Timeout counter for Jenkins trigger
- **`timeout.counter`** - How many iterations will pass before re-triggering a build (in case build was not triggered yet).
- **`job.retry.counter`** - How many re-trigger to do before setting a process to TRIGGER_FAILED status.