# Análise e Controle de Risco de Produto

Esta página documenta a análise FMEA (*Failure Mode and Effects Analysis*) do produto **SeniorFit**, identificando os modos de falha de produto para cada comportamento especificado nos requisitos funcionais (RF) e não funcionais (RNF). A análise segue a metodologia descrita em CARPINETTI (2016) e LOZADA et al. (2018).

> **Escopo:** apenas falhas de produto (comportamento esperado do sistema vs. comportamento real). Aspectos de processo, gestão e operação estão fora do escopo desta análise.

---

## Sumário Executivo

```mermaid
pie showData
    title Distribuicao por criticidade
    "Alto (RPN >= 120)" : 7
    "Medio-alto (90-119)" : 9
    "Medio (50-89)" : 8
    "Baixo (< 50)" : 1
```

| Indicador | Valor |
|---|---|
| Total de modos de falha | **25** |
| RPN máximo | **150** (MF03 — fuso horário) |
| RPN médio | **94,4** |
| RPN mediano | **96** |
| % itens com RPN ≥ 120 (crítico) | **28%** (7 de 25) |
| % itens que exigem ação (RPN ≥ 90) | **64%** (16 de 25) |

---

## Tabela FMEA

**Legenda de criticidade do RPN:**
- 🔴 **Alto** — RPN ≥ 120 → ação corretiva imediata
- 🟠 **Médio-alto** — RPN 90–119 → ação de curto prazo
- 🟡 **Médio** — RPN 50–89 → monitorar e planejar ação
- 🟢 **Baixo** — RPN < 50 → aceitável com revisão periódica

**Escala de pontuação:** Severidade (S), Ocorrência (O) e Detecção (D) variam de 1 (mínimo) a 10 (máximo). RPN = S × O × D.

