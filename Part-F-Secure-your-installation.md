This part describes how to make your FST installation more secure.

Below is the bare minimum for a public server.
Additional steps may be necessary for your particular server environment. 


##1. Secure your login##

This was done in the first part of the installation guide. 
Here is a small checklist:

* Do you always login to the server as user 'fst'?

* Can you login as 'fst' without a password?

* Does the 'sudo' command work when you are logged in as 'fst'?

* Have you disabled root login?

Unless the answer is yes to all of these, go back to [Part A](https://github.com/rinfo/fst/wiki/Part-A----Setup-server-login) and fix it! 



##2. Change Django settings and disable DEBUG mode##

DEBUG mode is valuable for installation and understanding errors. 
But it should always be disabled on a production server.

Login to the server as 'fst'-
Change the file 'demo_settings.py' to disable DEBUG
<pre>
sudo sed -i 's/^DEBUG = True/DEBUG = False/' ~/fst/fst_web/demo_settings.py
</pre> 
Verify that the change happened
<pre>
sudo grep "DEBUG =" ~/fst/fst_web/demo_settings.py
</pre>

##3. Make your secret key unique##

Your must make your Django secret key unique to make your application more secure.

FST has a simple, built-in way to do that: 

<pre>
cd ~/fst
python manage.py generate_secret_key --replace
</pre>

Check if it's there:
<pre>
cd ~/fst
python manage.py generate_secret_key
</pre>

Read more about why Django's secret key is important here: 

https://docs.djangoproject.com/en/1.8/ref/settings/#secret-key

http://stackoverflow.com/questions/15170637/effects-of-changing-djangos-secret-key