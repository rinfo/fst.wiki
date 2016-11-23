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
