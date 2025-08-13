# Arquitetura de Frontend

```
src/
  components/        # UI atômica (botões, inputs, cards)
  screens/           # páginas (Login, Cadastro, Enviar, Progresso, FAQ)
  features/          # lógica por domínio (ex.: activities/)
  services/          # http, auth, storage
  store/             # estado global (Zustand/Redux) ou React Query
  hooks/             # hooks reutilizáveis
  styles/            # Tailwind config, tokens
  utils/             # helpers
```

**Estado e dados:**
- Estado de UI local (useState/useReducer).
- Estado de servidor: React Query (cache, refetch, retries).
- Formulários: React Hook Form + Zod/Yup.

**Roteamento:**
- React Router (proteção de rotas por auth/roles).