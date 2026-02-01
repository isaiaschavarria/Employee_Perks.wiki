### 📊 Diagramas de Arquitectura (Mermaid)

#### 1. Flujo de Autenticación (Sequence Diagram)
```mermaid
sequenceDiagram
    participant U as Usuario
    participant API as Gateway API
    participant DB as Base de Datos
    
    U->>API: Login(user, pass)
    API->>DB: Validar credenciales
    DB-->>API: Usuario válido
    API-->>U: Token JWT (200 OK)
```

#### 2. Estado de un Ticket (State Diagram)
```mermaid
stateDiagram-v2
    [*] --> Backlog
    Backlog --> InProgress: Iniciar tarea
    InProgress --> Review: Crear Pull Request
    Review --> Done: Merge a Main
    Review --> InProgress: Cambios solicitados
    Done --> [*]
```

#### 3. Mapa Mental de Tecnologías (Mindmap)
```mermaid
mindmap
  root((Fullstack .NET))
    Backend
      C#
      Entity Framework
      Web API
    Frontend
      Blazor
      React
    Infra
      Docker
      Azure
```