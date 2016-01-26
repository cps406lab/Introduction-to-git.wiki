 Welcome to the Introduction-to-git wiki!

### Create a student github account
It will take few days to create. However, you will be able to create 5 private repos (which you can not with a free account)

To create a student account, [Click here](https://education.github.com/)

### Download and install git in your computer
[Click here to download](http://git-scm.com/downloads)

### Complete the git challenge 
Get a basic idea about how git works by completing all the challenges from [here](https://try.github.io/levels/1/challenges/1) (it will only take 15-20 minutes)

### Some basic git commands

**You can use terminal on mac and git-bash on windows**
#### To set your name and email
```
git config --global user.name “John Doe”
git config --global user.email johndoe@ryerson.ca
```
#### To initialize a local repository
Go to your project directory
```
git init
```
#### To put your local repo in github
```
git remote add origin <remote repository URL>
```
#### To create a local copy of a remote repo
```
git clone <url>
```
#### To set your favorite text editor
```
git config --global core.editor notepad
```
#### To add a file
```
git add <filename>
#To add all files
git add .
```
#### To commit 
```
git commit -m "put your commit message here"
```
##### To view status of the current files in your repo
```
git status
```
#### To retrieve the changes from remote
```
git pull origin master
```
#### To upload your changes (after add & commit)
```
git push origin master
```
