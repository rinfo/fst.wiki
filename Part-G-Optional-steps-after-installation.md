It’s easiest to get FST up and running before performing any of these additional steps.

1\. Use your own domain name instead of IP address

Edit your nginx configuration
> sudo vi /etc/nginx/nginx.conf

Find this part:


    server {
            listen 80;
            server_name YOUR-IP_ADDRESS;


Replace YOUR_IP_ADDRESS with your domain name, save the file and restart nginx.

_Note! The DNS information for your domain must be setup correctly.
The exact steps for this depends on who manages your domains. 
But here is one example of a DNS setup procedure:_
 
_https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean_


2\. Use HTTPS

In production, you must use https for secure publication of your FST feeds.
 
_Note! You should own your domain name and have a matching SSL certificate. 
The exact steps for this depends on who manages your domains and certificates. 
But here is one example using free certificates from Let's Encrypt on Digital Ocean._

_https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-centos-7_



3\. Improve security

Some notes are now on separate page [[Installing firewall and timeserver]].



