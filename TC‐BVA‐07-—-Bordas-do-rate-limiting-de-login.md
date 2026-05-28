# TC-BVA-07 — Bordas do rate limiting de login

| Campo | Valor |
|---|---|
| **ID** | TC-BVA-07 |
| **Técnica** | Análise de Valor de Borda |
| **Teste de origem** | [TF18](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R10 — Autenticar usuário |
| **Modo(s) de falha** | F18 — Sem bloqueio após tentativas excessivas |
| **Integrante responsável** | Integrante 4 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Verificar o comportamento exato nas bordas do limite de tentativas (5 tentativas/minuto) e na borda da janela de cooldown.

## Pré-condições

- Política configurada: 5 tentativas por janela de 1 min; cooldown de 5 min
- Usuário U com cache de tentativas zerado

## Análise da técnica

Bordas:

| Borda | Anterior | No limite | Seguinte |
|---|:-:|:-:|:-:|
| Nº de tentativas | 4 | 5 | 6 |
| Janela de cooldown | T_block + 4min59s | T_block + 5min00s | T_block + 5min01s |

## Casos de teste

| # | Cenário | Esperado |
|:-:|---|---|
| 1 | 4ª tentativa errada consecutiva | HTTP 401 (sem bloqueio) |
| 2 | 5ª tentativa errada consecutiva | HTTP 401 + header Retry-After; tentativas seguintes bloqueadas |
| 3 | 6ª tentativa (ainda na janela) | HTTP 429 "Muitas tentativas" |
| 4 | Tentativa em T_block + 4min59s com senha correta | HTTP 429 |
| 5 | Tentativa em T_block + 5min00s com senha correta | HTTP 200 + token |
| 6 | Tentativa em T_block + 5min01s com senha correta | HTTP 200 + token |

## Pós-condições

- Contador de tentativas reseta apenas após login bem-sucedido OU expiração do cooldown
- Bloqueio é por (usuário + IP), não vazando entre contas
