This part describes how to setup a demo database and run some tests.
FST should already be installed.

**NOTE! When working on a server, always log in as the 'fst' user.**

1\. Install FST demo database (or start over if it already exists)

<pre>
cd ~/fst; workon fst
./deploy/restore_demo_db.sh
</pre>

There should be no error messages. 

2\. Try running FST with development webserver

<pre>
python manage.py runserver IP-OF-YOUR-SERVER:8000
</pre>

You should see something like this...

<pre>
Performing system checks...
System check identified no issues (0 silenced).
November 02, 2016 - 13:36:00
Django version 1.10.2, using settings 'fst_web.settings'
Starting development server at IP-OF-YOUR-SERVER:8000/
</pre>

Open ”http://IP-OF-YOUR-SERVER:8000” with a web browser. 

If you are on a local machine, you should see a login screen. 
If you are on a server, you will probably get an error message containing this phrase:

<pre>
You may need to add IP-OF-YOUR-SERVER to ALLOWED_HOSTS.
</pre>
Fix this error by adding server IP-address to the right config file.
<pre>
vi fst_web/demo_settings.py
</pre>
find this commented line: 
<pre>
    # ALLOWED_HOSTS = ['localhost', '127.0.0.1', 'xxx.xx.xx.xxx']
</pre>
uncomment it and change it to this:
<pre>
    ALLOWED_HOSTS = ['localhost', '127.0.0.1', 'YOUR-IP-ADDRESS']
</pre>
Now run the development server again.
<pre>
python manage.py runserver IP-OF-YOUR-SERVER:8000
</pre>

You should now see the login screen and no error messages.

If you want to play around with FST, do so. 
If you make changes you don't want to keep, just retore the demo database. 

<pre>
./deploy/restore_demo_db.sh
</pre>

See [[ Database administration ]] for more details about the database.
