# TC-DT-02 — Recuperação do formulário após falha de rede

| Campo | Valor |
|---|---|
| **ID** | TC-DT-02 |
| **Técnica** | Tabela de Decisão |
| **Teste de origem** | [TF5](10.-Monitoramento:-Rastreabilidade) |
| **Requisito(s)** | R3 — Registrar duração |
| **Modo(s) de falha** | F5 — Duração perdida após erro de rede |
| **Integrante responsável** | Integrante 1 |
| **Prioridade** | Alta |
| **Status** | P |

## Objetivo

Modelar as combinações de estado de rede × draft local × ação do usuário para garantir que dados digitados nunca sejam perdidos por falha de conexão.

## Pré-condições

- Formulário de registro de atividade aberto e preenchido (idoso, data, duração)
- Aplicação suporta armazenamento local (localStorage / IndexedDB) habilitado

## Análise da técnica

**Condições:**
- **C1** — Rede disponível no momento do submit
- **C2** — Draft local salvo automaticamente após digitação
- **C3** — Usuário aciona novamente o submit após detectar falha

**Ações:**
- **A1** — Persistir no servidor
- **A2** — Salvar draft local e mostrar aviso
- **A3** — Restaurar dados do draft no formulário
- **A4** — Reenviar automaticamente e limpar draft

**Tabela:**

| Condição / Ação | R1 | R2 | R3 | R4 |
|---|:-:|:-:|:-:|:-:|
| C1 — Rede no submit? | V | F | F | F → V |
| C2 — Draft salvo? | - | V | V | V |
| C3 — Usuário tenta de novo? | - | - | V | - (auto) |
| **Resultado** | A1 | A2 | A2 + A3 | A4 |

## Casos de teste

| # | Regra | Cenário | Esperado |
|:-:|:-:|---|---|
| 1 | R1 | Rede normal; submeter | HTTP 201; nada no localStorage |
| 2 | R2 | Desligar rede; submeter | Aviso "Sem conexão — dados salvos localmente"; draft no localStorage |
| 3 | R3 | (após R2) recarregar página; abrir formulário | Campos preenchidos automaticamente com o draft |
| 4 | R4 | (após R2) religar a rede | Submit automático em background; HTTP 201; draft removido |

## Pós-condições

- Casos 1 e 4 produzem registro no banco
- Caso 3 confirma que a UX preserva contexto
- localStorage limpa o draft somente após confirmação HTTP 201 do backend
