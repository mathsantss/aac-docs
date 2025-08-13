# Contrato de API (consumo no Front)

**Autenticação:**
- `POST /auth/signup` { nome, email, senha }
- `POST /auth/login` { email, senha } -> { token }
- `POST /auth/recover` { email }

**Atividades:**
- `GET /activities?user=:id`
- `POST /activities` { categoria, tipo, titulo, horas, periodo, arquivo }
- `DELETE /activities/:id`
- `GET /progress/:userId`

**Headers:**
- `Authorization: Bearer <JWT>`
- `Content-Type: application/json` (uploads: multipart/form-data)

**Códigos:**
- 200/201 ok; 400 validação; 401/403 authz; 413 arquivo grande; 429 rate limit.