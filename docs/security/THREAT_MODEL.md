# Modelo de Ameaças (STRIDE)

**Spoofing:** roubo de sessão, phishing → MFA, SameSite cookies/secure, rotacionar tokens.
**Tampering:** alteração de comprovantes → hash/assinatura, versão de arquivos.
**Repudiation:** negar ação → trilhas de auditoria, carimbo de tempo.
**Information Disclosure:** vazamento de PII → princípio do menor privilégio, segregação de dados.
**Denial of Service:** picos ou abuso → rate limit, WAF/CDN, backpressure.
**Elevation of Privilege:** bypass de roles → checagem de escopo no backend + testes de autorização.