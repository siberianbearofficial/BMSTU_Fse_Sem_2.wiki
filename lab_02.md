# Лабораторная работа 2, вариант 2.

## Задание 1

1. Создан локальный репозиторий, команда: `git init`.
2. Создан файл `.gitignore`, команда: `touch .gitignore`. В файл `.gitignore` добавлено содержимое `**/__pycache__/**`, команда: `echo "**/__pycache__/**" > .gitignore`. Файл `.gitignore` помещен под версионный контроль, команды: `git add .gitignore`, `git commit -m "added gitignore"`.
3. Скачан и распакован в нужную директорию архив с файлами лабораторной работы. Запущена программа, команда: `python3 main.py`. Получен результат работы программы. Файлы программы помещены под версионный контроль, команды: `git add main.py iarray.py`, `git commit -m "added source code"`.
4. Создана отдельная ветвь для исправления ошибки, команда: `git branch fix`. Выполнено переключение на эту ветвь, команда: `git checkout fix`.
5. Изучен исходный код программы, помещенной под версионный контроль. Добавлены комментарии, описывающие назначение функций программы. Изменения помещены под версионный контроль, команды: `git add iarray.py`, `git commit -m "added comments"`.
6. Добавлен тест `test_2()`, демонстрирующий наличие ошибки в программе. Запущена программа, команда: `python3 main.py`. Получена ошибка:

```py
Traceback (most recent call last):
  File "/home/aleksei/Aleksei/Programming/FSE_Labs/lab_02/main.py", line 39, in <module>
    main()
  File "/home/aleksei/Aleksei/Programming/FSE_Labs/lab_02/main.py", line 35, in main
    print("Max pos = " + str(get_max_pos(arr, n)))
  File "/home/aleksei/Aleksei/Programming/FSE_Labs/lab_02/iarray.py", line 18, in get_max_pos
    return j
UnboundLocalError: local variable 'j' referenced before assignment
```

Изменения помещены под версионный контроль, команды: `git add main.py`, `git commit -m "added error test"`.
7. Создан issue `#1`, где описана ошибка и указан номер ревизии, в которой был добавлен тест, демонстрирующий наличие ошибки `22646ababd6d2a7127a0b8b37072afbcd2396076`.
8. Исправлена ошибка: переменная `j` проинициализирована нулем перед циклом.
`j = 0`
Изменения зафиксированы, команды: `git add iarray.py`, `git commit -m "fixed error (issue #1)"`.
9. Issue закрыт, в комментарии к нему описана суть сделанных изменений и указан номер ревизии, в которой ошибка была исправлена `05bc87be0eb3cdc6fabf6943f28c0450d28d7957`
10. Выполнено переключение на ветку master, команда: `git checkout master`. Выполнено объединение изменений, команда: `git merge fix`. Конфликт не произошел:

```bash
Updating faa58fa..05bc87b
Fast-forward
 iarray.py | 46 +++++++++++++++++++++++++++++-----------------
 main.py   | 18 +++++++++++++++++-
 2 files changed, 46 insertions(+), 18 deletions(-)
```

11. В комментарии к issue указана ревизия, в которой исправления были перенесены из ветки fix в
ветвь mаster `05bc87be0eb3cdc6fabf6943f28c0450d28d7957`.
12. Проанализирована история изменений в репозитории, команда: `git log --oneline --graph --all`.

```bash
aleksei@Aleksei-LAPTOP:~/Aleksei/Programming/FSE_Labs/lab_02$ git log
--oneline --graph --all
commit 05bc87be0eb3cdc6fabf6943f28c0450d28d7957 (HEAD -> master, fix)
Author: Orlov Aleksei <orlovav@student.bmstu.ru>
Date:   Wed Mar 1 15:26:03 2023 +0300

    fixed error (issue #1)

commit 22646ababd6d2a7127a0b8b37072afbcd2396076
Author: Orlov Aleksei <orlovav@student.bmstu.ru>
Date:   Wed Mar 1 14:24:00 2023 +0300

    added error test

commit 4ce26e256f01773addfbcdaf7c1e45f243ebf120
Author: Orlov Aleksei <orlovav@student.bmstu.ru>
Date:   Mon Feb 27 15:16:20 2023 +0300

    added comments

commit faa58facba3eae69f70da0edf71e6881ae425c93
Author: Orlov Aleksei <orlovav@student.bmstu.ru>
Date:   Mon Feb 27 15:00:49 2023 +0300

    added source code

commit 446929904d2fab4c0a8a048f363245ce18cfa75a
Author: Orlov Aleksei <orlovav@student.bmstu.ru>
Date:   Mon Feb 27 14:55:27 2023 +0300

    added gitignore
--oneline: command not found
```

