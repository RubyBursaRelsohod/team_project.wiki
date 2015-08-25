* `git branch -a`                                               #show all branches
* `git log --oneline`                                           #show log without context
* `git reset --hard HEAD~1`                                     #remove last commit
* `git reset --hard <sha1-commit-id>`                           #remove commit by sha-id
* `git reset --hard HEAD~1 && git push origin HEAD --force`     #remove last pushed commit
* `git config -l `                                              #show config from global + system + local
* `git merge source_branch`                                     #merge from source branch to current
* `git merge commit-id-from-source_branch`                      #merge from commit of source branch to current
* `git log --graph --decorate`                                  #show color log as graph
* `git push -f `                                                #“forced push” and overwrites the branch on the server. That is very dangerous when you are working in team.
* `git branch -D <branchName>`                                  #remove local branch
* `git push origin --delete <branchName>`                       #remove remote branch
* `git push origin :<branchName> `                              #remove remote branch
* `git stash`                                                   #Команда позволяет сохранять локальные незакоммиченные изменения, сбрасывая при этом состояние рабочей копии до HEAD’а.
* `git stash list`                                              #посмотреть, что у вас есть припрятанного
* `git stash apply`                                             # применить последнюю спрятанную работу
* `git stash apply --index`                                     #  команда попытается применить изменения в индексе
* `git stash apply stash@{2}`                                   # применить конкретную спрятанную работу
* `git stash drop`                                              # удалить спрятанное
* `git stash pop`                                               # применить спрятанные изменения и сразу же удалить их из стека
* `git update-index --assume-unchanged <file>`                  # чтобы перестать следить за файлом
* `git update-index --no-assume-unchanged <file>`               # чтобы вернуть всё взад