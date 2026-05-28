# TC-BVA-06 — Bordas da concorrência em atualização de módulos

| Campo | Valor |
|---|---|
| **ID** | TC-BVA-06 |
| **Técnica** | Análise de Valor de Borda |
| **Teste de origem** | [TF16](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R9 — Definir acesso a módulos |
| **Modo(s) de falha** | F16 — Configuração de módulos revertida sem intervenção |
| **Integrante responsável** | Integrante 3 |
| **Prioridade** | Média |
| **Status** | P |

## Objetivo

Verificar que duas atualizações concorrentes do conjunto de módulos permitidos para um papel não revertem silenciosamente uma à outra.

## Pré-condições

- Admin acessa o painel de configuração de módulos por papel
- Capacidade de disparar duas requisições com timestamps controlados (T₁ e T₂)

## Análise da técnica

Bordas testadas:

| Cenário | Ordem temporal |
|---|---|
| T₁ < T₂ | Requisição A começa antes de B e termina antes de B |
| T₁ = T₂ | Ambas chegam ao servidor no mesmo instante |
| T₁ < T₂ com sobreposição | A começa antes mas termina depois de B |

## Casos de teste

| # | Cenário | Esperado |
|:-:|---|---|
| 1 | Requisição A (módulos = {X,Y}) termina antes de B (módulos = {Y,Z}) | Estado final = {Y,Z} (última aceita vence) |
| 2 | A e B simultâneas | Serialização via lock; estado final é {X,Y} ou {Y,Z}, nunca um mix inesperado |
| 3 | A com sobreposição | Idem — última a obter o lock vence; ambas registradas em log |

## Pós-condições

- Nenhuma atualização é perdida sem aparecer no log de auditoria
- Estado final do registro é igual ao payload da requisição vencedora
