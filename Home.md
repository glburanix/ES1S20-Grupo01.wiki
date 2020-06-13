# Academia

***
### Introdução
Pagina para gerenciamento e praticidade tanto para usuários da academia quanto para seus administradores.

***
## www.Arquitetura do Projeto
### Linguagem
Foi utilizado HTML para desenvolver as partes visuais do projeto e PHP para a parte lógica. O PHP foi escolhido devido a sua simplicidade de codificação e amplas possibilidades de desenvolvimento. 
### Servidor
Utilizado o APACHE para interpretação do código PHP da pagina. 
### Banco de Dados
Utilizado o banco MYSQL devido a praticidade do mesmo para trabalhar com aplicações web.
>  
**Tabelas Principais do Banco de Dados**
* Alunos 
1. O administrador do Site irá conseguir visualizar os alunos matriculados e exclui-los caso necessário.
2. Os alunos conseguirão ver apenas suas informações na tabela e conseguirão edita-las também.
* Professores
1. Esta tabela é visível apenas para os administradores e server para gerenciar o cadastro de seus funcionários.
* Aulas
1. O administrador da academia consegue cadastrar uma nova aula ou editar alguma outra já existente. 
2. O usuário consegue selecionar as aulas cadastradas que deseja participar. 
* Aula_Aluno
1. Tabela feita apenas para armazenar o relacionamento entre a tabela de aulas e alunos.     