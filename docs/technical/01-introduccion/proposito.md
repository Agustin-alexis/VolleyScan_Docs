# Propósito y alcance

## Problema de negocio
VolleyScan resuelve la falta de herramientas accesibles para el seguimiento estructurado del entrenamiento en voleibol y la evaluación técnica de los atletas. Permite a los atletas consultar su evolución y rutinas asignadas, y a los entrenadores gestionar a sus atletas vinculados, asignar rutinas y realizar seguimiento de su progreso desde un entorno centralizado.

## Alcance
**El sistema hace:**

- Autenticación y gestión de cuentas por roles (`atleta`, `entrenador`, `admin`), incluyendo registro de atletas, inicio de sesión, recuperación y restablecimiento de contraseña.
- Detección de pose en el navegador mediante MediaPipe (`@mediapipe/tasks-vision` en `VolleyScan_Next`) y guardado de sesiones de análisis técnico.
- Consulta del historial de análisis y progreso del atleta.
- Panel de usuario (atleta): dashboard con métricas de progreso, rutinas diarias, contenido educativo, perfil personal, foto de perfil, configuración de preferencias y avisos.
- Panel de entrenador: gestión de atletas vinculados, asignación de rutinas y seguimiento.
- Gestión de vínculos entre atletas y entrenadores.
- Asistente conversacional de IA para entrenadores (`volleyscan-chat-ia`, en `chat_bot/VolleyIA/ia-fastapi`, basado en FastAPI y Google Gemini API), integrado con la aplicación web y la aplicación móvil.
- Acceso multiplataforma mediante aplicación web (`VolleyScan_Next`) y aplicación móvil (`volleyscan_flutter`) conectadas a la API REST (`Backend_VolleyScan`).

**El sistema no hace:**

- Registro público de cuentas con rol `entrenador` o `admin` (el registro público crea únicamente cuentas de `atleta`; los entrenadores son dados de alta por el administrador y los administradores operan desde el panel web).
- Pasarela de pagos ni gestión de suscripciones.
- Transmisión de video en tiempo real.

## Convenciones de código
| Elemento | Convención |
|---|---|
| Variables | `camelCase` en frontend (Next.js / Flutter) y `snake_case` en backend (Python / Django) |
| Clases / componentes | `PascalCase` |
| Idioma del código | Español para modelos, rutas de negocio, variables de dominio y mensajes de usuario; inglés para palabras clave del lenguaje y términos técnicos estándar |
