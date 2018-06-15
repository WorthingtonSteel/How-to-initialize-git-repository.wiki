Following these steps will result in the easiest way to initialize a git repository using GitHub. Utilizing the prerequisite software downloaded previously, this guide will use git (Git Bash shell), GitHub, Visual Studio Code. 

## Table of content
- [Create GitHub Repository](#create-github-repository)
- [Create Git Bash Entry](#create-git-bash-entry)


### Create GitHub Repository
Navigate to the WorthingtonSteel GitHub Organization page. Several tabs on the top will indicate the path you are on. Choose repository and click the green box that says "New". 

You will be greeted with the following page

![Create GitHub Repository](https://github.com/WorthingtonSteel/How-to-initialize-git-repository/blob/readme-updates/pictures/creating%20repository.PNG)

Be sure to initialize the repository as **Private**. 

### Create Git Bash Entry
First, create a new folder where it is conveniently located on your machine.
 
![Create new folder](https://github.com/WorthingtonSteel/How-to-initialize-git-repository/blob/readme-updates/pictures/create%20new%20folder.PNG)

Navigate to the folder and right click in the empty space and choose "Git Bash Here".

![Create Git Bash Here](https://github.com/WorthingtonSteel/How-to-initialize-git-repository/blob/readme-updates/pictures/create%20git%20bash%20here.PNG)

A blank Git Bash terminal will be displayed

![Blank git bash terminal](https://github.com/WorthingtonSteel/How-to-initialize-git-repository/blob/readme-updates/pictures/blank%20git%20bash%20screen.PNG)

- To initialize the repository `git init`
- Create a readme.md file `touch readme.md`
  - This will create a blank readme.md file. This is just used as a placeholder to push the folder to GitHub
- Add the readme.md file to the staging area ready to commit `git add .`
  - `git add .` adds **all** files to the staging area.
  - `git add readme.md` could be used if there are multiple files and only the readme.md needs to be pushed
- Option: check the status of the files in the staging area `git status`
- Initialize the first commit `git commit -m "enter text"`
![Git Bash up to git remote](https://github.com/WorthingtonSteel/How-to-initialize-git-repository/blob/readme-updates/pictures/git%20bash%20up%20to%20git%20remote.PNG)
- Add snapshots ready for versioning `git remote add origin https://github.com/WorthingtonSteel/REPOSITORY_NAME.git`
- Push or upload the commit to GitHub the master branch `git push -u origin master`

If normal commit procedure doesn't work. The SSH procedure may need to take place
- Go through steps on creating SSH key using [this](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) and [this](https://code.tutsplus.com/tutorials/quick-tip-how-to-work-with-github-and-multiple-accounts--net-22574)
- Remote the commit into GitHub using SSH key `git remote add origin git@github-USERNAME:WorthingtonSteel/REPOSITORY_NAME.git`
- Push the commit to the master branch on GitHub `git push -u origin master`

All the commands at once using HTTPS
```
touch readme.md
git init
git add readme.md
git commit -m "first commit"
git remote add origin https://github.com/WorthingtonSteel/usinghttps.git
git push -u origin master
```
All the commands at once using SSH - **must be on Open WiFi. Port 22 is blockED on LAN**
```
touch readme.md
git init
git add readme.md
git commit -m "first commit"
git remote add origin git@github-USERNAME:WorthingtonSteel/REPOSITORY_NAME.git
git push -u origin master
```