# Welcome to the polidrev_react wiki!

## git памятки
Git настройки пользователя: 
```bash
git config --global user.name "domovikx" 
git config --global user.email "domovikx@gmail.com"
```
памятки команд: 
```bash
git stash save "name_stash" 
git stash list 
git stash apply stash@{n}
```
```bash
git checkout -b name_branch
git add . 
git commit -m "name_commit" 
git push|pull upstream|origin name_branch
git fetch name_branch
```
темы коммитов: feature / bugfix / techdebt / unittests 

```bash
git merge --squash name_branch
git remote -v 
```
откатить и перезаписать: 
```bash
git reset --soft HEAD^ 
git reset --soft HEAD~1 
git commit -m "name_commit" 
git push --force-with-lease origin name_branch 
git push -f origin name_branch
```
настройка origin/upstream 
```bash
git remote -v (настройка) 
origin ssh://any.git (fetch) 
origin ssh://any.git (push) 
upstream ssh://any.git (fetch) 
upstream ssh://any.git (push) 
git remote set-url origin ssh://any.git 
git remote add upstream ssh://any.git 
git remote remove origin 
git remote rename
git remote set-url origin https://github.com/Domovikx/vue_crm.git 
git remote add upstream https://github.com/ChupilinGroup/vue_crm.git`
```