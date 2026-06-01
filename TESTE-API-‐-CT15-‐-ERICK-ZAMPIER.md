# CT15 — Teste de Validação de Sessão no Registro de Atividade

## 1. Modelagem do Caso de Teste

| Campo | Detalhe |
|-------|---------|
| **Caso de Teste** | CT15 — Validação de sessão no registro de atividade |
| **Modo de Falha** | MF01 — Atividade registrada sem autenticação válida |
| **RPN** | 72 (Severidade 6 × Ocorrência 3 × Detecção 4) |
| **Prioridade** | Médio prazo |
| **Endpoint** | `POST /atividades` |

### 1.1 Objetivo

Garantir que o endpoint `POST /atividades` rejeite com **HTTP 401** todas as requisições que não possuam um token JWT válido: sem header `Authorization`, com token expirado e com token com assinatura manipulada. Após validação negativa, um controle positivo confirma que o endpoint funciona normalmente com token válido.

### 1.2 Pré-condições

- Servidor rodando em `http://localhost:3000`
- Postman com environment **SeniorFit Local** configurado com `baseUrl = http://localhost:3000`
- Token expirado gerado via [jwt.io](https://jwt.io) com `exp` no passado, assinado com `seniorfit_chave_academica`
- Token corrompido: qualquer token válido com o último caractere da assinatura alterado
- `adminToken` salvo no ambiente (obtido via `POST /login`)

### 1.3 Tabela de Casos de Teste

| ID | Sub-cenário | Authorization Header | HTTP Esp. | Resultado Esperado |
|----|-------------|----------------------|-----------|--------------------|
| **CT15-1** | Sem header Authorization | (ausente) | 401 | Acesso negado, sem registro no banco |
| **CT15-2** | Token JWT expirado | `Bearer <token_expirado>` | 401 | Acesso negado — token expirado |
| **CT15-3** | Token JWT assinatura inválida | `Bearer <token_corrompido>` | 401 | Acesso negado — assinatura inválida |
| **CT15-4** | Token válido (controle positivo) | `Bearer {{adminToken}}` | 201 | Atividade criada com sucesso |

---

## 2. Documentação do Endpoint — `POST /atividades`

| Campo | Detalhe |
|-------|---------|
| **URL** | `POST http://localhost:3000/atividades` |
| **Autenticação** | Bearer Token (JWT válido, não expirado) |
| **Content-Type** | `application/json` |
| **Body** | `{ "idIdoso": number, "tipo": "string", "descricao": "string", "duracao": number, "dataAtividade": "YYYY-MM-DD" }` |
| **Resp. 201** | `{ "dados": { "id": N, "idIdoso": N, "tipo": "...", "duracao": N, "dataAtividade": "..." } }` |
| **Resp. 401 (sem token)** | `{ "status": "erro", "mensagem": "Token não informado", "codigoErro": "TOKEN_AUSENTE" }` |
| **Resp. 401 (token inválido)** | `{ "status": "erro", "mensagem": "Token inválido ou expirado", "codigoErro": "TOKEN_INVALIDO" }` |

---

## 3. Implementação no Postman

### CT15-1: Sem Authorization header

- **Método:** `POST`
- **URL:** `{{baseUrl}}/atividades`
- **Authorization:** No Auth
- **Body:**
```json
{ "idIdoso": 1, "tipo": "Caminhada", "descricao": "CT15 teste", "duracao": 30, "dataAtividade": "2026-05-29" }
```
- **Tests:**
```js
pm.test("CT15-1 PASS: Sem token retorna 401", () => {
  pm.response.to.have.status(401);
});
```

<img width="1096" height="552" alt="image" src="https://github.com/user-attachments/assets/d9d3a5e3-562c-4c37-9874-080bc437add1" />

---

### CT15-2: Token JWT expirado

Token gerado via [jwt.io](https://jwt.io) com payload abaixo, assinado com `seniorfit_chave_academica`:
```json
{ "id": 1, "tipoUsuario": "admin", "iat": 1700000000, "exp": 1700000001 }
```

- **Método:** `POST`
- **URL:** `{{baseUrl}}/atividades`
- **Authorization:** Bearer `<token_expirado>`
- **Body:** mesmo do CT15-1
- **Tests:**
```js
pm.test("CT15-2 PASS: Token expirado retorna 401", () => {
  pm.response.to.have.status(401);
});
```

<img width="1100" height="632" alt="image" src="https://github.com/user-attachments/assets/dc320a29-6a06-4cce-8145-407bdafd604a" />

---

### CT15-3: Token com assinatura corrompida

Token gerado a partir do `adminToken` com o último caractere da assinatura alterado.

- **Método:** `POST`
- **URL:** `{{baseUrl}}/atividades`
- **Authorization:** Bearer `<token_corrompido>`
- **Body:** mesmo do CT15-1
- **Tests:**
```js
pm.test("CT15-3 PASS: Token corrompido retorna 401", () => {
  pm.response.to.have.status(401);
});
```

<img width="1103" height="556" alt="image" src="https://github.com/user-attachments/assets/46faef54-dbd3-4594-9530-99a5b4492f26" />

---

### CT15-4: Token válido — controle positivo

- **Método:** `POST`
- **URL:** `{{baseUrl}}/atividades`
- **Authorization:** Bearer `{{adminToken}}`
- **Body:** mesmo do CT15-1
- **Tests:**
```js
pm.test("CT15-4 PASS: Token válido cria atividade (201)", () => {
  pm.response.to.have.status(201);
  pm.expect(pm.response.json().dados.duracao).to.eql(30);
});
```

<img width="1102" height="547" alt="image" src="https://github.com/user-attachments/assets/acfa4f58-4ed4-405f-99d2-4e63f17574aa" />

---

## 4. Resultados Esperados (Evidências)

| Sub-CT | Cenário | HTTP Esperado | Status |
|--------|---------|---------------|--------|
| **CT15-1** | Sem Authorization header | 401 | PASS — `TOKEN_AUSENTE` |
| **CT15-2** | Token JWT expirado | 401 | PASS — `TOKEN_INVALIDO` |
| **CT15-3** | Assinatura inválida | 401 | PASS — `TOKEN_INVALIDO` |
| **CT15-4** | Token válido (controle) | 201 | PASS — atividade persistida no banco |