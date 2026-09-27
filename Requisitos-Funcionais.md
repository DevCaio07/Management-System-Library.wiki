# 📋 Requisitos Funcionais

Os requisitos funcionais descrevem as funcionalidades que o sistema deverá disponibilizar aos seus usuários.

---

## RF01 — Gerenciamento do Acervo

O sistema deverá permitir o cadastro, alteração e remoção de livros.

Cada livro deverá possuir informações necessárias para sua identificação e controle, como:

- Título;
- Autor;
- Quantidade de exemplares.

---

## RF02 — Gerenciamento de Usuários

O sistema deverá permitir o cadastro de usuários.

Os usuários poderão possuir diferentes perfis, permitindo que o sistema diferencie os tipos de acesso e utilização da biblioteca.

---

## RF03 — Registro de Empréstimos

O sistema deverá permitir registrar o empréstimo de um livro para um usuário.

O empréstimo deverá estar associado:

- Ao usuário;
- Ao livro;
- À data do empréstimo;
- Ao prazo de devolução;
- Ao status do empréstimo.

O sistema deverá verificar a disponibilidade do livro antes de realizar o empréstimo.

---

## RF04 — Devolução de Livros

O sistema deverá permitir registrar a devolução de livros emprestados.

Durante a devolução, o sistema deverá verificar se houve atraso.

Caso exista atraso, deverá ser possível aplicar a regra de cálculo da multa definida pelo sistema.

---

## RF05 — Consulta de Informações

O sistema deverá permitir consultar informações relacionadas ao acervo, usuários e empréstimos.

Exemplos:

- Listagem de livros;
- Livros disponíveis;
- Livros emprestados;
- Usuários cadastrados;
- Histórico de empréstimos.