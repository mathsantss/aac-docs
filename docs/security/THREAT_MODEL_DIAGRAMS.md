# Modelo de Ameaças (STRIDE) — Diagramas

## 1) Visão STRIDE por componente
```mermaid
graph LR
  UI[Frontend/UI]:::c --> API[(API)]:::c
  API --> DB[(DB)]:::c
  API --> ST[(Storage)]:::c

  classDef c fill:#eaf2ff,stroke:#3b82f6,stroke-width:1px;

  subgraph STRIDE
    S[Spoofing]:::r
    T[Tampering]:::r
    R[Repudiation]:::r
    I[Information Disclosure]:::r
    D[Denial of Service]:::r
    E[Elevation of Privilege]:::r
  end
  classDef r fill:#fff7ed,stroke:#fb923c;

  UI--S,I-->API
  API--T,E-->DB
  API--T,I-->ST
  UI--D-->API
  API--R-->DB
```

## 2) Sequência de Login Seguro
```mermaid
sequenceDiagram
  participant U as Usuário
  participant FE as Frontend
  participant BE as Backend
  U->>FE: e-mail + senha
  FE->>BE: POST /auth/login (TLS)
  BE->>BE: Verifica hash (Argon2id/BCrypt), lockout, IP
  BE-->>FE: 200 + JWT curto + Refresh
  FE->>BE: GET /me (Bearer JWT)
  BE-->>FE: 200 perfil
  note over FE,BE: Renovação de token com refresh a cada 15–30 min
```

## 3) Resposta a Incidente (fluxo simplificado)
```mermaid
flowchart LR
  A[Alerta/Detecção] --> B{Classificação\nSev1/Sev2/Sev3}
  B -- Sev1 --> C[Isolar componentes críticos]
  B -- Sev2/3 --> D[Mitigar impacto]
  C --> E[Coletar evidências]
  D --> E
  E --> F[Comunicar stakeholders]
  F --> G[Correção/Patch]
  G --> H[Pós-mortem em 5 dias úteis]
```
