# Steps to Implement Patches on a TP Server
## Move files to server from remote PC
* First step is to get the patch files to the remote PC somehow, probably using Screen Connect. To transfer the files to the server itself, WinSCP will be used. When connecting to the server, use this user/pass: **tpadmin/!tpadmin9**. 
* Make a new folder on the server named "{software version}_Patches" to `/home/tpadmin` directory`. Transfer one file at a time.
* Make sure to have the same files on all the servers before starting work

## Login into the Servers with Putty or any other Terminal Emulator and Start Upgrade
### Login in
* Uses same login creds as WinSCP
* Get to super user access using `su -`, and use the password `H&rt!4Nd23`- check with Zack on the actual root password
### Run Cluster Upgrade Script to begin update
* `clusterUpgrade.sh start`
* Prompt will ask which cluster to upgrade first, select TPLAY-SEC, usually option 2
* Script will then check that the cluster is ready to upgrade, and then prompt will ask if you are ready to proceed. type `y`.
* If everything comes back as good, prompt will say "cluster ready to be upgraded. run command 'clusterUpgrade.sh next' to start"
* Enter `clusterUpgrade.sh next`, and then `y` to proceed. 
* This will put the Primary into Maintenance Mode, and uncluster it for the update.
* The prompt will now say it is ready for you to update the TPLAY-SEC
### Start Upgrade on TPLAY-SEC
* Escalate yourself to root (sudo)
* Check your current working directory with `pwd`
* Change working directory to root with `cd /`, and then to home using `cd home`
* Then change into **tpadmin** folder with `cd tpadmin`and then into the folder where the patches are.
* The files are zipped, and need to be upzipped to be
* Unzip the file: enter `tar -xjvf {filename}` and then enter
* This creates a directory with the same file name. Change directory into that directory.
* Enter `bash setup.sh` to install this patch. Enter `y`when prompted
### Move Back to Primary 
* Go back to Primary, and enter `clusterUpgrade.sh next`, and server will ask if SEC was upgraded, and type `y`.
* Enter `cluserUpgrade.sh next` again to make SEC the worker.
* Enter `y` when prompted to continue
* The server will switch the worker over to the SEC, which might take a few minutes
* Follow the same steps of unzipping the file and implementing it. 
* When the prompt says the upgrade is done on the Primary, enter `clusterUpgrade.sh next`
* This will put the cluster back together.

### Finsih the Upgrade
* Login into the UI on both the Primary and Secondary and check the clustering
* Switch the worker back and forth from Primary to Secondary and back to check status. 
* Under the Diagnositics tab under the Pri and Sec, under **Version**, check that the patch is shown

### You did it! 