| # | Req. | Função do Produto | Modo de Falha | Efeito | Causa Raiz | S | O | D | RPN | Criticidade |
|---|------|-------------------|---------------|--------|------------|---|---|---|-----|-------------|
| MF01 | RF01 | Registrar atividade | Atividade registrada sem autenticação válida | Dados corrompidos ou acesso não autorizado | Falha na validação de sessão no backend | 8 | 3 | 3 | **72** | 🟡 |
| MF02 | RF01 | Registrar atividade | Registro duplicado da mesma atividade | Histórico incorreto; métricas de frequência distorcidas | Ausência de controle de idempotência | 6 | 5 | 4 | **120** | 🔴 |
| MF03 | RF02 | Registrar data | Data registrada no fuso horário incorreto | Atividade aparece em dia errado no histórico | Conversão de timezone ausente ou inconsistente | 5 | 6 | 5 | **150** | 🔴 |
| MF04 | RF02 | Registrar data | Data futura aceita pelo sistema | Registro inválido; relatórios distorcidos | Ausência de validação de data máxima (hoje) | 4 | 7 | 3 | **84** | 🟡 |
| MF05 | RF03 | Registrar duração | Duração negativa ou zero aceita | Dados inválidos armazenados; falha no cálculo de frequência | Campo de duração sem validação de range | 5 | 6 | 3 | **90** | 🟠 |
| MF06 | RF03 | Registrar duração | Duração perdida após erro de rede durante envio | Registro incompleto; usuário precisa reinserir dados | Ausência de persistência local temporária (cache/draft) | 5 | 5 | 5 | **125** | 🔴 |
| MF07 | RF04 | Associar idoso à atividade | Atividade vinculada ao idoso errado | Dados de saúde mesclados; decisões clínicas incorretas | Race condition ou seleção ambígua de idoso no formulário | 9 | 3 | 4 | **108** | 🟠 |
| MF08 | RF04 | Associar idoso à atividade | Idoso desvinculado do sistema após registro | Atividade órfã; perda de histórico do idoso | Falta de constraint de integridade referencial no banco | 7 | 2 | 4 | **56** | 🟡 |
| MF09 | RF05 | Visualizar histórico | Histórico exibe atividades de outro idoso | Violação de privacidade; risco de decisões incorretas | Filtro por idoso ausente ou ineficaz na query SQL | 9 | 3 | 3 | **81** | 🟡 |
| MF10 | RF05 | Visualizar histórico | Histórico não carrega (timeout) | Usuário sem acesso às informações; degradação do serviço | Query sem índice em tabela grande; ausência de paginação | 6 | 5 | 4 | **120** | 🔴 |
| MF11 | RF06 | Calcular frequência | Frequência exibida de forma incorreta (contagem errada) | Relatório enganoso para responsáveis e profissionais | Bug na lógica de agrupamento por período | 7 | 4 | 4 | **112** | 🟠 |
| MF12 | RF06 | Calcular frequência | Frequência não atualiza após novo registro | Dashboard desatualizado; decisões baseadas em dados velhos | Cache de frequência não invalidado ao inserir registro | 6 | 5 | 3 | **90** | 🟠 |
| MF13 | RF07 | Gerenciar usuários | Responsável criado sem papel definido | Usuário sem permissões ou com permissões padrão indevidas | Campo de papel não obrigatório no cadastro | 6 | 4 | 3 | **72** | 🟡 |
| MF14 | RF07 | Gerenciar usuários | Link de acesso enviado para e-mail incorreto | Responsável legítimo sem acesso; terceiro acessa o sistema | E-mail informado sem confirmação ou validação de formato | 8 | 4 | 4 | **128** | 🔴 |
| MF15 | RF08 | Definir nível de acesso | Nível de acesso não aplicado após configuração | Usuário acessa funcionalidades além do permitido | Atualização de papel não propagada para sessão ativa | 8 | 4 | 3 | **96** | 🟠 |
| MF16 | RF08 | Definir nível de acesso | Rebaixamento de permissão não surte efeito imediato | Usuário continua acessando dados após revogação | Token JWT longo sem verificação de estado no servidor | 9 | 4 | 3 | **108** | 🟠 |
| MF17 | RF09 | Definir acesso a módulos | Módulo acessível mesmo sem permissão configurada | Acesso indevido a dados do idoso | Verificação de permissão ausente no lado do servidor | 9 | 3 | 2 | **54** | 🟡 |
| MF18 | RF09 | Definir acesso a módulos | Configuração de módulos revertida sem intervenção | Permissões inconsistentes; falha de segurança silenciosa | Ausência de lock em transação de atualização de permissões | 7 | 3 | 5 | **105** | 🟠 |
| MF19 | RF10 | Autenticar usuário | Login aceito com credenciais inválidas | Acesso não autorizado ao sistema | Falha na comparação de hash de senha | 10 | 2 | 2 | **40** | 🟢 |
| MF20 | RF10 | Autenticar usuário | Sem bloqueio após tentativas excessivas de login | Sistema vulnerável a ataque de força bruta | Ausência de rate limiting por IP/usuário | 8 | 4 | 3 | **96** | 🟠 |
| MF21 | RNF01 | Segurança de acesso | Funcionalidade acessível via URL direta sem autenticação | Bypass da tela de login; acesso não autorizado | Proteção de rota implementada apenas no frontend | 9 | 4 | 2 | **72** | 🟡 |
| MF22 | RNF02 | Controle de permissões | Permissão verificada apenas no frontend | Usuário manipula JS e acessa dados restritos | Backend não valida permissões por endpoint | 9 | 3 | 2 | **54** | 🟡 |
| MF23 | RNF03 | Usabilidade do registro | Formulário exige campos desnecessários causando abandono | Baixa taxa de registro; dados incompletos no histórico | Escopo mal definido dos campos obrigatórios | 4 | 5 | 6 | **120** | 🔴 |
| MF24 | RNF04 | Desempenho do histórico | Histórico demora >5s para carregar | Abandono da funcionalidade; experiência degradada | Ausência de paginação e índices no banco de dados | 5 | 6 | 4 | **120** | 🔴 |
| MF25 | RNF05 | Integridade dos registros | Registro salvo parcialmente após falha de conexão | Dados corrompidos ou incompletos no histórico | Ausência de transação atômica no serviço de registro | 8 | 4 | 3 | **96** | 🟠 |

