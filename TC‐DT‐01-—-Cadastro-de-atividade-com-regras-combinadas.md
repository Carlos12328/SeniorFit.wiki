# TC-DT-01 — Cadastro de atividade com regras combinadas

| Campo | Valor |
|---|---|
| **ID** | TC-DT-01 |
| **Técnica** | Tabela de Decisão |
| **Teste de origem** | [T1, TF1, TF2](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R1 — Registrar atividade |
| **Modo(s) de falha** | F1 — Sem autenticação; F2 — Duplicidade |
| **Integrante responsável** | Integrante 1 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Modelar todas as combinações relevantes das condições que governam a criação de uma atividade: autenticação, seleção de idoso, validade dos campos e detecção de duplicata.

## Pré-condições

- Existe pelo menos um idoso A vinculado ao profissional logado
- Existe pelo menos um idoso B **não** vinculado ao profissional
- Endpoint POST /atividade exposto pelo backend

## Análise da técnica

**Condições:**
- **C1** — Token JWT válido enviado
- **C2** — Idoso selecionado existe e está vinculado ao usuário
- **C3** — Campos (data, duração) atendem às validações
- **C4** — Já existe registro idêntico nas últimas 24h (mesmo idoso, mesma data, mesmo tipo, mesma duração)

**Ações:**
- **A1** — Persistir atividade (HTTP 201)
- **A2** — Rejeitar com 401 (não autenticado)
- **A3** — Rejeitar com 403 (idoso fora do escopo)
- **A4** — Rejeitar com 400 (validação)
- **A5** — Rejeitar com 409 (duplicidade)

**Tabela de decisão:**

| Condição / Ação | R1 | R2 | R3 | R4 | R5 |
|---|:-:|:-:|:-:|:-:|:-:|
| C1 — Token válido? | V | F | V | V | V |
| C2 — Idoso vinculado? | V | - | F | V | V |
| C3 — Campos válidos? | V | - | - | F | V |
| C4 — Duplicata? | F | - | - | - | V |
| **Resultado** | A1 | A2 | A3 | A4 | A5 |

## Casos de teste

| # | Regra | Entrada | Esperado |
|:-:|:-:|---|---|
| 1 | R1 | Token OK; idoso A; duração 45; data hoje; sem duplicata | HTTP 201; registro criado |
| 2 | R2 | Sem header Authorization; idoso A; duração 45 | HTTP 401; nada gravado |
| 3 | R3 | Token OK; idoso B (não vinculado); duração 45 | HTTP 403; nada gravado |
| 4 | R4 | Token OK; idoso A; duração -5 | HTTP 400; nada gravado |
| 5 | R5 | Token OK; idoso A; duração 45; já existe registro idêntico | HTTP 409; nenhum 2º registro |

## Pós-condições

- Apenas R1 gera novo registro
- Log de auditoria registra todas as 5 tentativas com o motivo da rejeição
