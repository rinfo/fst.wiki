This part describes how to configure secure SSH access to your server. The goal is to create a new user, 'fst', with all necessary permissions to run FST. Root login will be disabled for security reasons. 

After this part is finished, you should always login as user 'fst' when working on your server.


1\. Check your root login

<pre>
> ssh root@IP-OF-SERVER
</pre>

If this is your first login, you will see something like this.

<pre>
> The authenticity of host '123.123.123.123 (123.123.123.123)' can't be established.
> ECDSA key fingerprint is
> 79:95:46:37:11:8e:86:54:36:38:bb:3c:fa:c0.
> Are you sure you want to continue connecting (yes/no)?
</pre>

Answer yes. Then change your root password.


2\. Create the 'fst' user

Login as root again

<pre>
> ssh root@IP-OF-SERVER
</pre>

The commands for adding users are slightly different on Ubuntu and CentOS.

<pre>
> adduser fst; usermod -aG sudo fst  # Ubuntu version

> adduser fst; passwd fst; gpasswd -a fst wheel  # CentOS version 
</pre>

Logout from your server and check that your new user can login

<pre>
> logout

> ssh fst@IP-OF-SERVER

> logout
</pre>

3\. Create SSH keys for a more secure login


First check if you already have SSH keys on your local machine

https://help.github.com/articles/checking-for-existing-ssh-keys/

Then create fresh SSH keys for FST. Here is how to do that: 

https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

3\. Upload a public SSH key from your local machine to the server.

Public SSH keys end with '.pub'. 

> ssh-copy-id ssh -i YOUR_SSH_KEY fst@IP-OF-SERVER

_If you are on Windows, use this:_

> _cat ~/.ssh/YOUR_SSH_KEY | ssh fst@IP-OF-SERVER "mkdir -p ~/.ssh && cat >>  ~/.ssh/authorized_keys_


Now try to log in. You should no longer be asked for a password.


> ssh -i YOUR_SSH_KEY fst@IP-OF-SERVER


5\. Finally, disable root login by editing your server's SSH configuration 

Change configuration file and verify change
<pre>
sudo sed -i 's/^#PermitRootLogin no/PermitRootLogin no/' /etc/ssh/sshd_config
sudo sed -i 's/^PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
sudo grep PermitRootLogin /etc/ssh/sshd_config
</pre>

Restart SSH and logout

> systemctl reload sshd
> logout 


5\. Check your logins

<pre>
This should fail!
> ssh -i YOUR_SSH_KEY root@IP-OF-SERVER

This should work

> ssh -i YOUR_SSH_KEY fst@IP-OF-SERVER
</pre>

Allowing root login is insecure. Using a dedicated user is safer. If something goes wrong setting up SSH access, more information can be found here:

https://www.digitalocean.com/community/tutorials/initial-server-setup-with-centos-7

https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04