Now that we are getting ready to release the Querypoint Debugger, it's time to control this repo's `master` branch to avoid surprises and make maintenance easier.

Here's a plan:

* Only commit 'fixes' to `master`. That is, each commit should start with 'Fixes #<an issue number>' followed by information about the fix.
* Commits should have a test case.
* For Bug fixes, this 'only fixes' system is just natural.
* New features should start with by adding an issue and creating a development branch.
* To commit a new feature, update `master` and rebase the development branch to `master`, 
     `git rebase master`
find the common ancestor:
     `git merge-base <dev-branch> master`
then squash 
     `git rebase -i <common-ancestor>`
* Merge or cherry-pick the single dev-branch commit on to master, test, commit with a message starting with 'Fixes #<the feature issue number>'