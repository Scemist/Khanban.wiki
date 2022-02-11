![Sumiu](https://github.com/Scemist/Khanban/blob/master/storage/app/public/khanban_erd.png)

# Database in QuickDataBase

https://app.quickdatabasediagrams.com/

## Arquivo

Código do arquivo no site
```sql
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
owner_id FK >- users.id

columns
-
id int pk
name string
position int
project_id FK >- projects.id

tasks
-
id int pk
description text
reference string
position int
color string
designated_id FK >- users.id
tag_id FK >- tags.id
category_id FK >- categories.id
column_id FK >- columns.id

subtasks
-
id int pk
description string
stage int
position int
task_id FK >- tasks.id

comments
-
id int pk
content text
task_id FK >- tasks.id
user_id FK >- users.id

tags
-
id int pk
name string
description string
color string

categories
-
id int pk
name string
description string
color string

images
-
id int pk
path string
task_id FK >- tasks.id
user_id FK - users.id

projects_users
-
id int pk
user_id FK - users.id
project_id FK - projects.id
```
**Obs:** _Todas as tabelas têm as colunas **created_at** e **modified_at**_