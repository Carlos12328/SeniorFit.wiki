# TC-EP-01 — Validação da duração da atividade

| Campo | Valor |
|---|---|
| **ID** | TC-EP-01 |
| **Técnica** | Partição de Equivalência |
| **Teste de origem** | [TF4](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R3 — Registrar duração |
| **Modo(s) de falha** | F4 — Duração negativa ou zero aceita |
| **Integrante responsável** | Integrante 1 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Garantir que o campo *duração* (em minutos) só aceite valores que façam sentido para uma atividade real (valor inteiro positivo dentro de um limite razoável), rejeitando todos os demais.

## Pré-condições

- Usuário autenticado como **Profissional** ativo no sistema
- Pelo menos **um idoso cadastrado** e vinculado ao profissional
- Tela de "Registrar atividade" aberta com idoso e data já preenchidos

## Análise da técnica

Classes de equivalência identificadas para o campo **duração** (minutos):

| Classe | Faixa | Representante | Tipo |
|---|---|:-:|:-:|
| C1 | 1 ≤ duração ≤ 480 | 45 | ✅ Válida |
| C2 | duração = 0 | 0 | ❌ Inválida |
| C3 | duração < 0 | -10 | ❌ Inválida |
| C4 | duração > 480 | 600 | ❌ Inválida |
| C5 | duração não numérica | "abc" | ❌ Inválida |
| C6 | duração vazia | "" / null | ❌ Inválida |

## Casos de teste

Um representante por classe.

| # | Classe | Entrada (duração) | Resultado esperado |
|:-:|:-:|---|---|
| 1 | C1 | 45 | Atividade gravada com sucesso; histórico exibe "45 min" |
| 2 | C2 | 0 | Erro: "Informe uma duração maior que zero"; nada gravado |
| 3 | C3 | -10 | Erro: "Duração inválida"; HTTP 400; nada gravado |
| 4 | C4 | 600 | Erro: "Duração máxima é 480 minutos"; nada gravado |
| 5 | C5 | "abc" | Erro: "Apenas números são aceitos"; submit bloqueado |
| 6 | C6 | (vazio) | Erro: "Campo obrigatório"; submit bloqueado |

## Pós-condições

- Apenas o caso 1 cria um registro no banco
- Em casos 2–6, a tabela de atividade não recebe inserções
- Logs de validação registram a tentativa rejeitada (sem dados sensíveis)
