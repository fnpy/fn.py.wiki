
 - [Preface](#preface)
 - [Contribution Guide](#contribution-guide)


## Preface

The fn.py project is an active fork of [kachayev's fn.py](https://github.com/kachayev/fn.py). Several efforts were made to continue developing the original repository, but after 2 years of reported bugs and unapproved pull requests with it was time to move on.

Kachayev's original goal for `fn.py` was an implementation of missing functional programming features in Python. The fn.py team echoes this intent by maintaining the currently provided features and building out new features for the FP Python community.


## Contribution Guide

The process for contributing to fn.py is as follows:

 - Find/create an issue for a bug/feature
 - Fork `fn.py`, make any changes you feel necessary
     + It's awesome if you [reference](https://github.com/blog/957-introducing-issue-mentions) the Github issue in your commits
     + Don't forget to write tests for any new code or modify tests for any modified code!
 - Create a [pull request](https://help.github.com/articles/creating-a-pull-request/) back to `fn.py`

### Style

The [PEP-8](https://www.python.org/dev/peps/pep-0008/) style guide should be used with the following additions:

  - Limit all lines to a maximum of *99* characters.
  - `import` statements should follow the [Reddit import style](https://github.com/reddit/reddit/wiki/PythonImportGuidelines)
  - When in doubt, use the [Zen of Python](https://www.python.org/dev/peps/pep-0020/)
