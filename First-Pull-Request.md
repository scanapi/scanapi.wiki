How to submit a pull request:

- Make sure you have a [GitHub account](https://github.com/join)

- Make sure you have [Git installed](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

- [Fork the ScanAPI repository](https://guides.github.com/activities/forking/)

- [Clone](https://docs.github.com/en/enterprise/2.13/user/articles/cloning-a-repository) your fork locally

- Go into the ScanAPI folder:

```bash
$ cd scanapi
```

- Create a new branch:

```bash
$ git checkout -b <issue_number>
```

- [Run ScanAPI locally](https://github.com/scanapi/scanapi/wiki/Run-ScanAPI-Locally)

- Make your changes!

- [Test your changes](https://github.com/scanapi/scanapi/wiki/Run-ScanAPI-Locally#tests). Ensure that all tests passed and you have created the necessary ones for the changes you made.

- Commit the changes

```bash
$ git commit -a -m "<commit_message>"
```

We try to follow these rules to write great commit messages: https://chris.beams.io/posts/git-commit/

- Push your commit to GitHub

```bash
$ git push --set-upstream origin <issue_number>
```

- Create the number of changes/commits you need and push them.

- [Add a CHANGELOG entry](https://github.com/scanapi/scanapi/wiki/Add-a-CHANGELOG-entry)

- Bump the release candidate version

In the [pyproject.toml file](https://github.com/scanapi/scanapi/blob/master/pyproject.toml#L3), increment the `release-candidate` (rc) part of the version. 

For example, if the version is "2.0.1-rc.1", you need to change it to  "2.0.1-rc.2".

If there is no `release-candidate` part, you can add it and set as 1. For example: if the version is "2.0.1", you need to change it to "2.0.1-rc.1".

- [Create a GitHub PR](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)

- Make sure your branch is updated with master