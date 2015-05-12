Accessing Verigree Web UI is done via the URL defined by your deployment process, in the ["Verigreen Deployment"](https://github.com/Verigreen/verigreen/wiki/Verigreen-Deployment) Wiki page.  
Generally speaking, Verigreen UI is covering all that happened in your protected branch. All failed jobs , triggered failed or merge failures are recorded and shown.  
The UI shown below is a typical high pace team flow, in which you can see almost all states an item may be in. we will go over briefly on the important ones, as the rest are straight forward ones and understood:  
![alt text](https://github.com/Verigreen/verigreen-docs/blob/master/ScreenShots/Verigreen-UI.png "Verigreen UI")  
Let's start with a general description of the data structure you see in the UI:  

1. Each line item seen represents a commit push made to the protected branch. Its name, under the "Id" column,  consists out of "vg" prefix, the git commit ID and the committer name.
2. Column 2 is the protected branch, the original target branch the commit was aimed to. In this example, this is the master branch.  In case you have more than one protected branch, you will see other names as well, depending on the commit's target branch.  
3. Parent branch - where the verified commit was branched off. It can be the protected branch itself, or another in process commit branch in case a commit arrived to Verigreen during a verification of a previous one. As can be seen from the image above, commit Item ID vg_19e63a4_... was branched off vg_54fccbf_... rather than from master, hence we say vg_19e63a4_... is a child of vg_54fccbf_... This is important to note since in case of a child branch's job completes its running successfully before the parent one does, the parent job is being aborted by Verigreen since the code was verified and pushed already by the child job.  
4. The committer name - the person who made the commit. This is not necessarily the person who pushed the code to the remote git repository.
5. Status - the is the column which shows the commit Item current status. There are several states the commit item can be in and we will elaborate on that later on. For now, the most important ones the user will usually see are these:  
  * NOT_STARTED - Verigreen didn't start processing the request  
  * RUNNING - Verigreen is now processing the request  
  * PASSED_AND_PUSHED - the commit Item was verified and pushed successfully to the original remote target branch it was aimed for  
  * PASSED_BY_CHILD - the commit was indirectly verified by a child commit. It was not necessarily pushed to the remote repository yet  
  * FAILED - verification has failed. Could be due to a build break, network issues, test failure and such.  
  * TIMEOUT - the verification process did not complete by the time allowed for it in the configuration file  
  * TRIGGER_FAILURE - Verigreen was not able to trigger the verification job. Could be network issue, permission issue on the server side, etc  
  * MERGE_FAILURE - Verigreen was not able to merge the new commit on top of the parent branch. Usually happens at the beginning of the process so verification is not triggered  
  * GIT_FAILED - Git has failed. Could happen due to a merge failure at the end of the verification process, sync problems between the git client and the remote, etc  
   There are a few more statuses and we will refer to them later on in the document.  

6. Retry mechanism - if enabled (via configuration file), allows anyone to rerun a verification process if it failed one or more times. The button is grayed out in case of any other state of the commit item. Currently there is no limit to the number of times Verigreen allows you to do it. However, using this option too many times on the same commit may cause an increase in feedback time from the CI system since new verification processes are being spawned at each press of the button  
7. Creation time, run time and end time - refer to the verification job  
8. Build URL - a link to the verification job in your CI system (Jenkins in this case)  
The search box on the left side is a dynamic one. By that we mean that the search results are updated as you type your query.  
