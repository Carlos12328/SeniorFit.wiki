# TC-EP-07 — Classes de credenciais no login

| Campo | Valor |
|---|---|
| **ID** | TC-EP-07 |
| **Técnica** | Partição de Equivalência |
| **Teste de origem** | [TF17](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R10 — Autenticar usuário |
| **Modo(s) de falha** | F17 — Login aceito com credenciais inválidas |
| **Integrante responsável** | Integrante 4 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Validar que o endpoint de login só conceda sessão para credenciais legítimas, rejeitando todas as demais classes.

## Pré-condições

- Usuário U cadastrado com senha S correta no banco (hash bcrypt)

## Análise da técnica

| Classe | Email | Senha | Tipo |
|---|---|---|:-:|
| C1 | U.email | S correta | ✅ |
| C2 | U.email | senha errada | ❌ |
| C3 | email inexistente | qualquer | ❌ |
| C4 | U.email | senha vazia | ❌ |
| C5 | U.email | senha como objeto ({"$ne":"x"}) | ❌ (NoSQL injection-like) |
| C6 | email mal formatado | qualquer | ❌ |

## Casos de teste

| # | Classe | Entrada | Esperado |
|:-:|:-:|---|---|
| 1 | C1 | (U.email, S) | HTTP 200 + token |
| 2 | C2 | (U.email, "errada") | HTTP 401 "Usuário ou senha inválidos" |
| 3 | C3 | ("naoexiste@x.com", "qualquer") | HTTP 401 (mesma mensagem genérica) |
| 4 | C4 | (U.email, "") | HTTP 400 "Senha obrigatória" |
| 5 | C5 | (U.email, {"$ne":"x"}) | HTTP 400 "Formato inválido" |
| 6 | C6 | ("emailruim", S) | HTTP 400 "Email inválido" |

## Pós-condições

- Apenas C1 cria sessão
- Mensagens 401 são idênticas para C2 e C3 (não vazam existência de email)
