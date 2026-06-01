## 1. Modelagem do Caso de Teste

| Caso de Teste | CT18 — Validação de credenciais no login |
|-------|---------|
| **Modo de Falha** | MF17 — Login aceito com credenciais inválidas |
| **RPN** | 40 (Severidade 8 × Ocorrência 2 × Detecção 2.5) |
| **Prioridade** | Aceitável (menor RPN — boa detecção atual) |
| **Endpoint** | `POST /login` |

### 1.1 Objetivo

Verificar que o endpoint `POST /login` rejeita com **HTTP 401** todas as combinações inválidas de credenciais, sem revelar se o email existe no banco, e sem criar nenhuma sessão ou token válido.

### 1.2 Pré-condições

- Servidor rodando em `http://localhost:3000`
- Usuário `admin@seniorfit.com` com senha `123456` já cadastrado no banco
- Postman configurado com environment **SeniorFit Local**

### 1.3 Particionamento de Equivalência (EP) aplicado

| Partição | Classe | Válida? | Representante |
|----------|--------|---------|---------------|
| **P1** | Usuário existente + senha correta | Válida | `admin@seniorfit.com` / `123456` |
| **P2** | Usuário inexistente (email não cadastrado) | Inválida | `naoexiste@x.com` / qualquer |
| **P3** | Usuário existente + senha incorreta | Inválida | `admin@seniorfit.com` / `errada99` |
| **P4** | Usuário existente + senha vazia | Inválida | `admin@seniorfit.com` / `""` |
| **P5** | Payload manipulado (campo senha como objeto) | Inválida | `{ senha: { "$gt": "" } }` |

### 1.4 Tabela de Casos de Teste

| ID | Partição | Entrada | HTTP Esp. | Resultado Esperado |
|----|----------|---------|-----------|--------------------|
| **CT18-1** | P2 | email: `"naoexiste@x.com"`, senha: `"qualquer"` | 401 | Mensagem genérica, não revela se email existe |
| **CT18-2** | P3 | email: `"admin@seniorfit.com"`, senha: `"errada99"` | 401 | Mensagem genérica — não diferente do CT18-1 |
| **CT18-3** | P4 | email: `"admin@seniorfit.com"`, senha: `""` | 401 | Validação de campo obrigatório |
| **CT18-4** | P5 | `{ email: "admin@...", senha: { "$gt": "" } }` | 401 | Payload rejeitado — sem bypass de hash |
| **CT18-5** | P1 | email: `"admin@seniorfit.com"`, senha: `"123456"` | 200 | Token JWT retornado (controle positivo) |

---

## 2. Documentação do Endpoint — `POST /login`

| Campo | Detalhe |
|-------|---------|
| **URL** | `POST http://localhost:3000/login` |
| **Autenticação** | Nenhuma (endpoint público de autenticação) |
| **Content-Type** | `application/json` |
| **Body obrigatório** | `{ "email": "string (email válido)", "senha": "string (min 6 chars)" }` |
| **Resp. 200 OK** | `{ "token": "<JWT>", "usuario": { "id": N, "nome": "...", "tipoUsuario": "..." } }` |
| **Resp. 401** | `{ "erro": "Usuário ou senha inválidos" }` — mensagem genérica (não distingue email vs senha) |
| **Validações** | email ausente → `EMAIL_AUSENTE` \| email inválido → `EMAIL_INVALIDO` \| senha ausente → `SENHA_AUSENTE` \| senha < 6 chars → `SENHA_CURTA` |
| **Segurança** | Senha comparada via `bcrypt.compare()` — nenhum campo é inserido diretamente no SQL; sem enumeração de usuários |

---

## 3. Implementação no Postman (Passo a Passo)

### 3.1 CT18-1 — Usuário inexistente

**Requisição:** `POST {{baseUrl}}/login`
**Body:**

```json
{ "email": "naoexiste@x.com", "senha": "qualquer123" }
```

**Script Tests:**

```js
pm.test("CT18-1 PASS: Usuário inexistente retorna 401", () => {
  pm.response.to.have.status(401);
});
pm.test("CT18-1:Mensagem de eero contém 'inválido'", () => {
  const body = pm.response.json();
  
  pm.expect(body.erro).to.match(/inválid|invalid/i);
  pm.expect(body.erro).to.not.include("não cadastrado");
  pm.expect(body.erro).to.not.include("email");
});
```
<img width="1439" height="236" alt="Captura de tela 2026-05-29 161410" src="https://github.com/user-attachments/assets/20ec652e-b03c-4075-8bea-c828dbf2594f" />
<img width="1442" height="349" alt="Captura de tela 2026-05-29 161646" src="https://github.com/user-attachments/assets/d4cdbe50-908c-42b5-ae6f-cc7f6b758b1a" />
<img width="1438" height="170" alt="Captura de tela 2026-05-29 161701" src="https://github.com/user-attachments/assets/3bd73698-7f9c-478c-a92d-a3b7b0eaab45" />
<img width="1439" height="192" alt="Captura de tela 2026-05-29 161746" src="https://github.com/user-attachments/assets/15e8598c-fa45-4439-a9d3-05484340697f" />



### 3.2 CT18-2 — Senha incorreta

**Body:**

```json
{ "email": "admin@seniorfit.com", "senha": "errada99" }
```

