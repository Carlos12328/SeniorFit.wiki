# TC-DT-05 — Matriz de permissões por papel × módulo

| Campo | Valor |
|---|---|
| **ID** | TC-DT-05 |
| **Técnica** | Tabela de Decisão |
| **Teste de origem** | [T16, TF15](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R9 — Definir acesso a módulos |
| **Modo(s) de falha** | F15 — Módulo acessível sem permissão |
| **Integrante responsável** | Integrante 3 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Modelar a matriz codificada de papel × módulo e verificar que cada cruzamento retorna o acesso correto.

## Pré-condições

- Usuários cadastrados com papéis: Admin, Profissional, Acompanhante (todos ativos)

## Análise da técnica

**Condições:**
- **C1** — Papel do usuário
- **C2** — Módulo solicitado

**Ação:**
- **A1** — Acesso liberado (200)
- **A2** — Acesso negado (403)

| Condição / Ação | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| C1 — Papel | Admin | Admin | Admin | Profissional | Profissional | Profissional | Acompanhante | Acompanhante | Acompanhante |
| C2 — Módulo | Gestão de usuários | Idosos/Atividades | Histórico | Gestão de usuários | Idosos/Atividades | Histórico | Gestão de usuários | Idosos/Atividades | Histórico (vinculado) |
| **Resultado** | A1 | A1 | A1 | A2 | A1 | A1 | A2 | A2 | A1 |

## Casos de teste

| # | Regra | Papel / Módulo | Esperado |
|:-:|:-:|---|---|
| 1 | R1 | Admin / Gestão | 200 |
| 2 | R2 | Admin / Idosos | 200 |
| 3 | R3 | Admin / Histórico | 200 |
| 4 | R4 | Profissional / Gestão | 403 |
| 5 | R5 | Profissional / Idosos | 200 |
| 6 | R6 | Profissional / Histórico | 200 |
| 7 | R7 | Acompanhante / Gestão | 403 |
| 8 | R8 | Acompanhante / Idosos | 403 |
| 9 | R9 | Acompanhante / Histórico (seu idoso) | 200 |

## Pós-condições

- Cada 403 é logado
- A matriz codificada coincide com a tabela acima
