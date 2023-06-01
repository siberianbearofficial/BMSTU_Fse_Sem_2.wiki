# Лабораторная работа 1, вариант 2

## 2. Создание локального репозитория

Создан локальный репозиторий, команда: `git init`. Команда `ls -a`, чтобы проверить, что папка теперь непустая.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ ls -a
.  ..  .git
```

## 3. Подготовка к работе

Проверены имя пользователя и адрес электронной почты, команда: `git config --list`.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git config --list
user.email=orlovav@student.bmstu.ru
user.name=Orlov Aleksei
core.autocrlf=input
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
```

Исходный код программы из архива помещен в папку для выполнения лабораторной работы, команды: `pwd`, `ls -a`.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ pwd
/home/aleksei/Desktop/FSE_Labs/lab_01
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ ls -a
.  ..  .git  iarray.py  main.py
```

Программа успешно работает на тестовом примере, команда: `python3 main.py`.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ python3 main.py
0 5 3 8 
Max pos = 3
```

Создан файл .gitignore, команда: `touch .gitignore`. В файл .gitignore добавлено содержимое, команда: `echo "**/__pycache__/**" > .gitignore`. Проверка с помощью команды: `git status`.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.gitignore
	iarray.py
	main.py

nothing added to commit but untracked files present (use "git add" to track)
```

Файл .gitignore помещен под версионный контроль, команды: `git add .gitignore`, `git commit -m ".gitignore was added."`.

Программа (файлы main.py и iarray.py) помещены под версионный контроль, команды: `git add main.py iarray.py`, `git commit -m "Initial version of program was added."`.

## 4. Выполнение лабораторной работы

### 4.1. Назначение программы
Программа ищет индекс максимального элемента в списке.

### 4.2. Поиск ошибки и ее описание
Найден тест, на котором программа работает неверно: упорядоченный по невозрастанию список.
Тест оформлен как функция test_2(). Добавлен вызов этой функции сразу после старой тестовой процедуры. Запущена программа, команда: `python3 main.py`. Получена ошибка:

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ python3 main.py
0 5 3 8 
Max pos = 3
3 2 1 
Traceback (most recent call last):
  File "/home/aleksei/Aleksei/Programming/FSE_Labs/lab_01/main.py", line 37, in <module>
    main()
  File "/home/aleksei/Aleksei/Programming/FSE_Labs/lab_01/main.py", line 33, in main
    print("Max pos = " + str(get_max_pos(arr, n)))
  File "/home/aleksei/Aleksei/Programming/FSE_Labs/lab_01/iarray.py", line 12, in get_max_pos
    return j
UnboundLocalError: local variable 'j' referenced before assignment
```

Проанализированы изменения, команды: `git status`, `git diff`.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   main.py

no changes added to commit (use "git add" and/or "git commit -a")
```

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git diff
warning: CRLF will be replaced by LF in main.py.
The file will have its original line endings in your working directory
diff --git a/main.py b/main.py
index faaae64..40086da 100644
--- a/main.py
+++ b/main.py
@@ -10,6 +10,14 @@ def test_1():
   
   return arr, 4
 
+def test_2():
+  arr = list()
+  
+  arr.append(3)
+  arr.append(2)
+  arr.append(1)
+  
+  return arr, 3
 
 def main():
   arr, n = test_1()
@@ -17,7 +25,13 @@ def main():
   print_array(arr, n)
   
   print("Max pos = " + str(get_max_pos(arr, n)))
+  
+  arr, n = test_2()
+
+  print_array(arr, n)
+  
+  print("Max pos = " + str(get_max_pos(arr, n)))
 
 
 if __name__ == '__main__':
-  main()
\ No newline at end of file
+  main()
```

