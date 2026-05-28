# TC-EP-08 — Classes de acesso a rotas protegidas

| Campo | Valor |
|---|---|
| **ID** | TC-EP-08 |
| **Técnica** | Partição de Equivalência |
| **Teste de origem** | [TF19](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R11 — Segurança de acesso |
| **Modo(s) de falha** | F19 — Funcionalidade acessível via URL direta |
| **Integrante responsável** | Integrante 4 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Garantir que toda rota protegida exige token válido, rejeitando ausência, expiração e manipulação.

## Pré-condições

- Endpoint protegido GET /idosos disponível
- Token T válido emitido recentemente; token T_exp expirado; token T_alt com assinatura alterada

## Análise da técnica

| Classe | Header Authorization | Tipo |
|---|---|:-:|
| C1 | Bearer T (válido) | ✅ |
| C2 | ausente | ❌ |
| C3 | Bearer T_exp (expirado) | ❌ |
| C4 | Bearer T_alt (assinatura inválida) | ❌ |
| C5 | Bearer (vazio) | ❌ |
| C6 | Basic xxxx (esquema errado) | ❌ |

## Casos de teste

| # | Classe | Header | Esperado |
|:-:|:-:|---|---|
| 1 | C1 | Bearer T | 200 |
| 2 | C2 | (ausente) | 401 |
| 3 | C3 | Bearer T_exp | 401 "Token expirado" |
| 4 | C4 | Bearer T_alt | 401 "Token inválido" |
| 5 | C5 | Bearer (vazio) | 401 |
| 6 | C6 | Basic xxxx | 401 "Esquema de autenticação não suportado" |

## Pós-condições

- Apenas C1 acessa o recurso
- Frontend: rotas protegidas redirecionam para login em C2–C6
