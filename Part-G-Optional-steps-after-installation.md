**For production use of FST, you must use HTTPS and a domain name you control.**

**Note! There is currently no support and no detailed documentation for production use.**


After successfully installing a demo server, you may want to experiment with setting up your own domain and configuring HTTPS. 

- Make sure you have a working installation of FST before trying any of this.
- Always backup your configuration files before changing webserver or DNS settings

###1. Access FST via your own domain instead of IP address###

There are many different ways to manage DNS configuration. Find out who is responsible for your domain!

_Here is a link to a typical configuration procedure: https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean_

The resulting DNS configuration should look something like this:

<img src="https://cloud.githubusercontent.com/assets/1655/20665623/a2246a08-b560-11e6-8c68-5203b5b8bf0d.png" width="50%"></img>


###2. Setup DNS to use your own domain name instead of IP address###

_Note! Your DNS information must be setup correctly for this to work at all._

Edit your nginx configuration
> sudo vi /etc/nginx/nginx.conf

Find this part:


    server {
            listen 80;
            server_name YOUR_DOMAIN;


Replace YOUR_DOMAIN with your domain name and save the file. 

Verify your configuration before restarting nginx

    sudo nginx -t


Editing nginx configuration can be tricky. This link may be useful: 

https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/

Restart nginx to see your changes

    sudo systemctl restart nginx


###3. Use HTTPS###

In production, you MUST use https to for safe publication of your newsfeeds.
 
You should control your domain name and have a matching SSL certificate. 

_The exact steps for this depends on who manages your domains and certificates. But here is one example using free certificates from Let's Encrypt on Digital Ocean._

_https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-centos-7_



