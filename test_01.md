# Самостоятельная работа 1

1. **Репозиторий** - это место, где хранятся и поддерживаются данные, чаще всего в виде файлов. Отличие от сетевой папки в том, что репозиторий имеет независимые друг от друга копии на каждом устройстве, поэтому не зависит от сервера. Сервер используется скорее для синхронизации этих копий между собой при необходимости.
2. Git выделяет следующие смысловые части в директории проекта:
- .git каталог - история всех файлов в репозитории + метаданные (самая важная часть)
- Working directory - текущая редактируемая версия репозитория (все файлы в каталоге репозитория кроме .git)
- Staging area - файлы, помеченные для фиксации изменений
3. Git автоматически считает, что все файлы в директории проекта находятся под версионным контролем, если они (или соответствующие маски) не занесены в файл .gitignore. Помимо этого, чтобы git сохранял изменения, надо добавлять файлы в индекс (`git add file_name`) перед коммитом (`git commit -m "commit comment"`). Само помещение под версионный контроль происходит непосредственно в момент коммита.
4. Показана вся история изменений в проекте, команда `git log --name-status`.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git log --name-status
commit b31e1103910ab6076b82a783d7c88172d35284f5 (HEAD -> master)
Author: Orlov Aleksei <orlovav@student.bmstu.ru>
Date:   Sun Mar 5 15:29:16 2023 +0300

    fixed error (issue #2)

M       iarray.py

commit 5fba6710e7c3f61a0b56eec28d016e98dfc2a591
Author: Orlov Aleksei <orlovav@student.bmstu.ru>
Date:   Sat Mar 4 19:47:58 2023 +0300

    error test added.

M       main.py

commit cd84d65759cc1028630c4d5572b82b214320d264
Author: Orlov Aleksei <orlovav@student.bmstu.ru>
Date:   Sat Mar 4 19:34:59 2023 +0300

    Initial version of program was added.

A       iarray.py
A       main.py

commit ed8a7c4a56ee3de19f05afd679f560484da93940
Author: Orlov Aleksei <orlovav@student.bmstu.ru>
Date:   Sat Mar 4 19:32:08 2023 +0300

    .gitignore was added.

A       .gitignore
```

5. На основании предыдущего вывода, можно сделать вывод, что чаще всего изменения вносились в файл `iarray.py` (и в `main.py`, но выбран первый).
6. Этот файл появился в ревизии `cd84d65759cc1028630c4d5572b82b214320d264`.
7. Последние изменения были внесены в ревизии `b31e1103910ab6076b82a783d7c88172d35284f5`.
8. Для сравнения этих ревизий используется команда `git diff rev1 rev2 -- filename`.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git diff ed8a7c4a56ee3de19f05afd679f560484da93940...b31e1103910ab6076b82a783d7c88172d35284f5 -- iarray.py
diff --git a/iarray.py b/iarray.py
new file mode 100644
index 0000000..ac4bb04
--- /dev/null
+++ b/iarray.py
@@ -0,0 +1,23 @@
+def get_max_pos(arr, n):
+  max = arr[0];
+
+  i = 1
+  j = 0
+  while (i < n):
+    if (arr[i] > max):
+      max = arr[i]
+      j = i
+    
+    i += 1
+
+  return j
+
+  
+def print_array(arr, n):
+  i = 0
+  while (i < n):
+    print(arr[i], end = " ")
+    i += 1
+  
+  print("")
+    
```

9. В предпоследней фиксации был изменен файл `main.py` (понятно из выдачи команды `git log --name-status`).
10. Чтобы изменить имя пользователя и/или его адрес электронной почты, нужно поменять config, команды: `git config --global user.name "Orlov Aleksei"`, `git config --global user.email "orlovav@student.bmstu.ru"`.
11. Создан файл `readme.txt`, содержащий цель работы, и помещен под версионный контроль.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ touch readme.txt
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ echo "Закрепление навыков работы с локальным репозиторием git" > readme.txt
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ cat readme.txt
Закрепление навыков работы с локальным репозиторием git
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git add readme.txt
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git status
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	new file:   readme.txt

aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git commit -m "readme.txt was added."
[master cf09f53] readme.txt was added.
 1 file changed, 1 insertion(+)
 create mode 100644 readme.txt
```

12. Добавлены комментарии к функциям в файле `iarray.py`. Добавлены фамилия, имя, номер группы на отдельной строке в файл `readme.txt`.
13. Чтобы посмотреть изменения в файлах, которые не находятся в индексе, нужно использовать команду `git diff`.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git diff
warning: CRLF will be replaced by LF in iarray.py.
The file will have its original line endings in your working directory
diff --git a/iarray.py b/iarray.py
index ac4bb04..916f740 100644
--- a/iarray.py
+++ b/iarray.py
@@ -1,4 +1,10 @@
 def get_max_pos(arr, n):
+  """
+  Функция, которая находит индекс максимального элемента в списке
+  :param arr: список
+  :param n: длина списка
+  :return: индекс максимального элемента
+  """
   max = arr[0];
 
   i = 1
@@ -14,6 +20,12 @@ def get_max_pos(arr, n):
 
   
 def print_array(arr, n):
+  """
+  Функция, которая печатает список на экран
+  :param arr: список
+  :param n: длина списка
+  :return:
+  """
   i = 0
   while (i < n):
     print(arr[i], end = " ")
diff --git a/readme.txt b/readme.txt
index 5edd88a..307b42e 100644
--- a/readme.txt
+++ b/readme.txt
@@ -1 +1,2 @@
 Закрепление навыков работы с локальным репозиторием git
+Орлов Алексей ИУ7-24Б
```

14. Все файлы помещены в индекс, команда: `git add .`.
15. Чтобы посмотреть изменения в файлах, которые находятся в индексе, нужно использовать команду `git diff --cached`.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git diff --cached
diff --git a/iarray.py b/iarray.py
index ac4bb04..916f740 100644
--- a/iarray.py
+++ b/iarray.py
@@ -1,4 +1,10 @@
 def get_max_pos(arr, n):
+  """
+  Функция, которая находит индекс максимального элемента в списке
+  :param arr: список
+  :param n: длина списка
+  :return: индекс максимального элемента
+  """
   max = arr[0];
 
   i = 1
@@ -14,6 +20,12 @@ def get_max_pos(arr, n):
 
   
 def print_array(arr, n):
+  """
+  Функция, которая печатает список на экран
+  :param arr: список
+  :param n: длина списка
+  :return:
+  """
   i = 0
   while (i < n):
     print(arr[i], end = " ")
diff --git a/readme.txt b/readme.txt
index 5edd88a..307b42e 100644
--- a/readme.txt
+++ b/readme.txt
@@ -1 +1,2 @@
 Закрепление навыков работы с локальным репозиторием git
+Орлов Алексей ИУ7-24Б
```

16. Все файлы удалены из индекса, команда `git reset`.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git reset
Unstaged changes after reset:
M	iarray.py
M	readme.txt
```

17. Чтобы файл `readme.txt` вернуть в исходное состояние, выполнена команда `git checkout -- readme.txt`.
18. Так как файл `readme.txt` теперь в исходном состоянии, зафиксировать его изменения невозможно (их нет). Чтобы зафиксировать изменения в оставшемся файле `iarray.py`, можно использовать команду: `git commit -a -m "comments for functions were added."` (Или по-другому: `git add iarray.py`, затем `git commit -m "comments for functions were added."`).

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git commit -a -m "comments for functions were added."
warning: CRLF will be replaced by LF in iarray.py.
The file will have its original line endings in your working directory
[master 08ba26a] comments for functions were added.
 1 file changed, 12 insertions(+)
```

19. Чтобы файлы с расширениями "exe" и "o" не "интересовали" git, необходимо добавить маски `*.exe` и `*.o` в файл .gitignore.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ echo "*.exe" >> .gitignore
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ echo "*.o" >> .gitignore
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ cat .gitignore
**/__pycache__/**
*.exe
*.o
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git commit -a -m "gitignore was changed."
[master 1ccc5a9] gitignore was changed.
 1 file changed, 2 insertions(+)
```

20. Удалить файл `readme.txt` из-под версионного контроля можно командой `git rm readme.txt`.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git rm readme.txt
rm 'readme.txt'
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git status
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	deleted:    readme.txt

```