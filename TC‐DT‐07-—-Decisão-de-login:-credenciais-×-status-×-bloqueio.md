# TC-DT-07 — Decisão de login: credenciais × status × bloqueio

| Campo | Valor |
|---|---|
| **ID** | TC-DT-07 |
| **Técnica** | Tabela de Decisão |
| **Teste de origem** | [TF17, TF18, TF12](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R10 — Autenticar usuário |
| **Modo(s) de falha** | F17, F18, F12 |
| **Integrante responsável** | Integrante 4 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Modelar as combinações que determinam a resposta do endpoint de login.

## Pré-condições

- Usuário U existe; status pode variar entre testes

## Análise da técnica

**Condições:**
- **C1** — Credenciais corretas?
- **C2** — Status da conta = APROVADO?
- **C3** — Está em cooldown por excesso de tentativas?

**Ações:**
- **A1** — Emite token (200)
- **A2** — 401 (credenciais)
- **A3** — 403 (conta não aprovada/suspensa)
- **A4** — 429 (bloqueado)

| Condição / Ação | R1 | R2 | R3 | R4 | R5 | R6 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| C1 — Credenciais OK? | V | F | V | V | F | V |
| C2 — Aprovado? | V | - | F | V | V | V |
| C3 — Cooldown ativo? | F | F | F | V | V | V |
| **Resultado** | A1 | A2 | A3 | A4 | A4 | A4 |

## Casos de teste

| # | Regra | Cenário | Esperado |
|:-:|:-:|---|---|
| 1 | R1 | Credenciais OK, aprovado, sem cooldown | 200 + token |
| 2 | R2 | Senha errada, sem cooldown | 401 |
| 3 | R3 | Credenciais OK, conta PENDENTE | 403 |
| 4 | R4 | Credenciais OK, aprovado, em cooldown | 429 (cooldown tem prioridade) |
| 5 | R5 | Senha errada, em cooldown | 429 |
| 6 | R6 | Credenciais OK, pendente, em cooldown | 429 |

## Pós-condições

- Prioridade na resposta: cooldown > credenciais > status
- Cada caso é logado em audit_log
