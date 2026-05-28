# TC-BVA-01 — Valores de borda do campo duração

| Campo | Valor |
|---|---|
| **ID** | TC-BVA-01 |
| **Técnica** | Análise de Valor de Borda |
| **Teste de origem** | [TF4](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R3 — Registrar duração |
| **Modo(s) de falha** | F4 — Duração negativa ou zero aceita |
| **Integrante responsável** | Integrante 1 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Verificar que a validação do campo *duração* trata corretamente os valores **imediatamente antes, no e imediatamente depois** de cada limite definido (mínimo = 1, máximo = 480 minutos).

## Pré-condições

- As mesmas pré-condições de TC-EP-01

## Análise da técnica

Limites e valores ao redor de cada borda:

| Limite | Valor anterior | Valor no limite | Valor seguinte |
|---|:-:|:-:|:-:|
| Mínimo (1) | 0 | 1 | 2 |
| Máximo (480) | 479 | 480 | 481 |

## Casos de teste

| # | Valor | Esperado |
|:-:|:-:|---|
| 1 | 0 | ❌ Rejeitado — "duração deve ser ≥ 1" |
| 2 | 1 | ✅ Aceito (mínimo válido) |
| 3 | 2 | ✅ Aceito |
| 4 | 479 | ✅ Aceito |
| 5 | 480 | ✅ Aceito (máximo válido) |
| 6 | 481 | ❌ Rejeitado — "duração máxima é 480" |

## Pós-condições

- Casos 2, 3, 4 e 5 geram registros válidos
- Casos 1 e 6 retornam HTTP 400 sem gravar
