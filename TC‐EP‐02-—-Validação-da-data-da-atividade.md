# TC-EP-02 — Validação da data da atividade

| Campo | Valor |
|---|---|
| **ID** | TC-EP-02 |
| **Técnica** | Partição de Equivalência |
| **Teste de origem** | [TF3](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R2 — Registrar data da atividade |
| **Modo(s) de falha** | F3 — Data futura aceita pelo sistema |
| **Integrante responsável** | Integrante 1 |
| **Prioridade** | Média |
| **Status** | P |

## Objetivo

Garantir que o campo *data* aceite somente datas iguais ou anteriores à data atual e dentro de um intervalo histórico plausível.

## Pré-condições

- Usuário autenticado
- Data atual do servidor é conhecida (referência: hoje = D)
- Tela de "Registrar atividade" aberta com idoso e duração já preenchidos

## Análise da técnica

Classes de equivalência para o campo **data**:

| Classe | Faixa | Representante (com D = hoje) | Tipo |
|---|---|:-:|:-:|
| C1 | data ≤ D e dentro de 5 anos | D − 30 dias | ✅ Válida |
| C2 | data = D (hoje) | D | ✅ Válida |
| C3 | data > D (futuro) | D + 1 dia | ❌ Inválida |
| C4 | data muito antiga (> 5 anos) | D − 10 anos | ❌ Inválida |
| C5 | formato inválido | "31/02/2025" | ❌ Inválida |
| C6 | data vazia | "" | ❌ Inválida |

## Casos de teste

| # | Classe | Entrada | Resultado esperado |
|:-:|:-:|---|---|
| 1 | C1 | D − 30 | Atividade gravada com a data |
| 2 | C2 | D | Atividade gravada com a data de hoje |
| 3 | C3 | D + 1 | Erro: "Não é possível registrar atividade futura" |
| 4 | C4 | D − 10 anos | Erro: "Data fora do intervalo permitido" |
| 5 | C5 | 31/02/2025 | Erro: "Data inválida"; submit bloqueado |
| 6 | C6 | (vazio) | Erro: "Campo obrigatório"; submit bloqueado |

## Pós-condições

- Casos 1 e 2 criam registros com a data exata informada
- Casos 3–6 não criam registros
- Em C5/C6 o submit é impedido pelo frontend; em C3/C4 a API também rejeita (defesa em profundidade)
