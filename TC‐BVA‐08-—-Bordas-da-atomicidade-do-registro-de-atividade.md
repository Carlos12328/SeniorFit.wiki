# TC-BVA-08 — Bordas da atomicidade do registro de atividade

| Campo | Valor |
|---|---|
| **ID** | TC-BVA-08 |
| **Técnica** | Análise de Valor de Borda |
| **Teste de origem** | [TF20](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R12 — Integridade dos registros |
| **Modo(s) de falha** | F20 — Registro salvo parcialmente após falha |
| **Integrante responsável** | Integrante 4 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Verificar que falhas simuladas em **cada momento da transação** (antes da escrita, no meio, e logo após o commit) resultam em estado consistente.

## Pré-condições

- Endpoint POST /atividade com transação envolvendo dois inserts (atividade + log)

## Análise da técnica

Bordas:

| Momento da falha | Antes do BEGIN | Entre BEGIN e COMMIT | Depois do COMMIT |
|---|:-:|:-:|:-:|
| Estado final | nada gravado | rollback total | dados consistentes |

## Casos de teste

| # | Momento da falha simulada | Esperado |
|:-:|---|---|
| 1 | Falha antes do BEGIN (validação no controller) | Nada gravado; HTTP 400/500 |
| 2 | Falha imediatamente após BEGIN (antes do 1º insert) | Nenhum dado gravado; rollback automático |
| 3 | Falha entre o 1º e o 2º insert | Rollback total — nenhum dos dois inserts persiste |
| 4 | Falha durante o COMMIT | DB pode reverter ou aplicar atomicamente — nunca estado parcial |
| 5 | Falha logo após o COMMIT (envio da resposta) | Dados gravados; cliente pode reenviar — idempotência evita duplicação |

## Pós-condições

- Em todos os casos: ou tudo foi gravado, ou nada foi gravado
- Caso 5 depende da idempotência testada em TC-DT-01
