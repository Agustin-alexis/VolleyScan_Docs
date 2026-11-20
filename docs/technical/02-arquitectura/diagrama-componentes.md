# Diagrama de componentes

Diagrama de componentes reales del sistema VolleyScan:

```mermaid
flowchart LR
    Web["VolleyScan_Next (Web Next.js)"] -->|HTTPS / JSON + JWT| API["API REST /api/..."]
    Web -->|En navegador| MediaPipe["MediaPipe Pose Landmarker (@mediapipe/tasks-vision)"]
    Web -->|OAuth / Auth| Firebase["Firebase / Google OAuth"]

    Movil["volleyscan_flutter (Móvil Flutter)"] -->|HTTPS / JSON + JWT| API
    Movil -.->|POST /chat| AIChat["Servicio IA Chat (externo, pendiente de integración)"]

    subgraph Backend ["Backend_VolleyScan (Django REST Framework)"]
        API --> Auth["autenticacion"]
        API --> Analisis["analisis"]
        API --> Historial["historial"]
        API --> PanelUser["panel_usuario"]
        API --> PanelCoach["panel_entrenador"]
        API --> Vinculos["vinculos"]
    end

    API --> DB[("MySQL")]
    API --> Media["Almacenamiento local (media/)"]
    API -->|Validación tokens| GoogleOAuth["Google OAuth"]
    API -->|Envío de correos| SMTP["Servidor SMTP"]
```
