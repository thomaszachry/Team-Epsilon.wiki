####How to get repo down to pc
- `git clone https://github.com/thomaszachry/Team-Epsilon.git` (if want to get master branch)
- `git clone --branch my_branch https://github.com/thomaszachry/Team-Epsilon.git` (if want to get my_branch branch)

####How to create new branch
- `git checkout -b my_branch` (create a new branch named my_branch locally, and switch to it)
- `git push origin` (this will make the branch available on github page
)
####How to push updates to branch after modifying/adding the files locally
- `git add file_modified`
- `git commit -m "what is updated"`
- `git push origin my_branch` (replace 'my_branch' with 'master' if want to push directly to master )

####How to move file from a branch to master
- `git checkout master`
- `git checkout my_branch -- my_file`
- `git add my_file`
- `git commit -m "my_message"`
- `git push origin master`