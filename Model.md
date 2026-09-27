🧱 Model

A camada model representa as entidades existentes no domínio da biblioteca.

Livro

Representa um livro disponível no acervo.

Possíveis informações:

Título;
Autor;
Quantidade;
Disponibilidade.
Usuário

Representa uma pessoa cadastrada no sistema.

Possíveis informações:

Nome;
Identificação;
Perfil;
Histórico de empréstimos.
Empréstimo

Representa a relação entre um usuário e um livro durante determinado período.

🗄️ Repository

A camada repository é responsável pela persistência e recuperação dos dados.

Exemplos:

livro_repository.py
usuario_repository.py

Sua responsabilidade é evitar que as regras de negócio precisem lidar diretamente com a forma como os dados são armazenados.