--**How to create git repo ?**

STEP 1 : Create your project in your local.
STEP 2 : go the project root directory from git shell.

$ cd E:/exercise-services/  

STEP 3 : Initialize git repository

$E/exercise-services/:git init

**---How to create a branch ?**

$ git branch <barnch_name> 

**--How to view branches?**

$ git branch -a

**--How to view tracked and non-tracked files ?**

$ git status

**--How to  add specific non-tracked file?**

$git add <File_name>

**--How to add all the files from current directory ?**

$git add -A

  or

$git add .

**-- how to commit files to local repo ?**

$git commit -m "added sop for git demo"

**--How to switch to another branch /**

$git checkout <branch_name>

**--How to upload your existing git project to github**

STEP 1: go to you github account
STEP 2: Create new repository with your project name
STEP 3: Copy repository url
STEP 3: add you project to remote repository from git shell

$git remote add origin <repository_url>

  ex: $git remote add origin https://github.com/inayatm/exercise-services.git

STEP 4 : $git pull origin master

STEP 5 : $git push origin master

STEP 6: now refresh your browser git hub...you should be able to see all the files uploaded into github and others can clone it.







 


















 


