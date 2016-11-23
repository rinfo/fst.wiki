This guide describes how to install FST on a public server. At the end, you will have a working installation with a small demo database. The goal is to be able to experiment and evaluate.

_NOTE! Before installing FST on a public server, you may want to experiment with FST on your local workstation or laptop. We have another guide for that: [[Install on development machine]]._

FST can be installed on a single Linux server. We suggest virtual machines with at least 512 MB RAM and 20 GB disk. Recommended operating systems are Ubuntu 16.0.4 LST or CentOS 7.2. 


###### CONTENT OF THIS GUIDE ######

- [Part A - Setup secure serverlogin](https://github.com/rinfo/fst/wiki/Part-A----Setup-server-login)
- [Part B - Install server prerequisites](https://github.com/rinfo/fst/wiki/Part-B---Install-server-prerequisites)
- C [Install latest version of FST](#part-c---install-latest-version-of-fst)
- D [Install demo database and run tests](#part-d---install-demo-database-and-run-tests)
- E [Configure webserver and webproxy](#part-e---configure-webserver-and-webproxy)
- F [Optional steps after installation](#part-f---optional-steps-after-installation)

Some details may be different for your environment, but we also found these online installation tutorials useful: [Digital Ocean Ubuntu guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-centos-7) and [Digital Ocean CentOS guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-16-04).




###Part C - Install latest version of FST ###

This part describes how to install FST for the first time.

**NOTE! When installing on a server, always log in as the 'fst' user.**


1\. Fetch the latest version of FST from Github

_Currently the latest version is the develop branch. This will change in later versions of this document._

> export FST_REPO=https://github.com/rinfo/fst.git

> git clone $FST_REPO fst

> cd fst

> git checkout develop  

2\. Install dependencies.

NOTE! Always work inside a Python virtualenv.

> workon fst   # Activate virtualenv 'fst'

> pip install -r requirements.txt

3\. Apply a patch that improves a few Swedish translations

> cp -r deploy/dj10_translation_fix/LC_MESSAGES/ /home/fst/.virtualenvs/fst/lib/python3.5/site-packages/django/contrib/admin/locale/sv

4\. Make sure Django is installed

> python manage.py

This will display a list of Django admin commands.

5\. Run simple test suite. 

> python manage.py test

All tests should pass.


### Part D - Install demo database and run tests ###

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


### Part E - Configure webserver and webproxy ###


In the previous part, we did everything necessary to run FST as a developer. 
This part describes how to configure your server for running FSF as a service on the Internet.

First, we use an application server called Gunicorn to serve web pages on an internal port. Then, we create a system service to keep FST running even if the server reboots. Finally, we configure nginx to make FST available via port 80 on the public Internet.

1\. Try running FST with production server Gunicorn

Gunicorn is a production webserver that works well with Django.

> gunicorn --bind IP-OF-YOUR-SERVER:8000 fst_web.wsgi:application

This should run without error messages.

2\. Create a systemd file to run FST as a service
 
Copy the default version of this file to the right place
> cd ~/fst/

> sudo cp  deploy/gunicorn/gunicorn.service /etc/systemd/system/gunicorn.service

Make sure the path to FST inside this file match your installation
> sudo vi /etc/systemd/system/gunicorn.service

Start this service. Also make it restart at boot. 

> sudo systemctl start gunicorn

> sudo systemctl enable gunicorn


Now FST is running but not yet visible on the Internet!


3\. Replace default nginx configuration with FST-specific file

The file ”/etc/nginx/nginx.conf” is used to configure external web traffic. 

> cd ~/fst

> sudo cp /etc/nginx/nginx.conf nginx.conf.bak

> sudo cp  deploy/nginx/nginx.conf /etc/nginx/nginx.conf

4\. Configure nginx

> sudo vi /etc/nginx/nginx.conf

Find this part:


    server {
            listen 80;
            server_name xx.sxx.xsx.xxx;


Replace ”xx.xxx.xsx.xxx” with YOUR_IP_ADDRESS and save the file.


5\. setup some necessary permissions

> sudo usermod -a -G fst nginx

> sudo chmod 710 /home/fst

6\. Test your nginx configuration

> sudo nginx -t

7\. Start FST as service. Enable it to start after server reboot.

> sudo systemctl start nginx

> sudo systemctl enable nginx

Open http://YOUR_IP_ADDRESS with a webbrowser. 
If you see FST, you now have a working installation on port 80.
Congratulations!


### Part F - Optional steps after installation ###

[[Optional steps after installation]]

It’s easiest to get FST up and running before performing any of these additional steps.




