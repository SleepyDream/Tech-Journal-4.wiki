* MGMT01 has the github access token for git on cli only machines. Paste it into the password field instead of the password since github removed the password method ages ago.
* `ssh-keygen -t rsa -C "Comment for the key"` makes a key pair. Make sure the private key stays locally, and NEVER MAKE IT PUBLIC
* I already had some experience with git from SYS320, which made this much smoother
* Run the secure-ssh.sh script to secure the SSH of a system. Unsure what "remote repo" means though 🤷 
* .ssh is the directory for all ssh stuff, and its usually in the home directory for the user. Make sure the public key to access a machine is in the ssh user's .ssh directory
* /etc/ssh/sshd_config has the location of SSH configuration settings
![image](https://github.com/SleepyDream/Tech-Journal-4/assets/89803158/9f1e3b6e-35ed-4b44-9b08-9b9308c7bfca)
* Which is where PermitRootLogin is located. SET THIS TO NO, script should do it automatically