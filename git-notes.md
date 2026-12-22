*   a90e2b6 fix: resolve conflict in README
|\  
| * e12fe15 docs: change from conflict branch
* | 53ebbf1 docs: change from main
|/  
* ab2df33 docs: update readme in feature branch
* 97ed280 chore: initial commit
## Задание 35 (rebase -i)
- Команды: git rebase -i HEAD~3
- До: 3 коммита docs: rebase demo 1/2/3
- После: 1 коммит docs: rebase demo combined
- Вывод: squash объединяет коммиты, история становится чище.

## Задание 46 (stash)
- Команды: echo ... >> README.md; git stash; git stash list; git checkout ...; git stash pop; git status
- git stash list до pop: stash@{0}: WIP on level-3: ...
- git stash list после pop: (пусто)
- Что узнал: stash прячет незакоммиченные изменения, pop возвращает их и удаляет запись.

