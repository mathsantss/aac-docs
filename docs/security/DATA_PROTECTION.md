# Proteção de Dados & Criptografia

- **Em trânsito:** TLS 1.2+ (HSTS), cipher suites modernas.
- **Em repouso:** criptografia no storage (SSE-KMS) e em banco (TDE ou equivalente).
- **Arquivos de comprovantes:** bucket privado; URLs temporárias (pre-signed). 
- **PII em logs:** evitar; mascarar/anonimizar.
- **Retenção:** política por semestre; exclusão segura por solicitação.