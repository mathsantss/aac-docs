# Testes de Frontend

**Unidade/Comportamento:** Vitest/Jest + Testing Library (renderização, interação).
**E2E:** Playwright/Cypress (fluxos críticos: login, envio, progresso).
**Cobertura mínima:** 70% linhas; smoke tests em CI.

**Cenários essenciais:**
- Login inválido/válido; bloqueio de rota sem token.
- Envio com campos obrigatórios; upload permitido/negado (tipo/tamanho).
- Progresso soma corretamente; histórico filtra/pagina.