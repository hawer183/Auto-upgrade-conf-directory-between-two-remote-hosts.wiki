Welcome to the Auto-upgrade-conf-directory-between-two-remote-hosts wiki!
### In our test environment we have two remote hosts:

   (M): Master host -> 192.168.200.165 (IDM1 - green prompt)

   (S): Slave host -> 192.168.200.150 (IDM2 - red prompt)

### 1.step:  creating SSH key for authentication

M: ssh-keygen -t rsa

S: cd ~
  mkdir /root/.ssh

M: ssh-copy-id -p 23 root@192.168.200.150
  ssh -p 23 root@192.168.200.150

### 2. step: run the sync.sh script on a master (IDM1) host

### What it does is:

    * After manual start the script generating two md5checksum files about the two conf directory every 5 seconds.
    * If we updating the master host, the script notice the change becouse the md5sum file will be different and rewriting the slave host conf directory.
        * The difference can be:
            * new file 
            * missing file
            * updated file
    * The script is writing log file as well, what you can find in /opt/openidm/logs/checksum.log
        less -S /opt/openidm/logs/checksum.log

 
### Where can be a problem?

    * We are updating only the slave host.
        * so if the master is down, and we have to use the slave idm host, the changes will be rewrited after the master is up again.