# Upgrade Instructions
## Version 2.5.2
Please follow below steps to upgrade Verigreen from version 2.0.1 to 2.5.2  

###On the Git server:  
1.	Download the new hook files: [[Verigreen 2.5.2 Hook tar.gz|https://github.com/Verigreen/verigreen/releases/download/verigreen-2.5.2/verigreen-git-hook.tar.gz]]
deploy the new hook.  
Suggested method:  
a.	Create a new folder vg252, extract all archived files from above archive.  
b.	Copy the __hook.properties__ file from current hook folder to new folder, vg252.  
c.	Rename old folder (add "_201", for eaxmple).  
d.	Rename vg252 to the original folder name in step __1c__, above.  

###On the Verigreen (Ubuntu) machine:  
1.	Add the following lines to the Verigreen's __config.properties__ file. Recommended location is after the line starting with "_repeatSecondlyForever_" (without quotes):  

    ``# Number of cycles before giving up on the Jenkins connection or build(s) status``  
    ``timeout.counter=6``  
    ``# Number of retries for each Jenkins call``  
    ``job.retry.counter=3``

2.	Get the latest Verigreen docker image:  
        ``docker pull verigreen/vg-collector``

3.	Restart Verigreen – not while verifications are running!  
        ``service verigreen restart``

__Note:__ 
+ Verigreen is now checking all its Jenkins job builds at once, every _repeatSecondlyForever_ seconds.
+ After _timout.counter_ such checks, if no information was received from Jenkins regarding a newly started verification (or push operation), a new build will be submitted for this verification.  
+ If no information was received from Jenkins after _job.retry.counter_ times, the verification is marked as __Trigger_Failed__ in the UI.  
+ The _timout.counter_ parameter is especially important if the Verigreen verification job has a long quiet period.  
