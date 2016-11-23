This part describes how to setup a demo database and run some tests.
FST should already be installed.

**NOTE! When working on a server, always log in as the 'fst' user.**

1\. Install FST demo database (or start over if it already exists)

> cd ~/fst; workon fst

> ./deploy/reset_testdb.sh

There should be no error messages. 

2\. Try running FST with development webserver

> python manage.py runserver IP-OF-YOUR-SERVER:8000

You should see something like this...

> Performing system checks...

> System check identified no issues (0 silenced).

> November 02, 2016 - 13:36:00

> Django version 1.10.2, using settings 'fst_web.settings'

> Starting development server at IP-OF-YOUR-SERVER:8000/


Open ”http://IP-OF-YOUR-SERVER:8000” with a web browser. 

On local development machine, you should now see a login screen. 
On a server, you will probably get an error message containing this phrase:

> You may need to add IP-OF-YOUR-SERVER to ALLOWED_HOSTS.

Exit development server by pressing Ctrl-C.

3\. Enable FST to run by adding your IP-address to the right config file.

> vi fst_web/demo_settings.py

find this commented line: 

    # ALLOWED_HOSTS = ['localhost', '127.0.0.1', 'xxx.xx.xx.xxx']

uncomment it and change it to this:

    ALLOWED_HOSTS = ['localhost', '127.0.0.1', 'YOUR-IP-ADDRESS']

Then run the development server again.

> python manage.py runserver IP-OF-YOUR-SERVER:8000

You should now see a login screen and no error messages.

If you want to play around with FST, do so. 
If you make changes and don't want to keep them, just reset the demo database. 

> ./deploy/reset_testdb.sh

See [[ Database administration ]] for more details about the database.
