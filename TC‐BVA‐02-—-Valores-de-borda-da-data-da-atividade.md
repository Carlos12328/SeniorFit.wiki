# TC-BVA-02 — Valores de borda da data da atividade

| Campo | Valor |
|---|---|
| **ID** | TC-BVA-02 |
| **Técnica** | Análise de Valor de Borda |
| **Teste de origem** | [TF3](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R2 — Registrar data da atividade |
| **Modo(s) de falha** | F3 — Data futura aceita pelo sistema |
| **Integrante responsável** | Integrante 1 |
| **Prioridade** | Média |
| **Status** | P |

## Objetivo

Verificar o comportamento da validação de data nos limites imediatos do intervalo permitido — especialmente na borda "hoje" (entre D e D+1).

## Pré-condições

- Usuário autenticado
- Relógio do servidor sincronizado com fuso horário do cliente (assumido UTC-3)

## Análise da técnica

Limites:

| Limite | Valor anterior | Valor no limite | Valor seguinte |
|---|:-:|:-:|:-:|
| Mínimo (D − 5 anos) | D − 5 anos − 1 dia | D − 5 anos | D − 5 anos + 1 dia |
| Máximo (D = hoje) | D − 1 | D | D + 1 |

## Casos de teste

| # | Data | Esperado |
|:-:|:-:|---|
| 1 | D − 5 anos − 1 dia | ❌ Rejeitado — "data anterior ao mínimo permitido" |
| 2 | D − 5 anos | ✅ Aceito |
| 3 | D − 5 anos + 1 dia | ✅ Aceito |
| 4 | D − 1 | ✅ Aceito |
| 5 | D | ✅ Aceito (limite superior válido) |
| 6 | D + 1 | ❌ Rejeitado — "data futura" |

## Pós-condições

- Casos 2 a 5 criam registros
- Casos 1 e 6 retornam HTTP 400
