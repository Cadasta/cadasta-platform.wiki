The `master` branch contains deployable code only. **Never directly commit and push anything to `master`.**

We follow a straightforward workflow when contributing new code:

1. Create a new branch from `master`. Choose a name that provides some information about what you are working on, e.g.:

  - For new features: `new-feature/organizations`
  - For bug fixes: `bugfix/123-archiving-projects`, where `123` indicates the issue ID on GitHub if one exists.

2. Commit you additions to that branch. 

3. Create a pull request once you have completed and tested your work.

4. The team will review your contributions and eventually merge your work into `master`.

## Creating pull requests

Before you create a PR, please do the following:

1. Pull the latest changes from GitHub to your working copy.
2. Rebase your topic branch onto the latest master.
3. Resolve any merge conflicts and ensure that everything still works.
4. Do an interactive rebase to squash the commits on your topic branch into one.
5. Do a force push to update your topic branch on GitHub.

Then you can create a PR.

There are two bits to this, one mandatory and one that makes life much more pleasant later on.  Rebasing onto the latest master and checking everything is mandatory.  No PR that has merge conflicts or fails any tests will pass review without very good reason.  Squashing commits into one is something that makes the history of the repository much more manageable -- in six months time, you won't care exactly what individual steps you took to perform a task, and in the log (and any graphical tools you use) you can see a lot more history if "little" commits are squashed.
