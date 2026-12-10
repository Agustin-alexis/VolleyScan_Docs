# Glosario, acrónimos y convenciones de código

## Matriz de acrónimos

| Acrónimo | Significado | Uso en VolleyScan |
|---|---|---|
| **ADR** | *Architecture Decision Record* | Registro formal de decisiones de arquitectura (`docs/technical/05-mantenimiento-operaciones/adr/`). |
| **API** | *Application Programming Interface* | Interfaz REST (`/api/...`) expuesta por `Backend_VolleyScan` y microservicios FastAPI. |
| **APK** | *Android Application Package* | Paquete distribuible de la aplicación móvil `volleyscan_flutter` para Android. |
| **CORS** | *Cross-Origin Resource Sharing* | Política de orígenes permitidos entre `volley-scan-next.vercel.app` y los servicios en Render. |
| **CSRF** | *Cross-Site Request Forgery* | Protección contra falsificación de peticiones configurada en `CSRF_TRUSTED_ORIGINS`. |
| **DER** | Diagrama Entidad-Relación | Modelo conceptual y diccionario de datos del esquema MySQL (`modelo-datos-der.md`). |
| **DRF** | Django REST Framework | Framework utilizado en `Backend_VolleyScan` para vistas, serializadores, permisos y throttling. |
| **FK** | *Foreign Key* (Llave foránea) | Restricción relacional gestionada en MySQL (`volleyscan_schema.sql`). |
| **IA** | Inteligencia Artificial | Motor biomecánico MediaPipe (`volleyscan-fastapi`) y asistente conversacional Gemini (`volleyscan-chat-ia`). |
| **JWT** | *JSON Web Token* | Token firmado con `PyJWT` enviado en `Authorization: Bearer <token>` para autenticar peticiones. |
| **ORM** | *Object-Relational Mapping* | Capa de modelos de Django declarados con `managed = False` sobre MySQL. |
| **PK** | *Primary Key* (Llave primaria) | Identificador único de cada registro en las tablas MySQL. |
| **REST** | *Representational State Transfer* | Estilo arquitectónico HTTP/JSON de los endpoints del sistema. |
| **SMTP** | *Simple Mail Transfer Protocol* | Protocolo utilizado para envío de correos de recuperación de contraseña e invitaciones. |
| **SQL** | *Structured Query Language* | Lenguaje utilizado para el esquema, triggers y consultas directas (`connection.cursor()`). |
| **TLS** | *Transport Layer Security* | Cifrado de transporte obligatorio para HTTPS y conexiones a MySQL gestionado en Aiven. |
| **WebRTC** | *Web Real-Time Communication* | API del navegador que habilita el acceso a la cámara para el análisis biomecánico en web. |
| **WS** | *WebSocket* | Canal bidireccional utilizado entre `VolleyScan_Next` y `volleyscan-fastapi` para telemetría en vivo. |

---

## Glosario de términos (orden alfabético)

| Término | Definición |
|---|---|
| **Análisis técnico** | Evaluación biomecánica de un gesto de voleibol mediante detección de postura corporal (33 puntos anatómicos) y cálculo de ángulos y fases del movimiento. |
| **Atleta** | Usuario con rol `atleta` que realiza sesiones de análisis, consulta su progreso y nivel, ejecuta rutinas asignadas y se vincula con entrenadores. |
| **Calibración** | Paso previo al inicio de un análisis donde el sistema verifica el encuadre corporal completo y las proporciones del atleta frente a la cámara. |
| **Chat IA** | Microservicio `volleyscan-chat-ia` (`chat_bot/VolleyIA/ia-fastapi`) basado en FastAPI y Google Gemini API que asiste a los entrenadores con contexto de sus equipos y deportistas. |
| **Entrenador** | Usuario con rol `entrenador` que gestiona equipos y atletas vinculados, asigna y revisa rutinas, consulta reportes y utiliza el Chat IA. |
| **Equipo** | Agrupación creada por un entrenador para organizar deportistas, programar horarios, registrar asistencia y gestionar partidos. |
| **Gesto técnico** | Movimiento específico de voleibol evaluado en una sesión de análisis (remate, saque, recepción, bloqueo o colocación). |
| **Invitación** | Solicitud generada por un entrenador (por correo electrónico o enlace con token) para incorporar un deportista o entrenador a un equipo. |
| **Nivel deportivo** | Clasificación de progreso del atleta (`principiante`, `intermedio`, `avanzado` o `profesional`) administrada por su entrenador con historial de cambios. |
| **Replay 3D** | Reconstrucción visual paso a paso de los puntos anatómicos y fases guardados en `replays_sesion` tras un análisis biomecánico. |
| **Rol** | Perfil de autorización asignado a cada cuenta en `usuarios.rol` (`atleta`, `entrenador` o `admin`). |
| **Rutina** | Plan de ejercicios (con series, repeticiones, tipo e intensidad) asignado por un entrenador a uno o varios atletas vinculados. |
| **Sesión de análisis** | Registro consolidado en MySQL (`sesiones_analisis` y tablas hijas) con repeticiones válidas, puntuación, errores detectados y recomendaciones. |
| **Vínculo** | Relación formal en `vinculos_entrenador` que autoriza a un entrenador a consultar sesiones, progreso y gestionar entrenamientos de un atleta. |

---

## Convenciones de código

| Tecnología / Capa | Archivos y módulos | Clases / Componentes | Funciones y variables | Constantes | Idioma y observaciones |
|---|---|---|---|---|---|
| **Python / Django (`Backend_VolleyScan`, FastAPI)** | `snake_case.py` | `PascalCase` (`PerfilView`, `EsEntrenador`) | `snake_case` (`obtener_perfil`, `atleta_id`) | `MAYUSCULAS_CON_GUION` (`MAX_BYTES_REPLAY`) | Dominio y mensajes de usuario en español; nombres técnicos y palabras clave en inglés. |
| **JavaScript / Next.js (`VolleyScan_Next/volleyscan`)** | `page.jsx`, `PascalCase.jsx` para componentes, `camelCase.js` para utilidades | `PascalCase` (`HistorialConReplay3D`, `ModalConfirmar`) | `camelCase` (`iniciarSesion`, `handleSubmit`) | `MAYUSCULAS_CON_GUION` (`API_URL`, `FASTAPI_HTTP`) | Rutas App Router en minúsculas con guiones (`solicitar-cuenta`, `mi-nivel`). |
| **Dart / Flutter (`volleyscan_flutter`)** | `snake_case.dart` (`analysis_screen.dart`, `api_service.dart`) | `PascalCase` (`ApiService`, `ChatIaService`) | `camelCase` (`baseUrl`, `cargarSesiones`) | `camelCase` o `MAYUSCULAS` en `const` | Separación en `lib/models/`, `lib/screens/`, `lib/services/`, `lib/widgets/` y `lib/theme/`. |
| **SQL / MySQL (`Backend_VolleyScan/database/`)** | `NNN_descripcion.sql` para migraciones incrementales | Tablas en `snake_case` plural (`sesiones_analisis`, `vinculos_entrenador`) | Columnas en `snake_case` (`creado_en`, `usuario_id`) | Triggers `trg_*`, llaves `fk_*`, índices `idx_*`, únicas `uq_*` | Motor `InnoDB`, charset `utf8mb4_unicode_ci`; sin migraciones automáticas de Django sobre tablas de negocio (`managed = False`). |
