# 03 - Arquitetura do Sistema

## 🎯 Objetivo
Esta documentação descreve a **arquitetura do projeto InvCalc - Investment Calculator**, explicando como os módulos se comunicam, a estrutura de camadas e as tecnologias utilizadas.  
O objetivo é fornecer clareza sobre **a construção do sistema e facilitar manutenção ou evolução futura**.

---

## 🧩 Diagrama de Arquitetura

    ```text
    [Cliente / Front-end] --> [Controller (REST API)] --> [Service (Regras de Negócio)] --> [Repository (JPA)] --> [PostgreSQL]

### Explicação do fluxo:

- O cliente envia requisições HTTP (ex.: criar simulação).
- O Controller recebe a requisição, valida dados básicos e encaminha para o Service.
- O Service aplica as regras de negócio, como o cálculo de juros compostos.
- O Repository persiste ou consulta dados no banco PostgreSQL usando JPA.
- O resultado é retornado para o cliente.

## ⚙️ Camadas do Sistema

- **Controller**: Receber e responder requisições REST, realizar validações iniciais de entrada.
- **Service**:	Centralizar toda a lógica de negócio, incluindo cálculo de juros compostos e regras financeiras.
- **Repository**: 	Abstrair o acesso ao banco de dados, realizando operações CRUD através do Spring Data JPA.
- **Entity**:	Representar os objetos do domínio (Simulação, Cenário, Usuário) no banco de dados.

## 💡 Boas Práticas Arquiteturais

- Separação de camadas (Controller, Service, Repository) para manter código limpo e modular.
- DTOs (Data Transfer Objects) para comunicação entre camadas e evitar exposição direta das entidades.
- Validação de dados nas camadas apropriadas (Controller para validações básicas e Service para regras de negócio).
- Registro de logs e tratamento de exceções centralizado para facilitar manutenção.


---

## 📂 Links Relacionados
  - [01 - Visão Geral](01-overview.md)  
  - [02 - Requisitos](02-requirements.md)
  - [03 - Arquitetura](03-architecture.md)
  - [04 - Modelo de Dados](04-data-models.md)
  - [05 - Decisões de Arquitetura](05-architectural-decisions.md)
  - [06 - Casos de Uso](06-use-cases.md)
  - [07 - Roadmap](07-roadmap.md)
