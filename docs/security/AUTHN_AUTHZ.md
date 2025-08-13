# Autenticação & Autorização

**Autenticação:**
- Preferir OIDC/SAML institucional. Alternativa: e-mail + senha forte (Argon2id/BCrypt no backend).
- MFA opcional para perfis administrativos.

**Autorização:**
- RBAC: aluno, revisor, admin.
- Enforce no backend (não confiar no client).

**Tokens:**
- JWT curto (15–30 min) + refresh tokens; rotação de chaves (JWKS).