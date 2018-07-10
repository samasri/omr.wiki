# Background
While virtualizing the CodeGenerator hierarchy I ran into some errors and had to submit many commits to fix them (after submitting the PR). Also, the PR stayed open for a long time and changes were made to the files I was editing, so merge conflicts appeared and I had to rebase to solve them. When using `git rebase upstream master`, I had two problems:
1. I would get a branch that is unsynched with my fork, since the upstream had changes that are not done on my fork.
2. After solving problem (1) with `git pull` [from my fork master branch], I end up having all the history of commits, done by me and others on the master branch, in the PR history.

# Solution
In order to rebase successfully without getting irrelevant commits in the PR history, the following commands should be executed:
* `git remote add upstream [Link to parent repo]` (in my case it was: https://github.com/eclipse/omr.git)
* `git fetch upstream`
* `git checkout [Branch name where PR is originated from]` (in my case it was: Virtualizing-CodeGenerator)
* `git rebase -i upstream/master` This initiates the interactive rebase. After executing this command, a list of commits will appear in the default text editor. The commits that need to be kept should be prefixed by `pick` whereas the commits that need to be discarded should be prefixed by `drop` instead of `pick`. After that make sure to save and close the file. The commits that are chosen here will be reapplied after all the commits in upstream/master.

To elaborate, before rebasing commits would be as follows: 

<img src="https://github.com/samasri/omr/blob/master/tools/compiler/OMRStatistics/doc/resources/Rebase-Before.png" width="600">

After rebasing, commits would become connected as follows: 

<img src="https://github.com/samasri/omr/blob/master/tools/compiler/OMRStatistics/doc/resources/Rebase-After.png">

* The commits will now be applied consecutively till one commit produces a conflict. Conflicts should be solved manually, the file should then be added using `git add`, and then `git rebase --continue` should be executed allowing git to continue the rebase.
* `git push -f origin [Branch name where PR is originated from]` Lastly, we force git to push the new history of the branch, even if it conflicts with the older history, which changes the history of the PR.