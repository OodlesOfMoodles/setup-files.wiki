:toc: 
:toc-title:
:toclevels: 99

# Table of Contents


### Branch Organization & Commiting

* Update your local moodle clone to the latest upstream code. This is easiest if you have done `git remote add https://github.com/moodle/moodle.git upstream`, then you can do `git pull upstream` on the branches you're fixing.
* Create a branch based on master (`git checkout master`, `git checkout -b MDL-12345_master`)
* Apply your fix to your branch and commit it with an appropriate message (Start with the issue number and area affected)
* Push your branch to github
* If you want to apply the fix to stable releases too, create a new branch for each (e.g. `git checkout MOODLE_30_STABLE`, `git checkout -b MDL-12345_30_STABLE`), cherry pick your change (git cherry-pick --no-commit MDL-12345_master), make any changes necessary and commit.
* Push your additional branch to github
* On the tracker issue, set the "Pull from Repository" to your GitHub repository (e.g https://github.com/ChocLawrence/moodle.git)
* Set "Pull master branch" to "MDL-12345_master"
* Set "Pull Master Diff URL" to the GitHub URL that shows your branch diffed against moodle's master branch.  If you've done this right, viewing your branch on GitHub should give you this link.  Otherwise, it's something like https://github.com/moodle/moodle/compare/master...ChocLawrence:MDL-12345_master or https://github.com/moodle/moodle/compare/MOODLE_30_STABLE...ChocLawrence:MDL-12345_30_STABLE
* At some point, you may get a message saying the upstream branch has been updated and you should rebase.  In this case, you want to do something like:

    `git fetch upstream`

    `git checkout MDL-12345_master`

    `git rebase upstream/master`

    `git push --force origin MDL-12345_master` (where origin is your remote github repository)

### Sprint Planning

Please See:

[Planned Meetings](https://github.com/OodlesOfMoodles/setup-files/wiki/4.-Communication#21-scrum-meetings)

### Working Tickets

### Creating a Jira Issue

