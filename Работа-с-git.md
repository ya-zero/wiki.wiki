https://habr.com/ru/company/vk/blog/267595/
https://git-scm.com/book/ru/v2/Инструменты-Git-Выбор-ревизии
https://stackoverflow.com/questions/9834689/how-do-i-see-the-differences-between-two-branches
https://githowto.com/ru/aliases


Потребовалось  одновременно продублировать код в два репозитория (а может и три)  
один в github , второй в рабочий компании. по наработкам packer и terraform

* https://asyncee.github.io/posts/how-to-push-to-multiple-git-remotes/
* https://git-scm.com/book/ru/v2/Основы-Git-Работа-с-удалёнными-репозиториями
* https://ru.stackoverflow.com/questions/499738/Отправить-изменения-в-несколько-репозиториев-одной-командой-push

p.s. буду писать пока не запомню  
два проблема, перенос строки :-)


```
git help
Create a new repository
git clone git@gitlab.local:root/test.git
cd test
touch README.md
git add README.md
git commit -m "add README"
git push -u origin master

Push an existing folder
cd existing_folder
git init
git remote add origin git@gitlab.local:root/test.git
git add .
git commit -m "Initial commit"
git push -u origin master

Push an existing Git repository
cd existing_repo
git remote rename origin old-origin
git remote add origin git@gitlab.local:root/test.git
git push -u origin --all
git push -u origin --tags
```

```
Начиная с версии 2.27, команда git pull выдаёт предупреждение, если настройка pull.rebase не установлена. Git будет выводить это предупреждение каждый раз пока настройка не будет установлена.

Если хотите использовать поведение Git по умолчанию (простое смещение вперёд если возможно — иначе создание коммита слияния): git config --global pull.rebase "false"

Если хотите использовать перебазирование при получении изменений: git config --global pull.rebase "true"
```

git merge  (история коммитов из ветки разработки переходит в ветку мастер)  
git rebase история изменений пакуется в один commit  
https://habr.com/ru/post/432420/



testing stratagi  
https://docs.ansible.com/ansible/latest/reference_appendices/test_strategies.html




multi env  
https://github.com/Valian/ansible-multienv-base