Конфликта при объединении изменений не было, потому что не было конфликтующих между собой изменений одного и того же файла в обоих ветках, только добавление новых строк кода.

## Задание 2.

1. Репозиторий распакован.
2. Проанализирована история изменений в этом репозитории:
- в репозитории есть 2 ветви: develop и master (команда: `git branch`)
- с этим репозиторием работали 2 пользователя: Minstrel, Songster (на основании вывода команды `git log` в разных ветках)
- в репозитории находится 1 файл, вносил изменения в него сначала Minstrel, потом Songster
3. При переносе изменений в ветку master возник конфликт:

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_02/task_02$ git merge develop
Auto-merging song.txt
CONFLICT (content): Merge conflict in song.txt
Automatic merge failed; fix conflicts and then commit the result.
```

1) Причина возникновения конфликта: изменения одного файла в разных ветках;
2) Выполнено самостоятельное объединение изменений: файл `song.txt` был открыт в текстовом редакторе, куплеты песни были расставлены в правильном порядке, изменения были зафиксированы.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_02/task_02$ git status
On branch master
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   song.txt

no changes added to commit (use "git add" and/or "git commit -a")
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_02/task_02$ git commit -a -m "merge fix"
[master 9f947b2] merge fix
```

## Задание 3.

### Задание 3.1.

