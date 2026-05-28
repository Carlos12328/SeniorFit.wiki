# TC-DT-06 — Fluxo completo: cadastro, aprovação e vinculação

| Campo | Valor |
|---|---|
| **ID** | TC-DT-06 |
| **Técnica** | Tabela de Decisão |
| **Teste de origem** | [T11, T13, TF12](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R7 — Gerenciar usuários |
| **Modo(s) de falha** | F12 |
| **Integrante responsável** | Integrante 3 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Modelar as principais combinações do fluxo de gestão de usuários: autocadastro → aprovação (quando aplicável) → vinculação a idoso.

## Pré-condições

- Sistema com Admin ativo e pelo menos um idoso cadastrado

## Análise da técnica

**Condições:**
- **C1** — Papel selecionado no autocadastro
- **C2** — Admin aprovou (se aplicável)
- **C3** — Profissional ou Admin vinculou ao idoso

**Ações:**
- **A1** — Conta criada
- **A2** — Acesso pleno ao papel
- **A3** — Acesso ao histórico de um idoso

| Condição / Ação | R1 | R2 | R3 | R4 |
|---|:-:|:-:|:-:|:-:|
| C1 — Papel | profissional | profissional | acompanhante | acompanhante |
| C2 — Admin aprovou? | F | V | n/a | n/a |
| C3 — Vinculado a idoso? | F | F | F | V |
| **Resultado** | A1 | A1+A2 | A1 | A1+A3 |

## Casos de teste

| # | Regra | Cenário | Esperado |
|:-:|:-:|---|---|
| 1 | R1 | Profissional faz autocadastro; admin **não** aprovou | Conta em PENDENTE; sem acesso |
| 2 | R2 | Admin aprova o profissional de R1 | Acesso pleno; pode criar idosos, atividades, vincular acompanhantes |
| 3 | R3 | Acompanhante faz autocadastro; ainda sem vínculo | Conta ATIVA; sem acesso a nenhum histórico de idoso |
| 4 | R4 | Profissional vincula o acompanhante de R3 ao Idoso A | Acompanhante passa a ver histórico do Idoso A |

## Pós-condições

- Cada transição gera evento no log de auditoria
- Nenhuma combinação cria conta em estado inconsistente
