_Note! The current release of FST does not have detailed documentation for production use._

##Working with the demo database##

###Storage mechanism###

The file path to the demo database is: "fst/fst_web/database/fst_demo.db". 
The demo database manager is Sqlite and the complete database is stored as one file. 
The database does NOT store documents, only links to documents on disk.

For demo installations, documents are saved in the folder "fst/fst_web/uploads". 
There are several subfolders for different kinds of legal documents. 

###Demo database###

The demo database comes with two users: admin and editor. 
A handfull of documents have been uploaded.
Some of them have already been published to the newsfeed.

_Note. Passwords are equal to user names out-of-the-box. 
We strongly recommend changing those passwords!_

###Resetting the demo database###

The deploy script "fst/deploy/restore_demo_db.sh" can be used to restore the demo database to it's original state.

The folder "fst_web/fs_doc/fixtures" contains some files with sample data. 
In particular, the file "exempeldata.json" is used as a fixture by the unit tests.
 