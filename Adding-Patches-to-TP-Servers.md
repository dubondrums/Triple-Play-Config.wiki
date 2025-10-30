# Steps to Implement Patches on a TP Server
## Move files to server from remote PC
* First step is to get the patch files to the remote PC somehow, probably using Screen Connect. To transfer the files to the server itself, WinSCP will be used. When connecting to the server, use this user/pass: **tpadmin/!tpadmin9**. 
* Make a new folder on the server named "{software version}_Patches" to **/home/tpadmin** directory. Transfer one file at a time.
* Make sure to have the same files on all the servers before starting work

## Login into the Servers with Putty or any other Terminal Emulator

