If you have any questions on anything below, ask Colton.  Especially things that change the server-side code -- if you jack up your local copy, that's easier to fix than things you've pushed to server.

To clone the repo:

    git clone git@github.com:basepi/akintu

To switch branches:

    git checkout <branch>
    git checkout master
    git checkout dev

Pulling from the server is a little bit more complex.  The command `git pull <remote> <branch>` is actually doing a `git fetch <remote>` and then `git merge <remote>/<branch>`.  Basically, to pull the latest changes from `dev` into your current branch (whether your current branch is `dev` or another branch) you would use:

    git pull origin dev

To create a new branch (for a new feature, or to tinker, or for any reason you want -- branches are cheap!), use the following commands:

    git branch <newbranch>
    git checkout <newbranch>

To merge the changes from one branch to another, checkout the branch you want to merge into (the one you want to CHANGE).  Then call `git merge <branch>` using the branch you want to merge FROM.  For example, say I have a feature branch called `combat_anim` where I have been working on the combat animation.  It's now done and I want to merge it into `dev`.  First, I'd call `git pull origin dev` to make sure I have all of the latest `dev` changes in my feature branch, and make sure that's all working.  Then I'd switch to `dev` and merge with the following commands:

    git checkout dev
    git merge combat_anim

Now `dev` has all the commits from my feature branch, and I can delete it:

    git branch -d combat_anim

Using a lower-case -d flag makes it so it will check to make sure everything from that branch is in another branch.  If not, it will complain.  Using -D will delete the branch no matter what.

Now, say I was developing on a feature branch, and wanted to share the code (before it was complete).  First I switch to that branch, then use:

    git push origin <branch>

This is also how I push new versions of `dev`:

    git push origin dev

If push every complains, then do a `pull` first.  If it still complains, ask Colton.

To delete a feature branch from github (because it's done or deleted or whatever), use:

    git push origin :<branch>

Note that the branch will be GONE, so use carefully.  Basically, you're telling the server to push from NOTHING to <branch>.  You can use that colon in a few different ways to mess with branches on the server -- you probably won't need to, but Colton can give more details if you're interested.

To stage changes for commit, use `git add` (the last example shows how to just add your current directory -- it will add everything below it recursively, too):

    git add blah.py
    git add *.py
    git add .

To commit changes that have been staged, use `git commit` (the -v adds the diff to your commit-editing screen, so you can see the changes that will be committed):

    git commit
    git commit -v

If you learned about `git commit -m` then unlearn it.  You should always let it bring up your editor and write your commit message that way, because it shows useful information that will help prevent "oops" commits, and allows you to write multi-line commit messages.

A shortcut to add and commit files that have already been added to source control previously is the `-a` flag on `git commit`.  The following command will do `git add` and `git commit` for all files which were committed previously but have now been changed:

    git commit -a

Have fun!