# ⚙️ Requisitos Não Funcionais

Os requisitos não funcionais definem características relacionadas à qualidade, organização e funcionamento do sistema.

---

## RNF01 — Programação Orientada a Objetos

O sistema deverá utilizar os princípios da Programação Orientada a Objetos para organização e modelagem das entidades.

Deverão ser considerados conceitos como:

- Encapsulamento;
- Abstração;
- Herança;
- Polimorfismo.

---

## RNF02 — Persistência em JSON

Os dados do sistema deverão ser armazenados utilizando arquivos no formato JSON.

A persistência deverá permitir que as informações sejam recuperadas posteriormente, evitando a perda dos dados após o encerramento da aplicação.

---

## RNF03 — Tratamento de Erros

O sistema deverá possuir mecanismos para tratamento de erros e situações inválidas.

Exemplos:

- Livro inexistente;
- Usuário inexistente;
- Livro indisponível;
- Dados inválidos;
- Empréstimo inexistente;
- Devolução inválida.

Quando necessário, poderão ser utilizadas exceções personalizadas para representar erros específicos do domínio da aplicação.

---

## RNF04 — Organização do Código

O código deverá ser organizado de maneira modular, mantendo cada responsabilidade em seu respectivo componente.

---

## RNF05 — Interface CLI

A interação com o sistema será realizada através do terminal, utilizando menus e entradas fornecidas pelo usuário.