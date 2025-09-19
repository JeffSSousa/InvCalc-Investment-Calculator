# 04 - Modelo de Dados

## 🎯 Objetivo
Documentar o **modelo de dados** do projeto **Simulador de Juros Compostos**, descrevendo as entidades, seus atributos, tipos de dados e relacionamentos.  
O objetivo é fornecer clareza sobre **como os dados são estruturados e armazenados no banco**.

---

## 🧩 Entidades Principais

### 1. Simulacao
Representa uma simulação financeira realizada pelo usuário.

| Campo           | Tipo      | Descrição                                 | Observações            |
|-----------------|-----------|-------------------------------------------|------------------------|
| id_Simulação    | BIGSERIAL | Identificador único da simulação          | Chave primária         |
| valor_inicial   | DECIMAL   | Valor inicial investido                   | Obrigatório            |
| aporte_mensal   | DECIMAL   | Valor do aporte mensal                    | Pode ser 0             |
| taxa_juros      | DECIMAL   | Taxa de juros anual (%)                   | Obrigatório            |
| periodo_meses   | INT       | Duração da simulação em meses             | Obrigatório            |
| total_Investido | DECIMAL   | Resultado do cálculo de juros compostos   | Calculado pelo Service |
| total_Lucro     | DECIMAL   | Resultado do cálculo de juros compostos   | Calculado pelo Service |
| valor_total     | DECIMAL   | Resultado do cálculo de juros compostos   | Calculado pelo Service |
| data_criacao    | TIMESTAMP | Data e hora em que a simulação foi criada | Padrão: NOW()          |

---

### 2. Evolução Mensal 
Permite armazenar diferentes cenários de uma mesma simulação para comparação.

| Campo              | Tipo      | Descrição                              |
|--------------------|-----------|----------------------------------------|
| id_evolucao_mensal | BIGSERIAL | Identificador único do cenário         |
| simulacao_id       | BIGINT    | Referência à simulação principal       |
| data               | VARCHAR   | Data da evolução atual                 |
| total_investido    | DECIMAL   | Valor total investido até o momento    |
| total_juros        | DECIMAL   | Valor do aporte mensal do cenário      |
| montante_final     | DECIMAL   | Montante final até o momento           |

---

**Relacionamento:**  
- Um `Simulacao` pode ter **muitas Evoluções mensais** (1:N).  
- A chave `simulaçao_id` em `Evolução mensal` referencia `Simulacao.id`.

---

## 📊 Considerações Técnicas
- Todos os valores monetários são armazenados como **DECIMAL** para precisão financeira.  
- O `periodo_meses` é armazenado como inteiro, mas a conversão para anos pode ser feita no Service ou front-end.  
- Campos calculados, como `montante_final`, **não devem ser informados pelo usuário**, apenas pelo sistema.  

---

## 📂 Links Relacionados
- [03 - Arquitetura](03-arquitetura.md)  
- [05 - Decisões de Arquitetura](05-decisoes-arquitetura.md)  

---

## 📂 Links Relacionados
  - [01 - Visão Geral](01-overview.md)  
  - [02 - Requisitos](02-requirements.md)
  - [03 - Arquitetura](03-architecture.md)
  - [04 - Modelo de Dados](04-data-models.md)
  - [05 - Decisões de Arquitetura](05-architectural-decisions.md)
  - [06 - Casos de Uso](06-use-cases.md)
  - [07 - Roadmap](07-roadmap.md)