> **Total de modos de falha levantados:** 25 (5 por integrante × 4 integrantes)

---

## Distribuição por Criticidade

```mermaid
xychart-beta
    title "Quantidade de modos de falha por faixa de RPN"
    x-axis ["🟢 Baixo (<50)", "🟡 Médio (50-89)", "🟠 Médio-alto (90-119)", "🔴 Alto (≥120)"]
    y-axis "Quantidade de MFs" 0 --> 10
    bar [1, 8, 9, 7]
```

| Criticidade | Faixa RPN | Quantidade | % | Modos de Falha |
|-------------|-----------|------------|---|----------------|
| 🔴 Alto | ≥ 120 | **7** | 28% | MF02, MF03, MF06, MF10, MF14, MF23, MF24 |
| 🟠 Médio-alto | 90–119 | **9** | 36% | MF05, MF07, MF11, MF12, MF15, MF16, MF18, MF20, MF25 |
| 🟡 Médio | 50–89 | **8** | 32% | MF01, MF04, MF08, MF09, MF13, MF17, MF21, MF22 |
| 🟢 Baixo | < 50 | **1** | 4% | MF19 |
| **Total** | — | **25** | **100%** | — |

---

## Top 7 Modos de Falha por RPN

```mermaid
xychart-beta
    title "Top 7 modos de falha por RPN (todos acima do limiar crítico de 120)"
    x-axis ["MF03", "MF14", "MF06", "MF02", "MF10", "MF23", "MF24"]
    y-axis "RPN (S × O × D)" 0 --> 160
    bar [150, 128, 125, 120, 120, 120, 120]
```

| Ranking | ID | Modo de Falha | Requisito | S | O | D | RPN |
|---------|----|----|-----------|---|---|---|-----|
| 🥇 1º | **MF03** | Data registrada no fuso horário incorreto | RF02 | 5 | 6 | 5 | **150** |
| 🥈 2º | **MF14** | Link de acesso enviado para e-mail incorreto | RF07 | 8 | 4 | 4 | **128** |
| 🥉 3º | **MF06** | Duração perdida após erro de rede durante envio | RF03 | 5 | 5 | 5 | **125** |
| 4º | **MF02** | Registro duplicado da mesma atividade | RF01 | 6 | 5 | 4 | **120** |
| 4º | **MF10** | Histórico não carrega (timeout) | RF05 | 6 | 5 | 4 | **120** |
| 4º | **MF23** | Formulário exige campos desnecessários | RNF03 | 4 | 5 | 6 | **120** |
| 4º | **MF24** | Histórico demora >5s para carregar | RNF04 | 5 | 6 | 4 | **120** |

---

## Matriz FMEA — Severidade × Ocorrência

A tabela abaixo (heatmap) posiciona cada modo de falha no cruzamento **Severidade (linha) × Ocorrência (coluna)**. As linhas estão em ordem decrescente de severidade e as colunas em ordem crescente de ocorrência — portanto, **quanto mais acima e mais à direita uma célula, maior a prioridade do modo de falha**. O canto superior-direito concentra os itens críticos.

### Heatmap S × O

| **S \ O** | **2** | **3** | **4** | **5** | **6** | **7** |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **10** | 🟢 MF19 | | | | | |
| **9** | | 🟡 MF07<br>🟡 MF09<br>🟡 MF17<br>🟡 MF22 | 🟠 MF16<br>🟡 MF21 | | | |
| **8** | | 🟡 MF01 | 🔴 MF14<br>🟠 MF15<br>🟠 MF20<br>🟠 MF25 | | | |
| **7** | 🟡 MF08 | 🟠 MF18 | 🟠 MF11 | | | |
| **6** | | | 🟡 MF13 | 🔴 MF02<br>🔴 MF10<br>🟠 MF12 | | |
| **5** | | | | 🔴 MF06 | 🔴 MF03<br>🟠 MF05<br>🔴 MF24 | |
| **4** | | | | 🔴 MF23 | | 🟡 MF04 |

