## A (quick) reminder of how to use github for our project.

If you don't have the projected cloned to your computer yet (for example the first time you go to get the code base) you'll need to clone the project to your computer. This means you're getting the remote (on github) copy of the project and downloading it to your computer.

1. Open terminal or git bash, cd to where you want to put the project.
2. The command is git clone https://github.com/dlesnef1/BookBuds.git

Now you have the code base, or you already did. There are now two scenarios you can be in. You either have a whole new task to do (for axosoft scrum board) or you are continuing to work on a task that you already started.

### A New Task

You have a task assigned to you on the Scrum board and would like to do it. The structure of our git repo is we have a master branch (a branch is just a line of commits or save points) which is the "final" copy of the project. Master is good work that should be made available to everyone; it is code you are sure works well. When you go to do a new task (from the scrum board) you don't and shouldn't work directly in master. Instead you make a branch off of master, do all of the work, and then merge the branch into master.

Pretend you have assigned to you a small task that you can complete in one sitting. Also you already cloned the project to your local machine, as described above.

1. Terminal/git bash and cd to the project on your local machine.
2. You should be on the master branch, to ensure this, type: git branch .You should see all of the branches on your local machine, if the starred branch isn't master, type: git checkout master
3. Ensure you have the most recent copy of master (if other people did good work that has been merged into master in the mean time, you should get it), type: git pull
4. Now let's make a branch off of master for this task assigned to you, the name of the branch is up to you, just make sure there's no spaces. Type: git checkout -b name-of-task
5. You are now working in this new branch you just created. IDEs like eclipse and Idea will automatically switch over to the git branch you're currently working on.
6. Go ahead and do your work now, creating save points a long the way (commits) as work is done. Remember this is just local on your machine, it won't affect anyone else yet
7. You're all done running (git add .) and (git commit -m "message") and ready to push this to github and let others use it. Type: git push origin name-of-task (name of task is whatever your branch is called)

Your branch is now on github. If go to github and your project, there's a dropdown of branches, yours should be in there next to master now.

### Working on a task

You had to stop and couldn't push because it wasn't ready. No problem, just jump to step 6 above, and work your way through.

### Merging the Branch into Master

So you pushed your branch to origin (github), think it's great, and want to merge it into master. Then everyone else can appreciate your work also. This can be done command line, but we actually want to do it on Github. The reason why is Code Reviews! All of your work should be code reviewed before it is merged into master.

1. Assume you already pushed your branch to github and are ready to merge it into master
2. On github in your project there's a "pull request" tab, click it.
3. New pull request, and set base to master and compare to your branch. This is basically saying I want to take the work from the branch you made and merge it into master.
4. The pull request should be made. Everyone can now view this pull request. If anyone goes to the pull request they'll see the work you did in green and can (and better) make comments on it. This makes people more accountable.
5. When everyone had a chance to comment, and changes were made, there's a button to merge the branch into master
6. (WAIT) what if a comment someone makes is a great point and you want to go chance it before merging into master. Well that is the whole point! Go back to your local code, make the change, git add ., git commit -m "message", git push origin name-of-task. The pull request should update automatically and now the merge into master can go down.

### Merge Conflicts

Not enough time to get into those.
