### Starting with GitHub and Project Setup
* In order to show the entire Git workflow, including the remote and local sides.
* We will starting with GitHub, by creating a repository there and then making a copy of that repository on our local system and finally, synchronizing our changes back up to GitHub.
* There are several Git hosting services. GitHub is by far the most popular.

### Configuration, Clone, and Git Basic Workflow
* To check git version
`> git version`

* To set user name.
`> git config --global user.name "Ganesh Khutwad"`

* To set user email.
`> git config --global user.email "gkhutwad@git.training"

* To list the configuration.
`> git config --global --list`

* To get a copy of repository on local system.
`> git clone [repository_url_link]`

* To check status of the branch
`> git status`

* Untracked File
> Untracked file is just a file in our working directory that hasn't been added to Git yet.
> Our change, that is our new file, is in our working directory.

* To add untracked file to git
`> git add [file_name]`
After this git tells us there is new file in staging area.
We can back out the change from the staging area and not impact Git's history in any way.
The staging area is designed to allow you to build up several related changes, so they can be committed as a single, atomic, unit.

* To commit
`git commit -m ["add commit msg"]`
> After this if we check git status, it tells us that we are back in a clean working directory state and there our master branch is ahead of "origin/master" by 1 commit.
> Now, the new file has been moved from the staging area into the local repository.
> Till the commit stage, everything is local on our system, it means our change is not yet on Github (remote).

* To push local changes on remote repository (Github)
`> git push origin master`
> Here, master refers to our default and only branch in the repository.
> Since, we are making changes on repository on Github, need credentials.
