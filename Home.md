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

## Controllers

* UserController
* AuthController
* ProjectController
  * TaskController
    * SubtaskController
  * CommentsController

## Tabelas e Models

| Tables           | Models         |
|------------------|----------------|
| users            | User           |
| projects         | Project        |
| projects_users   | ProjectUser    |
| columns          | Column         |
| tasks            | Task           |
| tags             | Tag            |
| categories       | Category       |
| comments         | Comment        |
| subtasks         | Subtask        |
| images           | Image          |
| attachments      | Attachment     |
| user_settings    | UserSetting    |
| project_settings | ProjectSetting |