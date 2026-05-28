# TC-DT-04 — Atualização da frequência após inserção/remoção

| Campo | Valor |
|---|---|
| **ID** | TC-DT-04 |
| **Técnica** | Tabela de Decisão |
| **Teste de origem** | [TF11](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R6 — Calcular frequência |
| **Modo(s) de falha** | F11 — Frequência não atualiza após registro |
| **Integrante responsável** | Integrante 2 |
| **Prioridade** | Média |
| **Status** | P |

## Objetivo

Modelar a interação entre operação no histórico × cache × período corrente para validar que o painel de frequência é sempre consistente.

## Pré-condições

- Painel de frequência exibido para Idoso A com valor inicial = N

## Análise da técnica

**Condições:**
- **C1** — Operação: Inserção (I) / Remoção (R) / Edição de duração (E)
- **C2** — A atividade afetada está dentro do período exibido?
- **C3** — Painel foi recarregado após a operação?

**Ação:**
- **A1** — Painel exibe valor atualizado
- **A2** — Painel exibe valor antigo (bug a evitar)

| Condição / Ação | R1 | R2 | R3 | R4 | R5 |
|---|:-:|:-:|:-:|:-:|:-:|
| C1 — Operação | I | R | E | I | I |
| C2 — Dentro do período? | V | V | V | F | V |
| C3 — Recarregou? | V | V | V | V | F (espera 2s) |
| **Esperado** | N+1 | N−1 | N (duração não muda count) | N | N+1 (auto-refresh) |

## Casos de teste

| # | Regra | Cenário | Esperado |
|:-:|:-:|---|---|
| 1 | R1 | Inserir atividade hoje e recarregar | Painel mostra N+1 |
| 2 | R2 | Remover atividade desta semana e recarregar | Painel mostra N−1 |
| 3 | R3 | Editar duração de uma atividade desta semana | Painel continua N (contagem não muda) |
| 4 | R4 | Inserir atividade em mês anterior | Painel atual continua N |
| 5 | R5 | Inserir atividade hoje sem recarregar | Painel atualiza para N+1 em até 2s |

## Pós-condições

- Cache de frequência invalidado a cada operação de escrita
- Tempo de propagação < 2s em todos os casos
