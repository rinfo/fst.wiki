## Code

Follow general [PEP 8](http://www.python.org/dev/peps/pep-0008/) conventions (4 space indent, `CamelCase` classes, `lower_case_with_underscores` for functions, methods and variables, `UPPER_CASE_WITH_UNDERSCORES` for "constants").

## Version Control

### Workflow

Work takes place in the `develop` branch. Stable releases are merged to `master`. These is the default setup used by [Git Flow](https://github.com/nvie/gitflow), which we ourselves use for development.

### Release Names (Tags)

Follow the [Semantic Versioning](http://semver.org/) conventions.

### Settings for line-endings

See [Github Help: Dealing with line endings](http://help.github.com/dealing-with-lineendings/).

This means that *Windows* users should have this configured:

    $ git config --global core.autocrlf input

It is also recommended that Linux/OS X users have done this:

    $ git config --global core.autocrlf input
