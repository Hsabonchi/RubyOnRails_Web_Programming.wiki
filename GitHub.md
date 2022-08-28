* How to update your local Branch [Stsck Overflow Tutorail](https://stackoverflow.com/questions/15745045/how-do-i-resolve-git-saying-commit-your-changes-or-stash-them-before-you-can-me).

* Sync with remote repo [How to keep a branch synchronized](https://stackoverflow.com/questions/16329776/how-to-keep-a-branch-synchronized-updated-with-master).

* Create a new branch off the main [Stsck Overflow ](https://stackoverflow.com/questions/4470523/create-a-branch-in-git-from-another-branch)

***

> * [Git tutorial 1](https://devconnected.com/how-to-switch-branch-on-git/)
> * [Git tutorial 2](https://learngitbranching.js.org/)
> * [Git tutorial Berkeley ](https://inst.eecs.berkeley.edu/~cs61b/fa19/docs/using-git.html).
> * [Git tutorial remove files -1 How to delete a file from a Git repo ](https://www.youtube.com/watch?v=1LEDY1S8FSc).
> * [Git tutorial remove files -2](https://www.youtube.com/watch?v=T8E6gT0oaDI).

` How to pull a specific file from staging. 
 * git checkout package-lock.json
 * git pull origin main
 * npm install
</pre>
`

<pre>
git checkout main
git pull origin main
git checkout staging
git reset --hard origin/main
git push origin staging --force
</pre>