(Ссылка на созданный merge request)[https://git.iu7.bmstu.ru/iu7-cprog/iu7-cprog-labs-2023/iu7-cprog-labs-2023-orlovaleksei/-/merge_requests/1]

### Задание 3.2.

1. Получена копия удаленного репозитория, команда: `git clone https://git.iu7.bmstu.ru/iu7-software-engineering/iu7-software-engineering-labs-2023/iu7-software-engineering-labs-2023-orlovaleksei.git task_03`.
2. Смена рабочей директории, команда: `cd task_03`.
3. Созданы ветви `lab_02_a` и `lab_02_b` на основе ветви `master`, команды: `git branch lab_02_a`, `git branch lab_02_b`.
4. Переключение на ветвь `lab_02_a`, команда: `git checkout lab_02_a`.
5. Создан текстовый файл `lab_02_a.txt` с текстом "lab_02_a", команды: `touch lab_02_a.txt`, `echo "lab_02_a" > lab_02_a.txt`. Создан файл `.gitignore` для игнорирования исполняемых файлов, команды `touch .gitignore`, `echo "*.exe" > .gitignore`. Файлы `lab_02_a.txt` и `.gitignore` занесены под версионный контроль, команды: `git add lab_02_a.txt .gitignore`, `git commit -m "lab_02_a and gitignore were added."`.
6. Изменения отправлены в удаленный репозиторий, команда: `git push --set-upstream origin lab_02_a`. Создан merge request `A`.
7. Переключение на ветвь `lab_02_b`, команда: `git checkout lab_02_b`.
8. Создан текстовый файл `lab_02_b.txt` с текстом "lab_02_b", команды: `touch lab_02_b.txt`, `echo "lab_02_b" > lab_02_b.txt`. Создан файл `.gitignore` для игнорирования объектных файлов, команды `touch .gitignore`, `echo "*.o" > .gitignore`. Файлы `lab_02_b.txt` и `.gitignore` занесены под версионный контроль, команды: `git add lab_02_b.txt .gitignore`, `git commit -m "lab_02_b and gitignore were added."`.
9. Изменения отправлены в удаленный репозиторий, команда: `git push --set-upstream origin lab_02_b`. Создан merge request `B`.
10. Принят merge request `B`.
11. В merge request `A` возникли проблемы, потому что он содержит изменения файлов, которые были изменены также и в merge request `B`, а он уже принят.
12. Конфликт разрешен: в файле `.gitignore` теперь содержатся изменения из обоих merge request, а именно:

```
*.o
*.exe
```

### Задание 3.3.

1. Получена копия удаленного репозитория, команда: `git clone https://git.iu7.bmstu.ru/iu7-software-engineering/iu7-software-engineering-labs-2023/iu7-software-engineering-labs-2023-orlovaleksei task_04`.
2. Смена рабочей директории, команда: `cd task_04`.
3. Создана ветвь `lab_02_c` на основе ветви `master`, команда: `git branch lab_02_c`. Переключение на ветвь `lab_02_c`, команда: `git checkout lab_02_c`.
4. Создан файл `text.txt` с содержимым абзаца 1. Этот файл добавлен под версионный контроль, команды: `git add text.txt`, `git commit -m "text was added."`.
5. Изменения отправлены в удаленный репозиторий, команда: `git push --set-upstream origin lab_02_c`.
6. В файл `text.txt` добавлен абзац 3. Изменения зафиксированы, команды: `git add text.txt`, `git commit -m "par 3 was added to the text."`.
7. Получена копия удаленного репозитория, команда: `git clone https://git.iu7.bmstu.ru/iu7-software-engineering/iu7-software-engineering-labs-2023/iu7-software-engineering-labs-2023-orlovaleksei task_05`.
8. Переключение на ветвь `lab_02_c`, команда: `git checkout lab_02_c`.
9. В файл `text.txt` добавлен абзац 2. Изменения зафиксированы, команды: `git add text.txt`, `git commit -m "par 2 was added to the text."`. Изменения отправлены в удаленный репозиторий, команда: `git push`.
10. Переход в первую копию удаленного репозитория, команда: `cd ../task_04`.
11. Попытка отправить изменения в удаленный репозиторий, команда: `git push`. Отправить не удалось, возник конфликт, связанный с тем, что один и тот же файл был изменен в разных фиксациях, и последняя фиксация разнится с текущей.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_02/task_04$ git push
Username for 'https://git.iu7.bmstu.ru': oav22u531
Password for 'https://oav22u531@git.iu7.bmstu.ru': 
warning: redirecting to https://git.iu7.bmstu.ru/iu7-software-engineering/iu7-software-engineering-labs-2023/iu7-software-engineering-labs-2023-orlovaleksei.git/
To https://git.iu7.bmstu.ru/iu7-software-engineering/iu7-software-engineering-labs-2023/iu7-software-engineering-labs-2023-orlovaleksei
 ! [rejected]        lab_02_c -> lab_02_c (fetch first)
error: failed to push some refs to 'https://git.iu7.bmstu.ru/iu7-software-engineering/iu7-software-engineering-labs-2023/iu7-software-engineering-labs-2023-orlovaleksei'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

12. Конфликт разрешен: подгружены данные из удаленного репозитория, а файл `text.txt` объединен вручную так, чтобы абзацы следовали друг за другом по порядку.

```bash
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_02/task_04$ git config pull.rebase false
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_02/task_04$ git pull
Username for 'https://git.iu7.bmstu.ru': oav22u531
Password for 'https://oav22u531@git.iu7.bmstu.ru': 
warning: redirecting to https://git.iu7.bmstu.ru/iu7-software-engineering/iu7-software-engineering-labs-2023/iu7-software-engineering-labs-2023-orlovaleksei.git/
Auto-merging text.txt
CONFLICT (content): Merge conflict in text.txt
Automatic merge failed; fix conflicts and then commit the result.
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_02/task_04$ git add text.txt
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_02/task_04$ git commit -m "merge fix"
[lab_02_c 3ea2f5f] merge fix
aleksei@Aleksei-LAPTOP:~/Desktop/FSE_Labs/lab_02/task_04$ git push
Username for 'https://git.iu7.bmstu.ru': oav22u531
Password for 'https://oav22u531@git.iu7.bmstu.ru': 
warning: redirecting to https://git.iu7.bmstu.ru/iu7-software-engineering/iu7-software-engineering-labs-2023/iu7-software-engineering-labs-2023-orlovaleksei.git/
Enumerating objects: 10, done.
Counting objects: 100% (10/10), done.
Delta compression using up to 8 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (6/6), 694 bytes | 694.00 KiB/s, done.
Total 6 (delta 4), reused 0 (delta 0), pack-reused 0
remote: 
remote: To create a merge request for lab_02_c, visit:
remote:   https://git.iu7.bmstu.ru/iu7-software-engineering/iu7-software-engineering-labs-2023/iu7-software-engineering-labs-2023-orlovaleksei/-/merge_requests/new?merge_request%5Bsource_branch%5D=lab_02_c
remote: 
To https://git.iu7.bmstu.ru/iu7-software-engineering/iu7-software-engineering-labs-2023/iu7-software-engineering-labs-2023-orlovaleksei
   74beaa2..3ea2f5f  lab_02_c -> lab_02_c
```