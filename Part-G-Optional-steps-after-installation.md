*Note! There is currently no support and no detailed documentation for production use.*

This part describes two things you may want to do after successfully installing a demo server. 
For production use they are necessary. 

Make sure that you have a working installation of FST before trying any of this.
Always backup configuration files before changing webserver or DNS settings!

##1. Use your own domain name instead of IP address##

Edit your nginx configuration
> sudo vi /etc/nginx/nginx.conf

Find this part:


    server {
            listen 80;
            server_name YOUR_DOMAIN;


Replace YOUR_DOMAIN with your domain name, save the file and restart nginx.

Note! The DNS information must be setup correctly for this to work at all.
 
_The exact steps for your domains are probably different. 
But here is one typical example of how managing DNS works.:_
 
_https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean_

Editing nginx configuration can be tricky. This is very useful: 

https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/


##2. Use HTTPS##

In production, you MUST use https to for safe publication of your newsfeeds.
 
_Note! You should own your domain name and have a matching SSL certificate. 
The exact steps for this depends on who manages your domains and certificates. 
But here is one example using free certificates from Let's Encrypt on Digital Ocean._

_https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-centos-7_

