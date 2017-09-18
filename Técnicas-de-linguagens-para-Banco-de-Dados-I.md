### Revisão (12/09)
#### Questionário 
1. Qual a finalidade do diagrama Entidade Relacionamento? Em qual programa ele pode ser criado? 

  É um modelo conceitual utilizado para descrever os objetos (entidades) envolvidos em um domínio de negócios, com suas características (atributos) e como elas se relacionam entre si (relacionamentos). 
Em geral, este modelo representa de forma abstrata a estrutura que possuirá o banco de dados da aplicação.

2. Qual a finalidade do Banco de dados mySQL e da Linguagem SQL? 
Reunir informações inter-relacionadas sobre determinado assunto e armazenamento de forma a permitir acesso organizado por parte dos usuários. O acesso é possível através do uso da linguagem SQL que é uma padronização da linguagem para banco de dados.
  
#### Revisão da Linguagem SQL
1. Descrever o passo a passo para abrir o Banco de Dados MySQL via prompt de comando.   
>C:\Users\Aluno.ETECRA>cd\   
>C:\>cd xampp   
>C:\xampp>cd mysql   
>C:\xampp\mysql>cd bin
>C:\xampp\mysql\bin>mysql -u root

#### Revisão Prática
1. Criar o banco de dados ``lojacarro``
2. Criar o diagrama a seguir e sua respectiva tabela:
>CARRO
>* código (interger - chave primária)
>* nome (texto)
>* fabricante (texto)
>* preço venda (decimal)
>* cor
>* estoque

3. Cadastrar alguns carros (3 ou 4 carros). Criar consultas.
4. Consulta SQL para listar todos os carros.
5. Consulta SQL para listar um carro específico por código.
6. Consultar o fabricante onde o código de carro for ``123``, por exemplo.