# Práticas de Codificação Segura (FE/BE)

Frontend:
- Não expor segredos em código; variáveis públicas só para chaves públicas.
- Sanitizar entrada antes de renderizar (XSS); usar React escapado por padrão.
- Content Security Policy (CSP) estrita; evitar `eval`/`dangerouslySetInnerHTML`.

Backend:
- Validação no servidor (Zod/JOI) e sanitização.
- ORMs seguros; parametrização de queries.
- Escapar nomes de arquivo; verificar tipos/tamanho de upload.