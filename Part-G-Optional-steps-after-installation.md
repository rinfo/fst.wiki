This part describes things you probably want to do after running a demo server for a while. 
For a production server, these are all necessary. 

_Note. It’s probably easiest to install FST and get it up and running before doing any of this._


##1. Use your own domain name instead of IP address##

Edit your nginx configuration
> sudo vi /etc/nginx/nginx.conf

Find this part:


    server {
            listen 80;
            server_name YOUR_DOMAIN;


Replace YOUR_DOMAIN with your domain name, save the file and restart nginx.


_Note! The DNS information must be setup correctly for this to work at all.
The exact steps for this depends on who manages your domains. 

Here is one typical example of what managing DNS looks like:_
 
_https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean_


##2. Use HTTPS##

In production, you MUST use https to for safe publication of your newsfeeds.
 
_Note! You should own your domain name and have a matching SSL certificate. 
The exact steps for this depends on who manages your domains and certificates. 
But here is one example using free certificates from Let's Encrypt on Digital Ocean._

_https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-centos-7_

