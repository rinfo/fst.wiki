This part describes how to install FST for the first time.

**NOTE! When installing on a server, always log in as the 'fst' user.**


1\. Fetch the latest version of FST from Github

_Currently the latest version is the develop branch. This will change in later versions of this document._

> export FST_REPO=https://github.com/rinfo/fst.git

> git clone $FST_REPO fst

> cd fst

> git checkout develop  

2\. Install dependencies.

NOTE! Always work inside a Python virtualenv.

> workon fst   # Activate virtualenv 'fst'

> pip install -r requirements.txt

3\. Apply a patch that improves a few Swedish translations

> cp -r deploy/dj10_translation_fix/LC_MESSAGES/ /home/fst/.virtualenvs/fst/lib/python3.5/site-packages/django/contrib/admin/locale/sv

4\. Make sure Django is installed

> python manage.py

This will display a list of Django admin commands.

5\. Run simple test suite. 

> python manage.py test

All tests should pass.