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

# Estrutura de Controllers e Tabelas no Banco e Models

* UserController
* AuthController
* ProjectController
* TaskController
* SubtaskController
* SettingControler

### Khanban Tables

* users
* projects
* tasks
* subtasks
* settings
* columns
* comments
* attachments
* images
* tags
* categories

### Khanban Models

* User
* Project
* Task
* Subtask
* Setting
* Column
* Comment
* Attachment
* Image
* Tag
* Category