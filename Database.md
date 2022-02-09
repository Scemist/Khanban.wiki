![Sumiu](https://github.com/Scemist/Khanban/blob/master/storage/app/public/khanban_erd.png)

# Database in QuickDataBase

https://app.quickdatabasediagrams.com/

## Arquivo

Código do arquivo no site
```
project_settings
-
id int pk
project_id FK - projects.id

user_settings
-
id int pk
user_id FK - users.id
notifications bool

users
-
id int pk
name text
email text
password text

projects
-
id int pk
name text
description text
owner_id FK >-< users.id

tasks
-
id int pk
description text
designated_id FK >- users.id
project_id FK >- projects.id
tag_id FK >- tags.id
categorie_id FK >- categories.id

subtasks
-
id int pk
description text
task_id FK >- tasks.id

comments
-
id int pk
text text
task_id FK >- tasks.id
user_id FK >- users.id

tags
-
id int pk
name text
description text

categories
-
id int pk
name text
description text

images
-
id int pk
path text
user FK - users.id
```