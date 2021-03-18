```markdown

Git global setup
git config --global user.name "Bonsang"
git config --global user.email "bonsang.gu@gmail.com"

Create a new repository
git clone https://gitlab.com/arcturus9/test03.git
cd test03
touch README.md
git add README.md
git commit -m "add README"
git push -u origin master

Push an existing folder
cd existing_folder
git init
git remote add origin https://gitlab.com/arcturus9/test03.git
git add .
git commit -m "Initial commit"
git push -u origin master

Push an existing Git repository
cd existing_repo
git remote rename origin old-origin
git remote add origin https://gitlab.com/arcturus9/test03.git
git push -u origin --all
git push -u origin --tags

```
