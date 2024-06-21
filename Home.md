Welcome to the 21CER096 wiki!

# GIT COMMANDS:

git init
git add .
git add
git commit -m "Initial commit"
git remote add origin <remote_url>
git push -u origin main
git branch -M main
git checkout -b <branchname>



# GITHUB ACTIONS:

name: Hello

on: push

jobs:

hello:

runs-on: ubuntu-latest
steps:
  - name: Print HAI
    run: echo "HAi"
  
  - name: Create a file
    run: touch new.txt

  - name: List all directories again
    run: ls




