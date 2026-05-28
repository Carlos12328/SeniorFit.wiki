# TC-BVA-03 — Bordas da paginação do histórico

| Campo | Valor |
|---|---|
| **ID** | TC-BVA-03 |
| **Técnica** | Análise de Valor de Borda |
| **Teste de origem** | [TF9](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R5 — Visualizar histórico |
| **Modo(s) de falha** | F9 — Histórico não carrega (timeout) |
| **Integrante responsável** | Integrante 2 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Verificar o comportamento da paginação nas bordas dos parâmetros page e limit e na borda do volume total de registros.

## Pré-condições

- Idoso A possui exatamente **100 atividades** registradas
- Endpoint suporta query params page (≥ 1) e limit (1–100)

## Análise da técnica

| Parâmetro | Anterior | Limite | Seguinte |
|---|:-:|:-:|:-:|
| page | 0 | 1 | 2 |
| page (último) | n-1 | n (=10 com limit=10) | n+1 |
| limit | 0 | 1 | 2 |
| limit | 99 | 100 | 101 |

## Casos de teste

| # | page | limit | Esperado |
|:-:|:-:|:-:|---|
| 1 | 0 | 10 | HTTP 400 (page mínimo é 1) |
| 2 | 1 | 10 | 10 atividades; metadata page=1, total=100 |
| 3 | 2 | 10 | 10 atividades (registros 11–20) |
| 4 | 10 | 10 | 10 atividades (registros 91–100) |
| 5 | 11 | 10 | Lista vazia + total=100 (sem 500) |
| 6 | 1 | 0 | HTTP 400 (limit mínimo é 1) |
| 7 | 1 | 100 | 100 atividades (caso extremo) |
| 8 | 1 | 101 | HTTP 400 (limit máximo é 100) |

## Pós-condições

- Tempo de resposta < 2s em todos os casos
- Nenhuma resposta com HTTP 5xx; erros sempre retornam 400 com mensagem clara
