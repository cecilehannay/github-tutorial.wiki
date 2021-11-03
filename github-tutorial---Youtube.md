Youtube Video:

[https://www.youtube.com/watch?v=RGOj5yH7evk](https://www.youtube.com/watch?v=RGOj5yH7evk)

# Some terminology

git / version control = way to track code changes

repo = folder where the project is kept

git = tool that tracks the changes over time

githib = website where we keep all our repo


# git commands

- clone -> bring a repo hosted somewhere (for instance on github) into a folder on your local machine
- add -> track your files and changes in git
- commit -> save your files in git
- push -> upload git to a remote repo (like github)
- pull -> download changes from remote repo to local machine

# github repo

repo = project that contains all my files for a specific project 

To create new repo:

![Screen Shot 2021-10-05 at 4 12 29 PM](https://user-images.githubusercontent.com/9723220/136109885-617a13f0-facc-4210-963e-2d09b3337c35.png)

Select: README, LICENSE, and .gitignore

(It is recommended that every repository include a README, LICENSE, and .gitignore)

### About README.md 

This is a file that describe what the project is about.

You can create the README.md file directly on github or you can create it locally. 

create a new repository on the command line
> echo "# demo-repo2" >> README.md
>
> git init
>
> git add README.md
>
> git commit -m "first commit"
>
> git branch -M main
>
> git remote add origin https://github.com/cecilehannay/demo-repo2.git
>
> git push -u origin main

push an existing repository from the command line
> git remote add origin https://github.com/cecilehannay/demo-repo2.git
>
> git branch -M main
>
> git push -u origin main

# Local repo

### To clone locally:

> git clone git@github.com:cecilehannay/github-tutorial.git

cd github-tutorial

The directory github-tutorial contains a file .git that contains all the changes recorded in the history of the repo. 

### Modify a file locally 

Edit README.md

> git status

shows the files that haven't been saved yet in the local repo (it can be files that have been modified 

> modified:   

or files that haven't been saved in the repo) 

> Untracked files: 

### stage the file *

> git add .

stage the files with git and they are ready to be committed.

### commit

> git commit -m "Modified the README.md on local repo" -m "Description of the change "
 
Now the changes is on the local repo

### push the changes on the remote repo (github)

Check what the origin is: 

> git remote -v 

returns
> origin  git@github.com:cecilehannay/github-tutorial.git (fetch)
>
> origin  git@github.com:cecilehannay/github-tutorial.git (push)

> git push origin master
Origin = the location of our git repo
Master = the branch we want to push to

TO avoid to add each time "origin master"

Enter the first time 

> git push -u origin master  

and after 

> git push 

# start a repo locally

To make a directory a git 

# Summary of workflow: 

![](![Screen Shot 2021-10-06 at 4 57 52 PM](https://user-images.githubusercontent.com/9723220/136294891-d4ac8506-2238-49f8-b4c7-c55056d7c99d.png))

# Git branching 

We are on the main branch. This is the default branch on the repo.
If only one branch, this will be the branch
 
![](![Screen Shot 2021-10-28 at 2 22 38 PM](https://user-images.githubusercontent.com/9723220/139330066-9c9c8d13-62b8-4939-be69-6974791b52b6.png))


If we are have several branches, it starts looking like a tree:

![Screen Shot 2021-10-28 at 2 26 21 PM](https://user-images.githubusercontent.com/9723220/139330513-690b0739-5e4e-4bec-a348-542d4712ecba.png)

Let's say we want to create a new branch called "feature branch"
At first the code will be exactly the same on the main branch and the feature branch.
But as we make changes on the feature branch, 
The other branch don't see each other. 
We want to have a feature branch to make our changes before bringing them back to the main branch. 

Very useful, for instance, if we have a bug on the main branch. 
We create another branch called the "hot fix branch" 
![](![Screen Shot 2021-10-28 at 2 30 34 PM](https://user-images.githubusercontent.com/9723220/139331221-42d20447-f77a-4a23-ad03-f728986db419.png))

Let's do an example:

I am a repo called demo-repo on gitub. I clone it locally

> git clone git@github.com:cecilehannay/demo-repo.git 

If I type: 

> git branch 

It will return
>  * main 

I show I only have one branch and the * shows that I am on that branch. 

To create a new branch 

> git checkout -b feature-readme-instructions

where 
feature-readme-instructions **is the name of the branch
-b means I am creating a new brancj 

> Switched to a new branch 'feature-readme-instructions'



### To switch between branch 

Use git checkout to switch between branches main 

> git checkout main

> git checkout  feature-readme-instructions

> git diff feature-readme-instructions main

push on the branch 
> git push 

If you get the error:

> You didn't specify any refspecs to push, and push.default is "nothing".

Try to use (-u is the same as --set-upstream)  

> git push --set-upstream origin feature-readme-instructions  

> git push -u origin feature-readme-instructions 

This gives a hint on how to create a pull request on github by giving the instructions 

A pull request is a request to have your code pulled into another branch, 

In our case we want to do a PR from the feature branch to the master branch 

Once the PR is merged, you generally delete your feature branch and switch to master branch. 


To merge PR go to github

![Screen Shot 2021-11-03 at 5 18 42 PM](https://user-images.githubusercontent.com/9723220/140232033-98c26f0f-9dfe-4178-a9db-cca855d547e2.png)

After doing the merge on github, go back to the branch 

> git checkout main
>
> git branch 
>
> git pull origin main 

Delete the branch

> git branch -d feature-readme-instructions


Often it is harder because there will be conflicts

Say I have done changes on the same line of README.md in the main branch and quick-test branch

Let's say I work on a branch called quick-test. I want to regularly merge the main branch with my quick-test branch to make sure I don't fall behind. 

> git merge main

But if I had conflict I will get the message

> error: Merging is not possible because you have unmerged files.
>
> hint: Fix them up in the work tree, and then use 'git add/rm <file>'
>
> hint: as appropriate to mark resolution and make a commit.
>
> fatal: Exiting because of an unresolved conflict.

Edit the file which there is conflict to resolve the conflict markers.

> git status
>
> git diff 
>
> git add README.md
>
> git commit -am "update my current branch with the main branch " 



# Define ssh keys if needed

Generate a key locally

> ssh-keygen -t rsa -b 4096 -C "hannay@ucar.edu"

+> this generates 2 keys private and public





