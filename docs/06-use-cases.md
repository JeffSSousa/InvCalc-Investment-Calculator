# 06 - Casos de Uso

## 🎯 Objetivo
Descrever os **principais cenários de uso** do sistema **Simulador de Juros Compostos**, detalhando os atores, fluxos e exceções.

---

## 👤 Atores
- **Usuário Comum:** pessoa que deseja realizar simulações de investimento.  
- **Administrador (futuro):** responsável por gerenciar configurações e usuários.  

---

## 📌 Caso de Uso 01: Realizar Simulação de Juros Compostos
- **Ator Principal:** Usuário Comum  
- **Pré-condições:**  
  - O sistema deve estar em funcionamento.  
  - O usuário deve acessar a API ou interface do sistema.  

- **Fluxo Principal:**  
  1. O usuário informa o valor inicial do investimento.  
  2. O usuário informa a taxa de juros (em % ao mês ou ano).  
  3. O usuário informa o prazo da simulação.  
  4. O sistema calcula o valor futuro aplicando a fórmula de juros compostos.  
  5. O sistema retorna o valor final e a evolução mês a mês.  

- **Fluxos Alternativos:**  
  - 3a. Caso o usuário informe valores inválidos (ex.: prazo negativo), o sistema retorna erro de validação.  
  - 4a. Caso a taxa seja zero, o sistema retorna que não haverá crescimento.  

---

## 📌 Caso de Uso 02: Simulação com Aporte Mensal
- **Ator Principal:** Usuário Comum  
- **Pré-condições:**  
  - Caso de uso 01 deve estar disponível.  

- **Fluxo Principal:**  
  1. O usuário informa os mesmos dados do Caso de Uso 01.  
  2. O usuário adiciona o valor de aporte mensal.  
  3. O sistema calcula o valor final considerando os aportes recorrentes.  
  4. O sistema retorna o relatório com os valores mês a mês.  

- **Fluxos Alternativos:**  
  - 2a. Se o aporte informado for zero, o sistema executa apenas a simulação básica (Caso de Uso 01).  

---


- **Fluxo Principal:**  
  1. O usuário seleciona duas ou mais simulações realizadas.  
  2. O sistema gera um comparativo lado a lado, mostrando:  
     - Valor final.  
     - Diferença percentual.  
     - Gráfico comparativo.  
  3. O usuário analisa os resultados.  

- **Fluxos Alternativos:**  
  - 1a. Se o usuário selecionar apenas uma simulação, o sistema informa que não é possível comparar.  

---

## 📂 Links Relacionados
  - [01 - Visão Geral](01-overview.md)  
  - [02 - Requisitos](02-requirements.md)
  - [03 - Arquitetura](03-architecture.md)
  - [04 - Modelo de Dados](04-data-models.md)
  - [05 - Decisões de Arquitetura](05-architectural-decisions.md)
  - [06 - Casos de Uso](06-use-cases.md)
  - [07 - Roadmap](07-roadmap.md)
