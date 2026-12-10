# Diagrama de componentes

Diagrama de componentes reales del sistema VolleyScan en producción:

```mermaid
flowchart LR
    Web["VolleyScan_Next (Web Next.js - Vercel)"] -->|HTTPS / JSON + JWT| API["API REST /api/..."]
    Web -->|En navegador| MediaPipe["MediaPipe Pose Landmarker (@mediapipe/tasks-vision)"]
    Web -->|HTTPS + WebSocket| FastAPI["volleyscan-fastapi (VolleyScan_Next/backend - Render)"]
    Web -->|HTTPS / POST /chat| AIChat["volleyscan-chat-ia (chat_bot/VolleyIA/ia-fastapi - Render)"]
    Web -->|OAuth / Auth| GoogleOAuth["Google OAuth"]

    Movil["volleyscan_flutter (Móvil Flutter)"] -->|HTTPS / JSON + JWT| API
    Movil -->|HTTPS / POST /chat| AIChat

    AIChat -->|Perfil entrenador / JWT| API
    AIChat -->|API Gemini| Gemini["Google Gemini API"]

    subgraph Backend ["volleyscan-backend (Backend_VolleyScan - Django REST Framework en Render)"]
        API --> Auth["autenticacion"]
        API --> Analisis["analisis"]
        API --> Historial["historial"]
        API --> PanelUser["panel_usuario"]
        API --> PanelCoach["panel_entrenador"]
        API --> Vinculos["vinculos"]
    end

    API --> DB[("MySQL 8 (Aiven)")]
    API --> Media["Almacenamiento de archivos (media/)"]
    API -->|Validación tokens| GoogleOAuth
    API -->|Envío de correos| SMTP["Servidor SMTP"]
```

Los microservicios `volleyscan-fastapi` (motor biomecánico MediaPipe) y `volleyscan-chat-ia` (asistente conversacional para entrenadores basado en Gemini) forman parte del ecosistema propio de VolleyScan y se despliegan como servicios independientes en Render.
