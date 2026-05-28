# TC-DT-03 — Isolamento do histórico por idoso e papel

| Campo | Valor |
|---|---|
| **ID** | TC-DT-03 |
| **Técnica** | Tabela de Decisão |
| **Teste de origem** | [TF8](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R5 — Visualizar histórico |
| **Modo(s) de falha** | F8 — Histórico exibe atividades de outro idoso |
| **Integrante responsável** | Integrante 2 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Modelar as combinações de papel × idoso vinculado × idoso solicitado para garantir que ninguém veja histórico de quem não deveria.

## Pré-condições

- Idoso A vinculado ao Acompanhante 1 e ao Profissional P
- Idoso B sem vínculo com Acompanhante 1

## Análise da técnica

**Condições:**
- **C1** — Papel do usuário: Admin / Profissional / Acompanhante
- **C2** — Usuário vinculado ao idoso solicitado?

**Ação:**
- **A1** — Retornar histórico
- **A2** — HTTP 403

| Condição / Ação | R1 | R2 | R3 | R4 | R5 |
|---|:-:|:-:|:-:|:-:|:-:|
| C1 — Papel | Admin | Profissional | Profissional | Acompanhante | Acompanhante |
| C2 — Vinculado? | - | V | F | V | F |
| **Resultado** | A1 | A1 | A2 | A1 | A2 |

## Casos de teste

| # | Regra | Quem solicita / qual idoso | Esperado |
|:-:|:-:|---|---|
| 1 | R1 | Admin / Idoso A | Histórico completo retornado |
| 2 | R2 | Profissional P / Idoso A | Histórico retornado |
| 3 | R3 | Profissional P / Idoso B (não vinculado) | HTTP 403 |
| 4 | R4 | Acompanhante 1 / Idoso A | Histórico retornado |
| 5 | R5 | Acompanhante 1 / Idoso B | HTTP 403 |

## Pós-condições

- Nenhuma alteração no banco
- Cada 403 fica registrado em log de segurança
