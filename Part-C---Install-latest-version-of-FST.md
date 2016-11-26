This part describes how to install FST for the first time.

**NOTE! If you are installing on a server, begin by logging in as the 'fst' user.**


1\. Fetch the latest version of FST from Github


<pre>
export FST_REPO=https://github.com/rinfo/fst.git
git clone $FST_REPO fst
cd fst
</pre>

_Currently the latest version is the develop branch. This will change in later versions of this document._

<pre>
git checkout develop 
</pre> 

2\. Install dependencies.

Always work inside a Python virtualenv.
<pre>
workon fst   # Activate virtualenv 'fst'
pip install -r requirements.txt
</pre>

3\. Apply a patch that improves a few Swedish translations

<pre>
cp -r deploy/dj10_translation_fix/LC_MESSAGES/ /home/fst/.virtualenvs/fst/lib/python3.5/site-packages/django/contrib/admin/locale/sv
</pre>

4\. Make sure Django is installed

<pre>
python manage.py
</pre>
This will display a list of Django admin commands.

5\. Run simple test suite. 

<pre>
python manage.py test
</pre>

All tests should pass.
