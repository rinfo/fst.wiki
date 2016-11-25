## Code

Follow general [PEP 8](http://www.python.org/dev/peps/pep-0008/) conventions: 4 space indent, `CamelCase` classes, `lower_case_with_underscores` for functions, methods and variables, `UPPER_CASE_WITH_UNDERSCORES` for "constants" et cetera.

It's a good idea to check your code with flake8 ([[https://pypi.python.org/pypi/flake8]]) or similar tools.

## Version Control

### Workflow

FST use Git for version control. Work on the next release takes place on the `develop` branch. Official releases live on the  `master` branch. These branches are built nightly on Travis CI. Code on these branches should pass all automated tests. 

New features are worked on in feature branches. Such branches will either be merged with develop or abandoned. They are not guaranteed to be stable and should be shortlived.

Anyone with an active interest in FST should fork this project. Here is a Github guide describing how you can [create a copy of a project and keep collaborating with the original](https://guides.github.com/activities/forking/).

Contributors are encouraged to fork FST and  

This is the default setup used by [Git Flow](https://github.com/nvie/gitflow), which we use for development. Gitflow is not a requirement, it's just a simple tool to make the preferred kind of workflow easier.

### Release Names (Tags)

Follow the [Semantic Versioning](http://semver.org/) conventions.

### Settings for line-endings

See [Github Help: Dealing with line endings](http://help.github.com/dealing-with-lineendings/).

This means that *Windows* users should have this configured:

    $ git config --global core.autocrlf input

It is also recommended that Linux/OS X users have done this:

    $ git config --global core.autocrlf input
