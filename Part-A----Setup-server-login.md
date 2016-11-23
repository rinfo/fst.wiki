This part describes how to configure secure SSH access to your server. The goal is to create a new user, 'fst', with all necessary permissions to run FST. Root login will be disabled for security reasons. 

**After this part is finished, you will always login to your server as 'fst'**

1\. Make sure you have these things before you start

- The ip-address of the Linux server where you want to install FST
- The root password to your server
- a local computer with working Internet connection
- a terminal window on your local computer, preferably a Bash shell.

1\. Login to the server from your local machine

Open a terminal window and login using this command:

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

When you are asked to change the password, enter a new one.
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
and check that you can login with your new user
<pre>
ssh fst@IP-OF-SERVER
</pre>

Logout from the server again.
<pre>
logout
</pre>

3\. Create SSH keys on your local machine 

Logging in with SSH keys is much more secure than logging in with passwords.
First check if you already have SSH keys on your local machine

https://help.github.com/articles/checking-for-existing-ssh-keys/

Then create fresh SSH keys for FST. Here is how to do that: 

https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

3\. Upload a public SSH key from your local machine to the server.

<pre>
ssh-copy-id ssh -i YOUR_SSH_KEY fst@IP-OF-SERVER
</pre>
<pre
_If you are on Windows, use this:_
_cat ~/.ssh/YOUR_SSH_KEY | ssh fst@IP-OF-SERVER "mkdir -p ~/.ssh && cat >>  ~/.ssh/authorized_keys_
</pre>

Now login again.
<pre>
ssh -i YOUR_SSH_KEY fst@IP-OF-SERVER
</pre>
You should NOT be asked for a password.

5\. Finally, disable root login by editing your server's SSH configuration 

Change configuration file and verify change
<pre>
> sudo sed -i 's/^#PermitRootLogin no/PermitRootLogin no/' /etc/ssh/sshd_config
> sudo sed -i 's/^PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
> sudo grep PermitRootLogin /etc/ssh/sshd_config
Restart SSH and logout
> systemctl reload sshd
> logout 
</pre>

5\. Check your logins

Root login is insecure and should be disabled.

<pre>
This should fail!
> ssh -i YOUR_SSH_KEY root@IP-OF-SERVER
This should work
> ssh -i YOUR_SSH_KEY fst@IP-OF-SERVER
</pre>

If something goes wrong setting up SSH access, more information can be found here:

https://www.digitalocean.com/community/tutorials/initial-server-setup-with-centos-7

https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04