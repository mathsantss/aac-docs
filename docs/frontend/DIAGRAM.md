# Diagrama de Arquitetura (Frontend)

## 1) Arquitetura em alto nível
```mermaid
flowchart LR
  subgraph Client[Cliente - Navegador/App]
    UI[UI (React/Expo)] --> State[Estado (React Query/Zustand)]
  end
  Client -->|HTTPS + JWT| API[(API)]
  API --> DB[(Banco de Dados)]
  API --> STORE[(Storage de Comprovantes)]
  API --> OBS[(Logs/Observabilidade)]
```

## 2) Fluxo de envio de atividade
```mermaid
sequenceDiagram
  participant U as Usuário
  participant UI as Frontend
  participant API as API
  participant ST as Storage
  U->>UI: Preenche formulário + anexa arquivo
  UI->>API: POST /activities (metadados)
  API-->>UI: 201 Created (activityId, uploadUrl)
  UI->>ST: PUT arquivo -> uploadUrl (pre-signed)
  ST-->>UI: 200 OK
  UI->>API: PATCH /activities/:id (status=uploaded)
  API-->>UI: 200 OK
```

## 3) Mapa de módulos do Front
```mermaid
flowchart TB
  subgraph Frontend
    Auth[Auth] --- Router[Router]
    Router --- Screens[Screens (Login, Cadastro, Enviar, Progresso, FAQ)]
    Screens --- UIK[UI Kit (Buttons, Inputs, Card, Toast)]
    Screens --- Services[Services (HTTP, Storage, PDF/Export)]
    Screens --- Store[Store (Query/Zustand)] 
  end
```

