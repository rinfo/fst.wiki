**For production use of FST, you must use HTTPS and a domain name you control.**

**Note! There is currently no support and no detailed documentation for production use.**


After successfully installing a demo server, you may want to experiment with setting up your own domain and configuring HTTPS. 

- Make sure you have a working installation of FST before trying any of this.
- Always backup your configuration files before changing webserver or DNS settings

###1. Access FST via your domain instead of a fixed IP address###

**There are many different ways to manage DNS configuration. First of all, you should find out who is responsible for your domain. There are many different ways to manage domains.**

_Here is a link to a typical configuration procedure: https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean_

The resulting DNS configuration should look something like this:

<img src="https://cloud.githubusercontent.com/assets/1655/20898329/3586c794-bb26-11e6-8e4c-77d77d251fdd.png" width="50%"></img>


###2. Setup webserver proxy (nginx) to use a domain name instead of IP address###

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
 
**You should control your domain name and have a matching SSL certificate. The exact steps for this depends on who manages your domains and certificates.**

But here is one example using free certificates from [Let's Encrypt](https://letsencrypt.org/getting-started/) on Digital Ocean: https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-centos-7.

After running through that example the nginx configuration files will look something like this: https://github.com/rinfo/fst/tree/develop/deploy/ssh_example/nginx.

Note! You must replace 'example.com' with your own domain everywhere. 



