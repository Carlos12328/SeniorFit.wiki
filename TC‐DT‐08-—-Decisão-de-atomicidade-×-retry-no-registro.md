# TC-DT-08 — Decisão de atomicidade × retry no registro

| Campo | Valor |
|---|---|
| **ID** | TC-DT-08 |
| **Técnica** | Tabela de Decisão |
| **Teste de origem** | [TF20, TF2](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R12 — Integridade dos registros |
| **Modo(s) de falha** | F20, F2 |
| **Integrante responsável** | Integrante 4 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Modelar a interação entre falha durante a transação × resposta ao cliente × retry × idempotência.

## Pré-condições

- Endpoint POST /atividade implementa transação e idempotência por chave (idoso, data, tipo, duração)

## Análise da técnica

**Condições:**
- **C1** — Transação concluiu com COMMIT no servidor?
- **C2** — Cliente recebeu a resposta?
- **C3** — Cliente fez retry?

**Ações:**
- **A1** — 1 registro persistido
- **A2** — 0 registros persistidos
- **A3** — Cliente recebe 409 (duplicata)

| Condição / Ação | R1 | R2 | R3 | R4 |
|---|:-:|:-:|:-:|:-:|
| C1 — Commit OK? | V | F | V | F |
| C2 — Resposta entregue? | V | F | F | F |
| C3 — Retry do cliente? | - | V | V | V |
| **Resultado** | A1 | A2 | A1 + A3 | A2 + A1 (1 só) |

## Casos de teste

| # | Regra | Cenário | Esperado |
|:-:|:-:|---|---|
| 1 | R1 | Sem falhas | 1 registro; cliente vê 201 |
| 2 | R2 | Erro no banco antes do commit; cliente reenvia | Tentativa anterior não persistiu; 2ª tenta cria 1 registro |
| 3 | R3 | Commit OK mas resposta perdida; cliente reenvia | 1 registro (o 1º); 2ª tentativa recebe 409 |
| 4 | R4 | Falha em ambas tentativas até funcionar | No final: exatamente 1 registro persistido |

## Pós-condições

- Estado final do banco contém **no máximo um** registro para a chave de idempotência
- Cliente nunca recebe sinal de sucesso sem que o registro esteja persistido
