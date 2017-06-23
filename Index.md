# Welcome to the RigCommander wiki!
This simple wiki will help you (I hope and, if not, open an issue)


***


### 1. USE THE BUTTON "RESTART" TO REMOTE RESTART YOU RIG ON WINDOWS 10 - 
/!\ **ONLY COMPATIBLE WITH EWFB MINING** /!\

To use this function you need to have **RigCommander** in the **same private network** than the windows 10 rig.
Let's say that (example): 
- Ip of your rig: 192.168.0.10

### STEP 1 - Setting up EWFB
If running, close the EWBF application
Modify the .bat file and add

 `--api 0.0.0.0:42000`

 at the end

Exemple of working batch:

`miner --server zec-eu1.nanopool.org --user walletzec.nameOfRig/email@hahaha.com --pass z --port 6666 --api 0.0.0.0:42000`

Ok so now, when you start EWFB, you will see

`Info: Api: Listen on 0.0.0.0:42000`

### STEP 2 - Windows Firewall & Auth


