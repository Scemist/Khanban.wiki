## "Khanban é um Sistema Web Kanban

> Seu objetivo é quase ser puro e direto ao ponto (exceto por usar Laravel ao invés de apenas php).

# Tecnologias Usadas

As tecnologias usadas são apenas Laravel (com o php e todas suas outras dependências), JavaScript e CSS.

# Páginas e navegação

Semanticamente visual podemos separar o sistema em três ambientes; a página de **Login**, o ambiente **Index** que contém todas as páginas que não sejam específicas de um projeto e o ambiente de **Projeto** que ao contrário de Index, é sempre um projeto aberto.

* Login
* Index
  * Projetos
  * Novo Projeto
  * Conta
  * Perfil
  * Cadastro de Usuário
* Projeto
  * Tarefa
  * Preferencias do Projeto

# Estrutura de Dados

## Tables, Models & Controlles

| Tables           | Models         | Controllers              |
|------------------|----------------|--------------------------|
| users            | User           | UserController           |
| projects         | Project        | ProjectController        |
| projects_users   |                |                          |
| columns          | Column         | ColumnController         |
| tags             | Tag            | TagController            |
| categories       | Category       | CategoryController       |
| tasks            | Task           | TaskController           |
| comments         | Comment        | CommentController        |
| subtasks         | Subtask        | SubtaskController        |
| images           | Image          | ImageController          |
| files            | File           | FileController           |
| user_settings    | UserSetting    | UserSettingController    |
| project_settings | ProjectSetting | ProjectSettingController |