1\. Install the necessary packages using apt-get.

> sudo apt-get update

> sudo apt-get install build-essential python3-dev python3-pip libpq-dev 

2\. Install nginx (you can skip this step for a development machine).

> sudo apt-get install nginx


3\. Install support for Python virtualenv

A virtualenv is a Python-specific sandbox for your application dependencies. Installing you application inside a virtualenv is highly recommended for Python web applications. 


> sudo pip3 install virtualenv virtualenvwrapper

echo 'export WORKON_HOME=~/.virtualenvs' >> ~/.bashrcrc

echo 'source /usr/bin/virtualenvwrapper.sh' >> ~/.bashrc
