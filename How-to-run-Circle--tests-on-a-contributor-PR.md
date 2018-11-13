**1)** Set up a remote for the contributor and check that it was created correctly.
 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `git remote add <contributor> git@github.com:<contributor>/code-dot-org.git`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `git remote -v` should output:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `<contributor>	git@github.com:<contributor>/code-dot-org.git (fetch)`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `<contributor>	git@github.com:<contributor>/code-dot-org.git (push)`

**2)** Make and push a local branch reflecting the contributor's branch, "feature-name".

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `git fetch <contributor>`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `git branch <contributor>_feature-name <contributor>/feature-name`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `git push -u origin <contributor>_feature-name`

**3)** Go to the CircleCI dashboard for the new branch
https://circleci.com/gh/code-dot-org/code-dot-org/tree/<contributor>_feature-name

**4)** You should see a "Not Run" build on that branch.  Open that build and click the "Rebuild" button to start a new build against the latest commit on that branch.

**5)** Build status shows up on the contributor's PR because Circle status checks are per-commit, not per-branch.