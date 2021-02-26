## 1. git clone from vnpy:
### git clone https://github.com/vnpy/vnpy.git
## 2. Change origin of vnpy to my own respository:
### $ git remote rename origin upstream
### $ git remote add origin http://github.com/handsomehu/vnpy192.git
### $ git fetch upstream
## 3. get ride of master from vnpy 2.0:
### git branch -D master
### git checkout --orphan master
### git rm -rf *
### touch testfile.txt
### git add/commit/push
## 4. :create branch for 192 and merge to master:
### git checkout -b v192 upstream/v1.9.2-LTS
### git checkout master
### git merge v192
## 5. : merge my change from 190 and resolve the confilict:
### git remote add my190 http://github.com/handsomehu/vnpy.git
### git checkout master
### git merge my190/master
### git mergetool
## 6. : update the change to server:
### git add/commit/push
