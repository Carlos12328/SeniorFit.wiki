# TC-EP-03 — Classes de vínculo entre idoso e atividade

| Campo | Valor |
|---|---|
| **ID** | TC-EP-03 |
| **Técnica** | Partição de Equivalência |
| **Teste de origem** | [T5, TF6](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R4 — Associar idoso à atividade |
| **Modo(s) de falha** | F6 — Atividade vinculada ao idoso errado |
| **Integrante responsável** | Integrante 2 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Garantir que o seletor de idoso no formulário só aceite associações válidas, rejeitando idosos fora do escopo do usuário e ausência de seleção.

## Pré-condições

- Usuário Profissional autenticado
- Idoso A vinculado ao profissional; Idoso B existente mas não vinculado; Idoso C inexistente

## Análise da técnica

| Classe | Descrição | Representante | Tipo |
|---|---|---|:-:|
| C1 | Idoso existente e vinculado | A | ✅ |
| C2 | Idoso existente mas não vinculado | B | ❌ |
| C3 | Idoso inexistente | id=99999 | ❌ |
| C4 | Sem seleção | null | ❌ |

## Casos de teste

| # | Classe | Entrada | Esperado |
|:-:|:-:|---|---|
| 1 | C1 | idoso_id = A | Atividade gravada e vinculada ao Idoso A |
| 2 | C2 | idoso_id = B | HTTP 403 "Idoso fora do escopo do usuário"; nada gravado |
| 3 | C3 | idoso_id = 99999 | HTTP 404 "Idoso não encontrado"; nada gravado |
| 4 | C4 | idoso_id ausente | HTTP 400 "Selecione um idoso"; nada gravado |

## Pós-condições

- Apenas caso 1 gera registro
- A confirmação visual antes do submit mostra o nome do idoso vinculado
