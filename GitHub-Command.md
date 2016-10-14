####How to get repo down to pc
- `git clone https://github.com/thomaszachry/Team-Epsilon.git` (if want to get master branch)
- `git clone --branch my_branch https://github.com/thomaszachry/Team-Epsilon.git` (if want to get my_branch branch)

####How to create new branch
- `git checkout -b my_branch` (create a new branch named my_branch locally, and switch to it)
- `git push origin` (this will make the branch available on github page)

####How to push updates to branch after modifying/adding the files locally
- `git add file_modified` (will add the files that added/changed to list that will be uploaded)
- `git commit -m "what is updated"` (just a friendly message)
- `git push origin my_branch` (upload to github page in my_branch branch )

####How to move file from a branch to master
- `git checkout master` (switch to branch master)
- `git checkout my_branch -- my_file`
- `git add my_file`
- `git commit -m "my_message"`
- `git push origin master`