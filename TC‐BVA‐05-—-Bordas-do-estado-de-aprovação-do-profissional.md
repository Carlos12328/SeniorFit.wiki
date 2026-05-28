# TC-BVA-05 — Bordas do estado de aprovação do profissional

| Campo | Valor |
|---|---|
| **ID** | TC-BVA-05 |
| **Técnica** | Análise de Valor de Borda |
| **Teste de origem** | [TF12](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R7 — Gerenciar usuários |
| **Modo(s) de falha** | F12 — Profissional opera sem autorização do admin |
| **Integrante responsável** | Integrante 3 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Garantir que a transição do estado "pendente" para "aprovado" é atômica e que o instante exato da aprovação determina o acesso.

## Pré-condições

- Profissional P recém-cadastrado no estado PENDENTE_APROVACAO

## Análise da técnica

Borda crítica: instante T₀ no qual o admin executa a aprovação.

| Anterior | No limite | Seguinte |
|:-:|:-:|:-:|
| Antes de T₀ (status = PENDENTE) | Exatamente em T₀ (transição) | Após T₀ (status = APROVADO) |

## Casos de teste

| # | Momento da tentativa | Esperado |
|:-:|---|---|
| 1 | Login em T₀ − 1s | HTTP 403 |
| 2 | Login em T₀ (concorrente com a aprovação) | HTTP 403 **ou** 200 (atômica — nunca estado parcial) |
| 3 | Login em T₀ + 1s | HTTP 200; token concede todas as permissões do papel |
| 4 | Token obtido em T₀ − 5s, requisição feita em T₀ + 1s | Comportamento previsível (revalidação do status no servidor) |

## Pós-condições

- Não existem janelas em que o sistema retorne dados parciais (ex.: token com permissões erradas)
- Log marca explicitamente a transição com timestamp
