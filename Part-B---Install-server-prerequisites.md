In the previous part, you created the 'fst' user and gave it secure access your server.
This part describes how to prepare your Linux server for FST and setup necessary software.

**Always log in to your server as 'fst', never as 'root.**

1\. First install Python 3, virtualenv and virtualenvwrapper

If your server is running Ubuntu, follow [these instructions](https://github.com/rinfo/fst/wiki/Installing-Python-3-on-Ubuntu-16.04-TLS).
For CentOS, follow [this](https://github.com/rinfo/fst/wiki/Installing-Python-3-on-CentOS-7.2) instead.

2\. Then create a virtualenv for FST named 'fst'.

A virtualenv is a Python-specific sandbox for your application dependencies. Installing inside a virtualenv is highly recommended for Python applications. 

This command creates a virtualenv called 'fst':

<pre>
mkvirtualenv fst
</pre>

3\. Finally, learn how to use your virtualenv

Note! The rest of this guide assume that you installed Django and FST inside a virtualenv. 
Commands from the terminal will not work as expected unless you do.

Type 'workon NAME_OF_ENV' in the terminal to enter your virtualenv.
Your app will now use a separate python with it's own libraries.
The prompt automatically changes to display the name of the virtualenv. 

<pre>
[fst@fst-server ~]$ workon fst
(fst) [fst@fst-server ~]$ python
Python 3.5.2
</pre>
Type 'deactivate' to exit your virtualenv.
<pre>
(fst) [fst@fst-server ~]$ deactivate
[fst@fst-server ~]$ python
> Python 2.7.5
</pre>

You have now installed all prerequisites. 
This may be a good time to backup your server.
