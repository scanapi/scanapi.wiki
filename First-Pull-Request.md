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
- [11. Bump the release candidate version](#11-bump-the-release-candidate-version)
- [12. Create a GitHub PR](#12-create-a-github-pr)
- [13. Update you branch if needed.](#13-update-you-branch-if-needed)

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

[Test your changes](https://github.com/scanapi/scanapi/wiki/Run-ScanAPI-Locally#tests). Ensure that all tests passed and you have created the necessary ones for the changes you made.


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

### 11. Bump the release candidate version

In the [pyproject.toml file](https://github.com/scanapi/scanapi/blob/master/pyproject.toml#L3), increment the `release-candidate` (rc) part of the version. 

For example, if the version is "2.0.1-rc.1", you need to change it to  "2.0.1-rc.2".

If there is no `release-candidate` part, you can add it and set as 1. For example: if the version is "2.0.1", you need to change it to "2.0.1-rc.1".

Commit and push your changelog and pyproject changes.

### 12. Create a GitHub PR

[Create a GitHub PR](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)

### 13. Update you branch if needed.

Make sure your branch is updated with master