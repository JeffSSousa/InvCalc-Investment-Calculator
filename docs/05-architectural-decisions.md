# 05 - Decisões de Arquitetura

## 🎯 Objetivo
Este documento registra as **decisões arquiteturais** tomadas durante o desenvolvimento do projeto **Simulador de Juros Compostos**.  
Cada decisão é registrada como um **ADR (Architecture Decision Record)**, explicando o contexto, a decisão tomada e suas consequências.

---

## 📌 ADR-01: Linguagem de Programação
- **Decisão:** Utilizar **Java 21** como linguagem principal.  
- **Contexto:**  
  - O projeto é voltado para portfólio profissional na área de backend.  
  - Java é amplamente utilizado em bancos e fintechs, o que gera maior relevância de mercado.  
  - Suporte a bibliotecas financeiras e integração com frameworks consolidados.  
- **Consequências:**  
  - Facilidade de manutenção e escalabilidade.  
  - Maior curva de aprendizado para iniciantes, mas ganho de credibilidade profissional.  

---

## 📌 ADR-02: Framework Principal
- **Decisão:** Utilizar **Spring Boot** como framework backend.  
- **Contexto:**  
  - Framework consolidado no mercado para APIs REST.  
  - Facilita integração com JPA, segurança, validação e documentação.  
  - Grande comunidade e documentação abundante.  
- **Consequências:**  
  - Acelera desenvolvimento e padroniza arquitetura.  
  - Pode adicionar certa complexidade inicial no aprendizado.  

---

## 📌 ADR-03: Banco de Dados
- **Decisão:** Utilizar **PostgreSQL** como banco relacional.  
- **Contexto:**  
  - Necessidade de precisão em cálculos financeiros (suporte a DECIMAL).  
  - Open source, robusto e amplamente adotado.  
  - Possui recursos avançados (views, funções matemáticas) que podem ser úteis no futuro.  
- **Consequências:**  
  - Padronização no uso de banco relacional.  
  - Dependência de infraestrutura para rodar localmente (resolvido via Docker).  

---

## 📌 ADR-04: Containerização
- **Decisão:** Utilizar **Docker** para execução do projeto.  
- **Contexto:**  
  - Necessidade de portabilidade entre ambientes (desenvolvimento, teste, produção).  
  - Evitar problemas de configuração local (versões diferentes de Java, banco, etc).  
- **Consequências:**  
  - Facilita o deploy em nuvem.  
  - Exige aprendizado de Docker por parte dos desenvolvedores.  

---

## 📌 ADR-05: Exposição da Lógica
- **Decisão:** Expor a lógica via **REST API** inicialmente.  
- **Contexto:**  
  - O foco inicial é a lógica de negócio (cálculo de juros compostos).  
  - API REST facilita integração futura com qualquer front-end (web, mobile, dashboards).  
- **Consequências:**  
  - Flexibilidade de consumo por diferentes clientes.  
  - A interface gráfica será tratada como evolução futura, não prioridade inicial.  

---

## 📌 ADR-06: Relatórios
- **Decisão:** Utilizar **bibliotecas de geração de PDF (JasperReports ou iText)** para exportação de relatórios.  
- **Contexto:**  
  - Usuários podem precisar de relatórios formais ou impressos.  
  - Necessidade de formato universal (PDF) para fins acadêmicos ou profissionais.  
- **Consequências:**  
  - Adiciona dependência externa ao projeto.  
  - Aumenta valor para o usuário final.  

---

## 📂 Links Relacionados
  - [01 - Visão Geral](01-overview.md)  
  - [02 - Requisitos](02-requirements.md)
  - [03 - Arquitetura](03-architecture.md)
  - [04 - Modelo de Dados](04-data-models.md)
  - [05 - Decisões de Arquitetura](05-architectural-decisions.md)
  - [06 - Casos de Uso](06-use-cases.md)
  - [07 - Roadmap](07-roadmap.md)
