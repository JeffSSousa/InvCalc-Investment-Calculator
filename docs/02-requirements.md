# 02 - Requisitos do Sistema

## 🎯 Objetivo
Esta documentação lista os **requisitos funcionais e não funcionais** do projeto **InvCalc - Investment Calculator**, garantindo clareza sobre o que o sistema deve fazer e os critérios de qualidade que devem ser atendidos.

---

## 📝 Requisitos Funcionais (RF)
| Código | Requisito | Descrição |
|--------|-----------|-----------|
| RF01 | Cadastro de Simulação | O sistema deve permitir que o usuário crie uma nova simulação informando valor inicial, aporte mensal, taxa de juros e período. |
| RF02 | Cálculo de Juros Compostos | O sistema deve calcular corretamente o montante final utilizando a fórmula de juros compostos. |
| RF03 | Armazenamento | O sistema deve armazenar todas as simulações no banco de dados para consulta futura. |
| RF05 | Comparativo de Cenários | O sistema deve permitir comparar dois ou mais cenários de simulação lado a lado. |
| RF06 | Validação de Dados | O sistema deve validar entradas, retornando mensagens de erro para valores inválidos. |

---

## ⚙️ Requisitos Não Funcionais (RNF)
| Código | Requisito | Descrição |
|--------|-----------|-----------|
| RNF01 | Linguagem | O sistema deve ser desenvolvido em **Java 21**. |
| RNF02 | Framework | O sistema deve utilizar **Spring Boot** para desenvolvimento e gerenciamento de dependências. |
| RNF03 | Banco de Dados | O sistema deve utilizar **PostgreSQL** para persistência de dados. |
| RNF04 | Performance | O cálculo de uma simulação não deve ultrapassar **2 segundos** de processamento. |
| RNF05 | Portabilidade | O sistema deve ser executável via **Docker** para garantir portabilidade entre ambientes. |
| RNF06 | Manutenibilidade | O código deve seguir boas práticas, padrão MVC e ser modular para facilitar manutenção futura. |

---

## 💡 Observações
- Todos os requisitos funcionais estão diretamente relacionados às **principais funcionalidades do projeto**.  
- Os requisitos não funcionais garantem **qualidade, confiabilidade e escalabilidade** do sistema.  
- Esta lista será **atualizada sempre que novas funcionalidades forem adicionadas** ou decisões técnicas forem alteradas.

---

## 📂 Links Relacionados
  - [01 - Visão Geral](01-overview.md)  
  - [02 - Requisitos](02-requirements.md)
  - [03 - Arquitetura](03-architecture.md)
  - [04 - Modelo de Dados](04-data-models.md)
  - [05 - Decisões de Arquitetura](05-architectural-decisions.md)
  - [06 - Casos de Uso](06-use-cases.md)
  - [07 - Roadmap](07-roadmap.md)
