# Gerência de Estado

**Recomendado:** React Query para dados remotos + Zustand para preferências/flags.
- Cache e invalidação por chave (`['activities', userId]`).
- Otimização: queries paralelas, suspense opcional.
- Tratamento de erro global (boundary + toasts).