Изменения зафиксированы, команды: `git add main.py`, `git commit -m "error test added."`. Номер ревизии: `5fba6710e7c3f61a0b56eec28d016e98dfc2a591`.
Создан issue (#2), где описана ошибка и указан номер ревизии, в которой был добавлен тест, демонстрирующий наличие ошибки (5fba6710e7c3f61a0b56eec28d016e98dfc2a591).

### 4.3. Исправление ошибки
Исправлена ошибка: переменная `j` проинициализирована нулем перед циклом.
`j = 0`. Запущена программа, команда: `python3 main.py`. Ошибок не возникло.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ python3 main.py
0 5 3 8 
Max pos = 3
3 2 1 
Max pos = 0
```

Изменения проанализированы, команды: `git status`, `git diff`.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   iarray.py

no changes added to commit (use "git add" and/or "git commit -a")
```

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git diff
warning: CRLF will be replaced by LF in iarray.py.
The file will have its original line endings in your working directory
diff --git a/iarray.py b/iarray.py
index 00fef80..ac4bb04 100644
--- a/iarray.py
+++ b/iarray.py
@@ -2,6 +2,7 @@ def get_max_pos(arr, n):
   max = arr[0];
 
   i = 1
+  j = 0
   while (i < n):
     if (arr[i] > max):
       max = arr[i]
```

Изменения зафиксированы, команды: `git add iarray.py`, `git commit -m "fixed error (issue #2)"`.
Issue закрыт, в комментарии к нему описана суть сделанных изменений и указан номер ревизии, в которой ошибка была исправлена (b31e1103910ab6076b82a783d7c88172d35284f5)

### 4.4. Анализ истории

История изменений проанализирована, команда: `git log`.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_01$ git log
commit b31e1103910ab6076b82a783d7c88172d35284f5 (HEAD -> master)
Author: Orlov Aleksei <orlovav@student.bmstu.ru>
Date:   Sun Mar 5 15:29:16 2023 +0300

    fixed error (issue #2)

commit 5fba6710e7c3f61a0b56eec28d016e98dfc2a591
Author: Orlov Aleksei <orlovav@student.bmstu.ru>
Date:   Sat Mar 4 19:47:58 2023 +0300

    error test added.

commit cd84d65759cc1028630c4d5572b82b214320d264
Author: Orlov Aleksei <orlovav@student.bmstu.ru>
Date:   Sat Mar 4 19:34:59 2023 +0300

    Initial version of program was added.

commit ed8a7c4a56ee3de19f05afd679f560484da93940
Author: Orlov Aleksei <orlovav@student.bmstu.ru>
Date:   Sat Mar 4 19:32:08 2023 +0300

    .gitignore was added.
```

Если добавить параметр `--name-status`, к выдаче добавятся имена файлов, которые были изменены в каждом коммите. Чтобы анализировать историю не за весь период, можно использовать такие параметры, как, например, `--before` и `--after`. Сравнить две версии одного и того же файла, но разных ревизий, можно, добавив к команде `git diff` после двойного тире (--) путь к этому файлу. Например, чтобы сравнить две версии файла `main.py` (из ревизий `cd84d65759cc1028630c4d5572b82b214320d264` и `5fba6710e7c3f61a0b56eec28d016e98dfc2a591`), надо выполнить команду `git diff cd84d65759cc1028630c4d5572b82b214320d264 5fba6710e7c3f61a0b56eec28d016e98dfc2a591 -- main.py`


### 4.5. Работа с wiki в GitLab

**1. Как добавлять рисунки**

Чтобы добавить рисунок, нужно написать восклицательный знак (!), затем в квадратных скобках ([]) указать название для рисунка, а в круглых скобках () ссылку на него. Например, так:

```markdown
![Screenshot_from_2023-03-04_21-52-17](uploads/592481840c2e305ee381cf5a3b4625d8/Screenshot_from_2023-03-04_21-52-17.png)
```

**2. Как сделать оглавление**

Чтобы сделать оглавление, нужно после всех заголовков (на которые должны вести пункты оглавления) добавить по тегу:

```html
<a name="heading-name"></a>
```

В самом оглавлении ссылаться на добавленные якоря:

```markdown
[Heading Title](#heading-name)
```

**3. Как добавить ссылки для перехода между страницами wiki**

Чтобы добавить ссылку на другую (возможно, новую) страницу wiki, нужно написать:

```markdown
[Link Title](page-slug)
```

**4. Как писать комментарии**

Чтобы написать комментарий, нужно добавить конструкцию вида:

```markdown
[//]: # (This is a comment)
```

Вместо "This is a comment" может быть любой текст комментария.

**5. Стили оформления таблиц**

Таблицы обязательно требуют заголовок и настройки выравнивания (второй строкой). Выравнивание задаётся двоеточием (:). Колонки задаются вертикальными палками (|). Например, так:

```markdown
| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
```

Выглядеть такая таблица будет следующим образом:

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |