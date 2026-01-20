Commit A
Commit B
Commit E

git init

git add README.md
git commit -m "A"

git add README.md
git commit -m "B"

git checkout -b exp

git add README2.md
git commit -m "C"

git add README2.md
git commit -m "D"

git checkout main

git add README.md
git commit -m "E"

git merge exp

git add README.md
git commit -m "F"
