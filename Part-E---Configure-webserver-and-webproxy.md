This part describes how to configure your server for running FSF as a service on the Internet. 

First, we use an application server called Gunicorn to serve web pages on an internal port. Then, we create a system service to keep FST running even if the server reboots. Finally, we configure nginx to make FST available via port 80 on the public Internet.

1\. Try running FST with production server Gunicorn

Gunicorn is a production webserver that works well with Django.

This should run without error messages:
<pre>
gunicorn --bind IP-OF-YOUR-SERVER:8000 fst_web.wsgi:application
</pre>

2\. Create a systemd file to run FST as a service

A systemd service makes FST start automatically if the server starts or reboots.

Copy our version of this file to the right place
<pre>
cd ~/fst/
sudo cp  deploy/gunicorn/gunicorn.service /etc/systemd/system/gunicorn.service
</pre>
Check that the path to FST inside this file matches your installation
<pre>
sudo vi /etc/systemd/system/gunicorn.service
</pre>

Start the Gunicorn service, also make sure it restarts at boot. 
<pre>
sudo systemctl start gunicorn
sudo systemctl enable gunicorn
</pre>

Now FST is running but not yet visible on the Internet!

3\. Replace default nginx configuration with FST-specific file

The file ”/etc/nginx/nginx.conf” is used to configure external web traffic. 

<pre>
cd ~/fst
sudo cp /etc/nginx/nginx.conf nginx.conf.bak
sudo cp  deploy/nginx/nginx.conf /etc/nginx/nginx.conf
sudo vi /etc/nginx/nginx.conf
</pre>
Find this part in the file:

<pre>
    server {
            listen 80;
            server_name xx.sxx.xsx.xxx;
</pre>

Replace ”xx.xxx.xsx.xxx” with YOUR_IP_ADDRESS and save the file.


5\. setup some necessary permissions

<pre>
sudo usermod -a -G fst nginx
sudo chmod 710 /home/fst
</pre>

6\. Test your nginx configuration

<pre>
sudo nginx -t
</pre>

7\. Start FST as service. Enable it to start after server reboot.

<pre>
sudo systemctl start nginx
sudo systemctl enable nginx
</pre>

Open http://YOUR_IP_ADDRESS with a webbrowser. '

If you see FST, you now have a working installation on port 80.
Congratulations!
