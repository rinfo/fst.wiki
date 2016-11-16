CentOS package manager is called yum. 

1\. Install development libraries


> sudo yum -y update

> sudo yum -y install epel-release 


2\. Install nginx (you can skip this step for a development machine).

> sudo yum -y install nginx
 

3\. Install Python 3

Python 3 is not yet the default on CentOS. There are several ways to install it, one is described here: https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-centos-7.


> sudo yum -y install yum-utils

> sudo yum -y groupinstall development

> sudo yum -y install https://centos7.iuscommunity.org/ius-release.rpm

> sudo yum -y install python35u-3.5.2 python35u-pip

> python3.5 -V  # currently returns "Python 3.5.2"


4\. Install support for Python virtualenv


A virtualenv is a Python-specific sandbox for your application dependencies. Installing you application inside a virtualenv is highly recommended for Python web applications. 


> sudo pip3.5 install --upgrade pip

> sudo pip3.5 install virtualenv virtualenvwrapper

> echo 'export WORKON_HOME=~/.virtualenvs' >> ~/.bashrc 

> echo 'VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3.5' >> ~/.bashrc

> echo 'source /usr/bin/virtualenvwrapper.sh' >> ~/.bashrc

> source ~/.bashrc
