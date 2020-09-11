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

- [Create a GitHub PR](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)