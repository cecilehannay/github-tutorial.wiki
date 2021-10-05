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

If don't select README.md and it will give instructions 

Quick setup — if you’ve done this kind of thing before
or	
https://github.com/cecilehannay/demo-repo2.git
Get started by creating a new file or uploading an existing file. 
We recommend every repository include a README, LICENSE, and .gitignore.

…or create a new repository on the command line
echo "# demo-repo2" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/cecilehannay/demo-repo2.git
git push -u origin main

…or push an existing repository from the command line
git remote add origin https://github.com/cecilehannay/demo-repo2.git
git branch -M main
git push -u origin main

…or import code from another repository
You can initialize this repository with code from a Subversion, Mercurial, or TFS project.







 

