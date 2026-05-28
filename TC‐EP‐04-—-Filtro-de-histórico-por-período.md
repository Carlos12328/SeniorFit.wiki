# TC-EP-04 — Filtro de histórico por período

| Campo | Valor |
|---|---|
| **ID** | TC-EP-04 |
| **Técnica** | Partição de Equivalência |
| **Teste de origem** | [T7](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R5 — Visualizar histórico |
| **Modo(s) de falha** | F8, F9 |
| **Integrante responsável** | Integrante 2 |
| **Prioridade** | Média |
| **Status** | P |

## Objetivo

Validar que cada classe de período aceito retorne apenas as atividades dentro do intervalo solicitado.

## Pré-condições

- Idoso A possui atividades registradas em diferentes meses

## Análise da técnica

| Classe | Filtro | Comportamento esperado |
|---|---|---|
| C1 | "Semana atual" | Retorna atividades de segunda 00:00 até domingo 23:59 |
| C2 | "Mês atual" | Retorna atividades do dia 1 ao último dia do mês |
| C3 | Intervalo customizado válido (data_ini ≤ data_fim ≤ hoje) | Retorna atividades dentro do intervalo |
| C4 | Intervalo customizado inválido (data_ini > data_fim) | HTTP 400 |
| C5 | Intervalo customizado com data_fim no futuro | HTTP 400 |
| C6 | Sem filtro | Retorna histórico completo paginado |

## Casos de teste

| # | Classe | Filtro | Esperado |
|:-:|:-:|---|---|
| 1 | C1 | Semana atual | Lista contém apenas atividades da semana corrente |
| 2 | C2 | Mês atual | Lista contém apenas atividades do mês corrente |
| 3 | C3 | 01/Jan a 31/Mar | Lista contém apenas Q1 |
| 4 | C4 | 31/Mar a 01/Jan | HTTP 400 "data inicial maior que final" |
| 5 | C5 | 01/Jan a D+30 | HTTP 400 "data final no futuro" |
| 6 | C6 | (vazio) | Lista paginada do histórico completo |

## Pós-condições

- Nenhuma escrita no banco — todos os casos são leitura
- Resposta inclui metadados de paginação (total, page, limit)