### Interpretação da Matriz

| Zona | Critério | Ação | MFs |
|------|----------|------|-----|
| **Crítica** | S ≥ 7 **e** O ≥ 4 | Ação corretiva imediata; bloqueio de release | MF11, MF14, MF15, MF16, MF20, MF21, MF25 |
| **Alta** | S ≥ 5 **e** O ≥ 5 | Ação planejada para próxima sprint | MF02, MF03, MF06, MF10, MF12, MF24 |
| **Moderada** | S ≥ 4 **ou** O ≥ 4 | Monitoramento contínuo | MF04, MF05, MF13, MF18, MF23 |
| **Aceitável** | S < 4 **e** O < 4 | Revisão periódica | (nenhum) |

---

## Distribuição por Requisito

```mermaid
xychart-beta
    title "Soma de RPN por requisito (peso total de risco por funcionalidade)"
    x-axis ["RF01", "RF02", "RF03", "RF04", "RF05", "RF06", "RF07", "RF08", "RF09", "RF10", "RNF01", "RNF02", "RNF03", "RNF04", "RNF05"]
    y-axis "RPN acumulado" 0 --> 250
    bar [192, 234, 215, 164, 201, 202, 200, 204, 159, 136, 72, 54, 120, 120, 96]
```

| Requisito | Função | Nº de MFs | RPN acumulado | RPN médio |
|---|---|:-:|:-:|:-:|
| RF02 | Registrar data | 2 | **234** | 117 |
| RF03 | Registrar duração | 2 | **215** | 107,5 |
| RF08 | Definir nível de acesso | 2 | **204** | 102 |
| RF06 | Calcular frequência | 2 | **202** | 101 |
| RF05 | Visualizar histórico | 2 | **201** | 100,5 |
| RF07 | Gerenciar usuários | 2 | **200** | 100 |
| RF01 | Registrar atividade | 2 | **192** | 96 |
| RF04 | Associar idoso à atividade | 2 | **164** | 82 |
| RF09 | Definir acesso a módulos | 2 | **159** | 79,5 |
| RF10 | Autenticar usuário | 2 | **136** | 68 |
| RNF03 | Usabilidade do registro | 1 | **120** | 120 |
| RNF04 | Desempenho do histórico | 1 | **120** | 120 |
| RNF05 | Integridade dos registros | 1 | **96** | 96 |
| RNF01 | Segurança de acesso | 1 | **72** | 72 |
| RNF02 | Controle de permissões | 1 | **54** | 54 |

---

## Distribuição por Categoria de Causa Raiz

```mermaid
pie showData
    title Modos de falha agrupados por categoria de causa raiz
    "Validação de entrada" : 6
    "Autorização e sessão" : 6
    "Persistência e transações" : 5
    "Performance e cache" : 4
    "UX e formulários" : 2
    "Integridade referencial" : 2
```

| Categoria | MFs | Observação |
|---|---|---|
| Validação de entrada | MF01, MF03, MF04, MF05, MF13, MF14 | Falta de checagem antes de gravar |
| Autorização e sessão | MF15, MF16, MF17, MF20, MF21, MF22 | Permissões e bloqueios |
| Persistência e transações | MF06, MF18, MF19, MF23, MF25 | Atomicidade e consistência |
| Performance e cache | MF02, MF10, MF12, MF24 | Otimização e invalidação |
| UX e formulários | MF07, MF23 | Ambiguidade na coleta de dados |
| Integridade referencial | MF08, MF09 | Constraints do banco |

[Análise-e-Controle-de-Risco-de-Produto (1).md](https://github.com/user-attachments/files/28310933/Analise-e-Controle-de-Risco-de-Produto.1.md)
[Análise-e-Controle-de-Risco-de-Produto (1).md](https://github.com/user-attachments/files/28310933/Analise-e-Controle-de-Risco-de-Produto.1.md)
