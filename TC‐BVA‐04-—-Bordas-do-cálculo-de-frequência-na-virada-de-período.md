# TC-BVA-04 — Bordas do cálculo de frequência na virada de período

| Campo | Valor |
|---|---|
| **ID** | TC-BVA-04 |
| **Técnica** | Análise de Valor de Borda |
| **Teste de origem** | [TF10](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R6 — Calcular frequência |
| **Modo(s) de falha** | F10 — Frequência calculada incorretamente |
| **Integrante responsável** | Integrante 2 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Verificar que atividades exatamente na virada de semana e de mês são contadas no período correto, sem duplicação nem omissão.

## Pré-condições

- Painel de frequência semanal e mensal disponível
- Capacidade de inserir atividades com timestamp arbitrário (via fixture / banco direto)

## Análise da técnica

Bordas testadas:

| Borda | Anterior | No limite | Seguinte |
|---|:-:|:-:|:-:|
| Virada de semana (dom→seg) | sáb 23:59 | dom 23:59 | seg 00:00 |
| Virada de mês (último→1º) | dia 30 23:59 | dia 30 23:59:59 | dia 1 00:00 |

## Casos de teste

| # | Timestamp da atividade | Semana esperada | Mês esperado |
|:-:|---|:-:|:-:|
| 1 | Sáb 23:59 (semana N) | N | mês corrente |
| 2 | Dom 23:59 (último instante semana N) | N | mês corrente |
| 3 | Seg 00:00 (início semana N+1) | N+1 | mês corrente |
| 4 | dia 30 23:59 | semana corrente | mês corrente |
| 5 | dia 1 00:00 | semana corrente | mês seguinte |

## Pós-condições

- Soma das frequências por semana = total no mês
- Nenhuma atividade é contada em duas semanas distintas
