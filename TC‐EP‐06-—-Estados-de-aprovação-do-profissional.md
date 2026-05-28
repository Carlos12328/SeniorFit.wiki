# TC-EP-06 — Estados de aprovação do profissional

| Campo | Valor |
|---|---|
| **ID** | TC-EP-06 |
| **Técnica** | Partição de Equivalência |
| **Teste de origem** | [TF12](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R7 — Gerenciar usuários |
| **Modo(s) de falha** | F12 — Profissional opera sem autorização do admin |
| **Integrante responsável** | Integrante 3 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Verificar o comportamento do sistema para cada estado de aprovação possível do profissional ao tentar autenticar e operar.

## Pré-condições

- Profissional cadastrado no sistema

## Análise da técnica

| Classe | Status | Tipo |
|---|---|:-:|
| C1 | PENDENTE_APROVACAO | ❌ não pode operar |
| C2 | APROVADO | ✅ acesso normal |
| C3 | REJEITADO | ❌ não pode operar nem refazer login |
| C4 | SUSPENSO | ❌ não pode operar; pode ser reativado |
| C5 | DESATIVADO (excluído pelo admin) | ❌ login bloqueado permanentemente |

## Casos de teste

| # | Classe | Status | Tentativa | Esperado |
|:-:|:-:|---|---|---|
| 1 | C1 | PENDENTE | Login | HTTP 403 "Conta pendente de aprovação" |
| 2 | C2 | APROVADO | Login | HTTP 200 + token; pode criar idoso, atividade, vincular acompanhante |
| 3 | C3 | REJEITADO | Login | HTTP 403 "Conta rejeitada" |
| 4 | C4 | SUSPENSO | Login | HTTP 403 "Conta suspensa — contate o admin" |
| 5 | C5 | DESATIVADO | Login | HTTP 401 (como se não existisse) |

## Pós-condições

- Apenas C2 obtém sessão válida
- Cada negação é registrada em log de auditoria
