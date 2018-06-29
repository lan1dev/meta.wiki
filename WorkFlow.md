# To get help?

If you encounter smaller problems or have any questions, there should be someone on slack who can answer it at any time since we are so many.

However, if you encounter a larger problem which requires debugging, or if you want help from another developer because you feel like you dont have the time, in that case do the following:

1.  Push your feature branch (ex. feature/login) `git push origin feature/login`
2.  Create a new issue with a description of what you need help with and which branch it concerns.
3.  Set the label to "Help Wanted"

![helpwanted](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/helpissue.png 'helpwanted')

# Workflow

### Make sure that you are in the correct branch

Start by checking if you are in the correct branch (develop): `git branch`
If you aren't in the develop branch, make sure that you move to it: `git checkout develop`

### Fetch eventual changes

Start by making sure that there are no new changes remotely: `git pull`

### Select an issue to work with

Find an issue that you want to work with. Be sure to assign the issue to yourself so that two people don't unintentionally work on the same issue.

![assignissue](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/assignissue.png 'assignissue')

### Feture Branch

Create a new feature branch for what you intend to work with, e.g. `git checkout -b feature/login`

### Implementation

Work with the implementation and continously add changes to git.

- Show which files have changed: `git status`
- Show changes for a specific file: `git diff enExempelFil.js`
- Add a specific file in the next commit: `git add enExempelFil.js`
- Add all changes in the next commit: `git add .`
- Describe what the changes are: `git commit -m "Add login functionality"`
- Describe what the changes are - with summary: `git commit`

If you are interested in adding specific rows from a file to a commit, then it's easiest to do with a GUI tool, such as [GitKraken](https://www.gitkraken.com/)

Try to write commit messages that are relevant to the changes made, this makes easier to go back to an earlier commit if needed.

If you don't know what to write in your commit messages, see Erlang's [naming convention for commit messages](https://github.com/erlang/otp/wiki/writing-good-commit-messages).

### Testing

When the implementation is done, make sure to write tests and aim for approx. 80% test coverage. If you have your hands full with learning other stuff or if you just dont have the time to do them, then it's okay to skip them. But it's crucial that you create an issue with your pull request, mentioning that tests are missing.

![testcoverage](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/testcoverage.png 'testcoverage')

### Close issues by committing

Issues can (if you want) be closed by committing `git commit -m "Implement Login (close #1)"` where "close #1" tells GitHub that issue #1 shall be closed.

![closeissue](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/closeissue.png 'closeissue')

If you've already made your last commit but realize that you should have closed the issue with it, Then you can correct this by changing the last commit: `git commit --amend`

Closing issues when committing is recommended, this makes it easier to track which code changes are related to the specific issue.

### Fetch eventual changes

Fetch eventual changes that has occured in the main develop branch while you were working in your own branch.

`git checkout develop`

`git pull origin develop`

### Sync changes and fix merge conflicts

Sync changes into your branch and fix eventual merge conflicts.

`git checkout feature/login`

`git rebase develop`

### Run tests

Run the tests before you push to GitHub, this is to make sure that they all pass.

![runtests](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/runtests.png 'runtests')

### Pre-commit hook

A pre-commit hook will automatically run before a commit, which checks changes against Prettier and ESLint. An error will be shown if the code doesn't follow the rules and formatting of Prettier and ESLint, which needs to be fixed in order to perform the commit.

![precommit](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/precommit.png 'precommit')

### Push feature branch

Push your feature branch to GitHub: `git push origin feature/login`

### Pull Request

Create a pull request

![pullrequest](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/pullreq.png 'pullrequest')

### Code Review

Assign a code review to a lead developer (Johan, Francis, Beppe. @GitHub = JohanG2012, Beppek, fmenkes) and also one of the other developers, to make sure that everyone gets a chance to participate in giving code reviews.

When the code review is complete, it will either be merged in the develop branch or you might get comments and/or questions that needs to be addressed first.

![createpullrequest](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/createpullreq.png 'createpullrequest')

### Pipeline

When merging the code into the develop branch, it will pass through Continues Integration Pipeline which automatically checks all tests, linters etc. When cokplete, a "success" or "failure" message will be posted on Slack by the CI Bot. Therefore, keep an eye out on Slack to make sure that your build goes trough the pipeline.
