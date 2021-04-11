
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