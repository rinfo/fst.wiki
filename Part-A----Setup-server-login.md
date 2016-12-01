_Note! If you have no experience with SSH keys or working from the terminal, these instructions may be hard to follow._

This part describes how to configure secure SSH access to your server. 

We are going to create a new user called 'fst' for working with FST.

**After this part is finished, you should always login to your server as 'fst'.**
**Logging in as 'root' will be disabled for security reasons.**

0\. Pre-requisites. 

Make sure you have these things available before you start

- The ip-address of the Linux server where you want to install FST
- The root password of your server
- A local computer with working Internet connection
- A terminal program on your local computer (preferably a Bash shell)


_For Mac and Linux users, Bash shell is available by default._ 

_Windows users should install "Git for Windows": https://git-for-windows.github.io/. After installing, reboot your local computer. You can now use "Git for Windows" to open a terminal window (sometimes this window is called "GitBash")._ 

1\. Login to the server from your local machine

Open a terminal window.
Then login using this command (change IP-OF-SERVER to the real number):

<pre>
ssh root@IP-OF-SERVER
</pre>

If this is your first login, you should see something like this.

<pre>
The authenticity of host '123.123.123.123 (123.123.123.123)' can't be established.
ECDSA key fingerprint is
79:95:46:37:11:8e:86:54:36:38:bb:3c:fa:c0.
Are you sure you want to continue connecting (yes/no)?
</pre>
Answer yes and login.

When asked to change the password, enter a new one.
Remember to save the new password in a safe place.

2\. Create a new user on the server, called 'fst'

The commands for adding users are slightly different on Ubuntu and CentOS.
<pre>
adduser fst; usermod -aG sudo fst  # Ubuntu version
</pre>
<pre>
adduser fst; passwd fst; gpasswd -a fst wheel  # CentOS version 
</pre>

Logout from your server
<pre>
logout
</pre>

3\. check that you can login as your new user

Open a terminal window on your own machine and login.

<pre>
ssh fst@IP-OF-SERVER
</pre>

If it works, logout from the server again.
<pre>
logout
</pre>

4\. Create SSH keys on your local machine 

Logging in with SSH keys is more secure than passwords.

First check if you already have SSH keys on your local machine.

https://help.github.com/articles/checking-for-existing-ssh-keys/

It is ususally best to create fresh SSH keys for FST. Here is how to do that: 

https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent


5\. Choose your public SSH key and upload it from your local machine to the server.

Remember to replace YOUR_SSH_KEY and IP-OF-SERVER with the real values.

<pre>
ssh-copy-id -i YOUR_SSH_KEY fst@IP-OF-SERVER
</pre>

_If you are on Windows, use this instead:_
<pre>
cat ~/.ssh/YOUR_SSH_KEY | ssh -tt fst@IP-OF-SERVER "mkdir -p ~/.ssh && cat >>  ~/.ssh/authorized_keys"
</pre>

6\. Now check if you can login to the server without a password

<pre>
ssh -i YOUR_SSH_KEY fst@IP-OF-SERVER
</pre>
You should NOT be asked for a password.
Make sure this works before continuing with the next step!

Logut from the server
<pre>
logout
</pre>

7\. Login to the server as fst. Then disable root login by editing your server's SSH configuration 

Change this configuration file on the server and verify change
<pre>
sudo sed -i 's/^#PermitRootLogin no/PermitRootLogin no/' /etc/ssh/sshd_config
sudo sed -i 's/^PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
sudo grep PermitRootLogin /etc/ssh/sshd_config
</pre>
Restart SSH and logout
<pre>
sudo systemctl reload sshd
logout 
</pre>

8\. Check that login from your local machine works as expected

Root login is insecure and should be disabled. This should fail!
<pre>
ssh -i YOUR_SSH_KEY root@IP-OF-SERVER
</pre>
Always use the 'fst' user to login. Use SSH key instead of password.
<pre>
ssh -i YOUR_SSH_KEY fst@IP-OF-SERVER
</pre>

If something goes wrong setting up SSH access, more information can be found here:

https://www.digitalocean.com/community/tutorials/initial-server-setup-with-centos-7

https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04