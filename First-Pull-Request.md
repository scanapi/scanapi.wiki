How to submit a pull request:

1. Make sure you have a [GitHub account](https://github.com/join)

1. Make sure you have [Git installed](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

1. [Fork the ScanAPI repository](https://guides.github.com/activities/forking/)

1. [Clone](https://docs.github.com/en/enterprise/2.13/user/articles/cloning-a-repository) your fork locally

1. Go into the folder

```bash
$ cd scanapi
```

1. Create a new branch

```bash
$ git checkout -b <issue_number>
```

1. [Run ScanAPI locally](https://github.com/scanapi/scanapi/wiki/Run-ScanAPI-Locally)

1. Make your changes!

1. [Test your changes](https://github.com/scanapi/scanapi/wiki/Run-ScanAPI-Locally#tests). Ensure that all tests passed and you have created the necessary ones for the changes you made.

1. Commit the changes

```bash
$ git commit -a -m "<commit_message>"
```

We try to follow these rules to write great commit messages: https://chris.beams.io/posts/git-commit/

1. Push your commit to GitHub

```bash
$ git push --set-upstream origin <issue_number>
```

1. Create the number of changes/commits you need and push them.

1. [Create a GitHub PR](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)

