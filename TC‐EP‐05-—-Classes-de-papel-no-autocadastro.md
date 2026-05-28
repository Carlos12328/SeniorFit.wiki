# TC-EP-05 — Classes de papel no autocadastro

| Campo | Valor |
|---|---|
| **ID** | TC-EP-05 |
| **Técnica** | Partição de Equivalência |
| **Teste de origem** | [T13, T15](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R7 — Gerenciar usuários |
| **Modo(s) de falha** | F12 — Profissional opera sem autorização |
| **Integrante responsável** | Integrante 3 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Validar que o autocadastro só aceite papéis permitidos pelo fluxo público (profissional e acompanhante), rejeitando qualquer outro.

## Pré-condições

- Tela pública de autocadastro acessível

## Análise da técnica

| Classe | Papel | Tipo |
|---|---|:-:|
| C1 | profissional | ✅ aceita (com aprovação pendente) |
| C2 | acompanhante | ✅ aceita (sem necessidade de aprovação para criar conta) |
| C3 | admin | ❌ negada (não pode autocadastrar) |
| C4 | string vazia / ausente | ❌ negada |
| C5 | papel inexistente (ex.: "superuser") | ❌ negada |

## Casos de teste

| # | Classe | papel | Esperado |
|:-:|:-:|---|---|
| 1 | C1 | "profissional" | Conta criada com status PENDENTE_APROVACAO |
| 2 | C2 | "acompanhante" | Conta criada com status ATIVA |
| 3 | C3 | "admin" | HTTP 403 "Papel não permitido por autocadastro" |
| 4 | C4 | "" | HTTP 400 "Selecione um papel" |
| 5 | C5 | "superuser" | HTTP 400 "Papel inválido" |

## Pós-condições

- Casos 1 e 2 criam registros em usuario
- Caso 1 também gera notificação para o admin
- Casos 3–5 não criam registros nem geram notificações