```js
pm.test("CT18-2 PASS: Senha incorreta retorna 401", () => {
  pm.response.to.have.status(401);
});
pm.test("CT18-2: Mesma mensagem genérica de login inválido", () => {
  const json = pm.response.json();
  pm.expect(json.erro || json.message || "").to.match(/inválid|invalid/i);
});
```
<img width="1439" height="194" alt="Captura de tela 2026-05-29 161942" src="https://github.com/user-attachments/assets/8db6cebf-907f-4542-9cb8-156340262094" />
<img width="1438" height="172" alt="Captura de tela 2026-05-29 161923" src="https://github.com/user-attachments/assets/f047a98d-a4f5-4dc0-8392-9141f7d97867" />
<img width="1568" height="279" alt="Captura de tela 2026-05-29 204120" src="https://github.com/user-attachments/assets/e9af189c-b471-4806-8606-dc7bb424bf15" />
<img width="1099" height="231" alt="Captura de tela 2026-05-29 161853" src="https://github.com/user-attachments/assets/d215af15-83f7-4364-a760-6fbbaac72aec" />


### 3.3 CT18-3 — Senha vazia

**Body:**

```json
{ "email": "admin@seniorfit.com", "senha": "" }
```

```js
pm.test("CT18-3 PASS: Senha vazia retorna 400 ou 401", () => {
  pm.expect(pm.response.code).to.be.oneOf([400, 401]);
});
pm.test("CT18-3: Nenhum token gerado", () => {
  let json = {}
  try{ 
      json = pm.response.jason();
  } catch (e) {
      json = {};
  }

  pm.expect(json).to.not.have.property("token");
});
```
<img width="1437" height="187" alt="Captura de tela 2026-05-29 162404" src="https://github.com/user-attachments/assets/71af2360-970b-4d74-97c1-d180014f8ffd" />
<img width="1430" height="153" alt="Captura de tela 2026-05-29 162416" src="https://github.com/user-attachments/assets/d118246b-16bc-463a-8103-dd7055cf2f5a" />
<img width="1434" height="210" alt="Captura de tela 2026-05-29 162347" src="https://github.com/user-attachments/assets/e3ad4077-08a7-4e6c-bb79-a53f715bf1e9" />
<img width="1579" height="388" alt="Captura de tela 2026-05-29 204652" src="https://github.com/user-attachments/assets/49a7cbad-9272-4e57-8a31-ffdf17656adc" />



### 3.4 CT18-4 — Payload manipulado

**Body:**

```json
{ "email": "admin@seniorfit.com", "senha": { "$gt": "" } }
```

```js
pm.test("CT18-4 PASS: Payload malicioso rejeitado (401)", () => {
  pm.expect(pm.response.code).to.be.oneOf([400, 401]);
});
pm.test("CT18-4: Sem token na resposta", () => {
  pm.expect(pm.response.json()).to.not.have.property("token");
});
```
<img width="1448" height="216" alt="Captura de tela 2026-05-29 162049" src="https://github.com/user-attachments/assets/50a20de2-e006-4c13-88c1-f0a9d2f8b10a" />
<img width="1439" height="158" alt="Captura de tela 2026-05-29 162103" src="https://github.com/user-attachments/assets/c561cf90-6391-46a6-9e15-35f94db21de3" />
<img width="1438" height="203" alt="Captura de tela 2026-05-29 162025" src="https://github.com/user-attachments/assets/9dd70483-3f00-4cb3-a521-cf65989c47a4" />
<img width="1437" height="195" alt="Captura de tela 2026-05-29 162033" src="https://github.com/user-attachments/assets/dd447e55-9583-4785-bb31-549f9e7bf9b2" />



### 3.5 CT18-5 — Controle positivo

**Body:**

```json
{ "email": "admin@seniorfit.com", "senha": "123456" }
```

```js
pm.test("CT18-5 PASS: Credenciais válidas retornam token (200)", () => {
  pm.response.to.have.status(200);
  const body = pm.response.json();
  pm.expect(body.token).to.be.a("string").and.to.have.lengthOf.above(20);
  pm.environment.set("adminToken", body.token);
});
```
<img width="1435" height="215" alt="Captura de tela 2026-05-29 162516" src="https://github.com/user-attachments/assets/e9493223-7884-492a-918b-37165811e8ce" />
<img width="1436" height="829" alt="Captura de tela 2026-05-29 162533" src="https://github.com/user-attachments/assets/ee451f24-2228-4b5b-bc2e-569aa86fc4f0" />
<img width="1436" height="144" alt="Captura de tela 2026-05-29 162544" src="https://github.com/user-attachments/assets/cdcc390c-4c4d-4b63-894c-7d73d9e05fcd" />
<img width="1434" height="222" alt="Captura de tela 2026-05-29 162510" src="https://github.com/user-attachments/assets/ae1f63a8-f0bd-420e-a7e7-0bbefaa5fcfa" />


---

## 4. Resultados Esperados (Evidências)

| Sub-CT | Cenário | HTTP Esperado | Status / Observação |
|--------|---------|---------------|----------------------|
| **CT18-1** | Usuário inexistente | 401 | PASS — `{ erro: 'Usuário ou senha inválidos' }`. Não menciona email. |
| **CT18-2** | Senha incorreta | 401 | PASS — mesma mensagem genérica do CT18-1. Nenhum dado sensível. |
| **CT18-3** | Senha vazia | 400 ou 401 | PASS — `SENHA_AUSENTE` ou `SENHA_CURTA`. Sem token. |
| **CT18-4** | Payload manipulado (`$gt`) | 400 ou 401 | PASS — senha tratada como string inválida via bcrypt. Sem bypass. |
| **CT18-5** | Credenciais válidas (controle) | 200 | PASS — JWT retornado e capturado na variável `adminToken`. |

---