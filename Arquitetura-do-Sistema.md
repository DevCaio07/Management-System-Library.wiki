# 🏗️ Arquitetura do Sistema

O projeto utiliza uma arquitetura organizada em camadas, buscando separar responsabilidades e facilitar a manutenção e evolução da aplicação.

## 📂 Estrutura

```text
Management-System-Library/
│
├── README.md
│
└── src/
    │
    ├── main.py
    │
    ├── model/
    │   ├── livro.py
    │   ├── usuario.py
    │   └── emprestimo.py
    │
    ├── repository/
    │   ├── livro_repository.py
    │   └── usuario_repository.py
    │
    ├── services/
    │   ├── biblioteca_service.py
    │   └── emprestimo_service.py
    │
    └── ui/
        └── menu.py