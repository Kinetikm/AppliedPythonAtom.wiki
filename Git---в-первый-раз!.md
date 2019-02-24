

```bash
# если проект уже создан
# перейдите у себя на компе в директорию куда вы хотите сохраниить файлы

git init  # инициализируйте файлы гита

git remote add 'имя_проекта' git@bitbucket.org:algomost/some_cheats.git  
# битбакет или сам гит 
# свяжите проект с этой папкой  (имя проекта придумайте сами, потом вы по нему будете обращаться к этому проекту на вашем компе)

git pull 'имя_проекта' master # скачайте все с той ветки которая вам нужна

git branch develop # создаем новую ветку 

git checkout develop # переходим на нее
```


```bash
# хотим запушить измененения

git status # смотрим что поменялось
git add some/folder/*.ipynb some/utils/*.py
git status

git commit -m 'added some ipynb files and scripts' 
git push 'имя проекта' develop # ну или мастер ( в зависимости от той ветки где вы сидите)

```