How to submit a pull request:

- [1. Create a GitHub Account](#1-create-a-github-account)
- [2. Install Git](#2-install-git)
- [3. Fork the Project](#3-fork-the-project)
- [4. Clone your Fork](#4-clone-your-fork)
- [5. Create a New Branch](#5-create-a-new-branch)
- [6. Run ScanAPI locally](#6-run-scanapi-locally)
- [7. Make your changes](#7-make-your-changes)
- [8. Test your changes](#8-test-your-changes)
- [9. Commit and push your changes](#9-commit-and-push-your-changes)
- [10. Add changelog entries](#10-add-changelog-entries)
- [11. Create a GitHub PR](#12-create-a-github-pr)
- [12. Update you branch if needed.](#13-update-you-branch-if-needed)

### 1. Create a GitHub Account

Make sure you have a [GitHub account](https://github.com/join)

### 2. Install Git

Make sure you have [Git installed](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

### 3. Fork the Project

[Fork the ScanAPI repository](https://guides.github.com/activities/forking/)

### 4. Clone your Fork

[Clone](https://docs.github.com/en/enterprise/2.13/user/articles/cloning-a-repository) your fork locally

### 5. Create a New Branch

Go into the ScanAPI folder:

```bash
$ cd scanapi
```

And create a new branch:

```bash
$ git checkout -b <issue_number>
```

### 6. Run ScanAPI locally

[Run ScanAPI locally](https://github.com/scanapi/scanapi/wiki/Run-ScanAPI-Locally)

### 7. Make your changes

Make your changes!

### 8. Test your changes

First, please make sure that you have created the necessary tests for every new change you made.

For testing, we use [pytest][pytest] and [pytest-it][pytest-it]. If you are not familiar with these tools, please take a quick look at their official docs, it might help you:
- [pytest][pytest]
- [pytest-it][pytest-it]

Second, [run all the tests](https://github.com/scanapi/scanapi/wiki/Run-ScanAPI-Locally#tests) and make sure that they all passed.

**PRs will not be merged if there is any test missing or failing.**

### 9. Commit and push your changes

Commit the changes:

```bash
$ git commit -a -m "<commit_message>"
```

We try to follow these rules to write great commit messages: https://chris.beams.io/posts/git-commit/

Push your commit to GitHub

```bash
$ git push --set-upstream origin <issue_number>
```

Create the number of changes/commits you need and push them.

### 10. Add changelog entries

[Add a CHANGELOG entry](https://github.com/scanapi/scanapi/wiki/Changelog)

### 11. Create a GitHub PR

[Create a GitHub PR](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)

### 12. Update your branch if needed.

Make sure your branch is updated with master

[pytest-it]: https://pypi.org/project/pytest-it/
[pytest]: https://docs.pytest.org/en/stable/