### Generate SSH Key to configure for GIT
> ssh-keygen 
( passphrase - boring )

### Install GIT
> sudo apt install git


### Configure SSH access
> ssh -vT git@github.com

( Enter passphrase - boring for prompt )

### Follow the setup wiki 
https://github.com/the-boring-company/eryx/wiki 

### Configure SSH for session
> eval $(ssh-agent)

> ssh-add 

> git pull 

### Do npm install for OpenMCT
> cd /home/boring/eryx/data-system/telemetry-interface
> npm install

### Login to pubsub machine fails
ssh boring@172.16.202.11 ( password is . )

### Open MCT
Removed the Google authentication, so works !!
