![Sumiu](https://github.com/Scemist/Khanban/blob/master/storage/app/public/khanban_erd.png)

# Database in QuickDataBase

https://app.quickdatabasediagrams.com/

## Arquivo

Código do arquivo no site
```sql
users
-
id int pk
name string
email string
password string

projects
-
id int pk
owner_id FK >- users.id
title string
description text

projects_users
-
id int pk
user_id FK - users.id
project_id FK - projects.id

columns
-
id int pk
project_id FK >- projects.id
name string
position int

tags
-
id int pk
title text
description string
color text

categories
-
id int pk
title text
description string
color text

tasks
-
id int pk
designated_id FK >- users.id
column_id FK >- columns.id
tag_id FK >- tags.id
category_id FK >- categories.id
description string
reference string
position int
color text

comments
-
id int pk
task_id FK >- tasks.id
user_id FK >- users.id
content text

subtasks
-
id int pk
task_id FK >- tasks.id
description string
stage int
position int

images
-
id int pk
user_id FK - users.id
task_id FK >- tasks.id
path text

files
-
id int pk
user_id FK - users.id
task_id FK >- tasks.id
path text
extension text

user_settings
-
id int pk
user_id FK - users.id
notifications bool

project_settings
-
id int pk
project_id FK - projects.id
```

**Obs:** _Todas as tabelas têm as colunas **created_at** e **modified_at**_