# Checking Git version
git --version

# change username
git config --global user.name ‘PromptEngineer48’

# change email
git config --global user.email 'promptengineer48@gmail.com'

# initialize repo
git init

git status # to see the status of your code

git log # to see the log history

# how to restore
git checkout 'name of the commit'

# return to main
git checkout master

# if there are any changes done in the detached head, and you want to discard then
git checkout -f master

# create a branch 
git branch feature-branch

# switch to branch
git checkout feature-branch

# create and switch directly
git checkout -b feature-branch

# make sure you navigate to the proper head before creating a branch