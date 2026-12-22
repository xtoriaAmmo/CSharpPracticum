*   a90e2b6 fix: resolve conflict in README
|\  
| * e12fe15 docs: change from conflict branch
* | 53ebbf1 docs: change from main
|/  
* ab2df33 docs: update readme in feature branch
* 97ed280 chore: initial commit
tag v1.0.0
Tagger: xtoriaAmmo <rigerm2005@gmail.com>
Date:   Tue Dec 22 12:59:54 2026 +0300

Release v1.0.0

commit a1db656771ec05239f7c7c3275f13f826665a9cb
Author: xtoriaAmmo <rigerm2005@gmail.com>
Date:   Tue Dec 22 12:48:40 2026 +0300

    Feature/task 35 (#1)
    
    * feat: task 35 - add git advanced task stub
    
    * docs: task 35 - describe level 2 in readme

diff --git a/README.md b/README.md
index 34f05d2..9b41b01 100644
--- a/README.md
+++ b/README.md
@@ -3,3 +3,4 @@ feature branch
 <<<<<<< HEAD
 
 >>>>>>> conflict-branch-2
+Level 2 description
diff --git a/Task35.cs b/Task35.cs
new file mode 100644
index 0000000..01576ab
--- /dev/null
+++ b/Task35.cs
@@ -0,0 +1 @@
+// stub for task 35
diff --git a/git-notes.md b/git-notes.md
index 3ac6958..8453b41 100644
--- a/git-notes.md
+++ b/git-notes.md
@@ -1 +1,7 @@
-# Git notes
+*   a90e2b6 fix: resolve conflict in README
+|\  
+| * e12fe15 docs: change from conflict branch
+* | 53ebbf1 docs: change from main
+|/  
+* ab2df33 docs: update readme in feature branch
+* 97ed280 chore: initial commit

## Задание 49 (reflog)
Коммит потерян через reset --hard HEAD~1 и восстановлен через reflog (git reset --hard $HASH).

## Задание 50 (bisect)
Найден первый плохой коммит: docs: bisect demo 6. Использовал git bisect start/bad/good и grep для проверки BUG.
