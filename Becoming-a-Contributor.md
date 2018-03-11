:toc: 
:toc-title:
:toclevels: 99

# Quick Links

### Sprint Planning

Our planned meeting time can be found at:

https://github.com/OodlesOfMoodles/setup-files/wiki/Our-Process#11-sprint-planning[Planned Meetings]

_When planning we roughly estimate 1 story point to equal 1 man hour of work._

### Setting up Your Development Environment 

Our setup documentation can be found https://github.com/OodlesOfMoodles/setup-files/wiki/Virtual-Machine-Setup[here]

### Branch Organization & Commiting

* Start by cloning the OodlesOfMoodles Respository: `git@github.com:OodlesOfMoodles/moodle.git`
* Update your local moodle clone to the latest upstream code. This is easiest if you have done `git remote add https://github.com/moodle/moodle.git upstream`, then you can do `git pull upstream` on the branches you're fixing.
* Create a branch based on master (`git checkout master`, `git checkout -b MDL-12345_master`)
* Apply your fix to your branch and commit it with an appropriate message (Start with the issue number and area affected)
* Push your branch to github
* If you want to apply the fix to stable releases too, create a new branch for each (e.g. `git checkout MOODLE_30_STABLE`, `git checkout -b MDL-12345_30_STABLE`), cherry pick your change (git cherry-pick --no-commit MDL-12345_master), make any changes necessary and commit.
* Push your additional branch to github
* At some point, you may get a message saying the upstream branch has been updated and you should rebase.  In this case, you want to do something like:

    git fetch upstream
    git checkout MDL-12345_master
    git rebase upstream/master
    git push --force origin MDL-12345_master (where origin is your remote github repository)

### Working Tickets

* Once you have the repository configured pick a ticket from our https://oodlesofmoodles.atlassian.net/secure/RapidBoard.jspa?rapidView=1&projectKey=OOD&view=planning.nodetail[Issue Tracker] for the current Sprint
* Move the ticket to "In Progress" and don't forget to track time.
* We adhere to the Moodle coding guidlines which can be found https://docs.moodle.org/dev/Coding_style[here]
* Upon completion create a comment of the pull request on the ticket and move it to "Done".

