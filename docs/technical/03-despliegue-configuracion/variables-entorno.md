# Variables de entorno

Copiar `.env.example` a `.env` (en `Backend_VolleyScan/`) y a `.env.local` (en `VolleyScan_Next/volleyscan/`) y completar los valores correspondientes.

!!! note "Nota"
    El backend utiliza **`PyMySQL`** como conector real de MySQL (`pymysql.install_as_MySQLdb()` en `volleyscan/settings.py`); `mysqlclient` no se utiliza en tiempo de ejecución.

## Backend (`Backend_VolleyScan`)
| Variable | Descripción | Obligatoria | Ejemplo |
|---|---|---|---|
| `DJANGO_DEBUG` | Activa el modo debug de Django (`1` para activo, `0` para inactivo) | No (por defecto `0`) | `0` |
| `DJANGO_ALLOWED_HOSTS` | Lista separada por comas de hosts permitidos | No (por defecto `127.0.0.1,localhost`) | `127.0.0.1,localhost` |
| `DJANGO_SECRET_KEY` | Clave secreta de Django para firma criptográfica (obligatoria; sin valor por defecto) | Sí | `cambia-esta-clave-secreta` |
| `DB_NAME` | Nombre de la base de datos MySQL | No (por defecto `volleyscan`) | `volleyscan` |
| `DB_USER` | Usuario de conexión a MySQL | Sí | `usuario_mysql` |
| `DB_PASSWORD` | Contraseña del usuario de MySQL | Sí | `mi_password_mysql` |
| `DB_HOST` | Host del servidor MySQL | No (por defecto `127.0.0.1`) | `127.0.0.1` |
| `DB_PORT` | Puerto del servidor MySQL | No (por defecto `3306`) | `3306` |
| `FRONTEND_URL` | URL base del frontend web (usada en enlaces de recuperación) | No (por defecto `http://localhost:3000`) | `http://localhost:3000` |
| `EMAIL_HOST` | Servidor SMTP para envío de correos | No (por defecto `smtp.gmail.com`) | `smtp.gmail.com` |
| `EMAIL_PORT` | Puerto del servidor SMTP | No (por defecto `587`) | `587` |
| `EMAIL_HOST_USER` | Usuario/correo de la cuenta SMTP | No | `correo@ejemplo.com` |
| `EMAIL_HOST_PASSWORD` | Contraseña o clave de aplicación SMTP | No | `clave_aplicacion_smtp` |
| `EMAIL_BACKEND` | Backend de correo de Django | No | `django.core.mail.backends.smtp.EmailBackend` |
| `DEFAULT_FROM_EMAIL` | Dirección remitente por defecto | No | `no-reply@ejemplo.com` |

## Web (`VolleyScan_Next`)
| Variable | Descripción | Obligatoria | Ejemplo |
|---|---|---|---|
| `NEXT_PUBLIC_API_URL` | URL base de la API REST del backend Django | No (por defecto `http://127.0.0.1:8000/api`) | `http://127.0.0.1:8000/api` |
| `NEXT_PUBLIC_FASTAPI_URL` | URL base del microservicio FastAPI biomecánico | No (por defecto `http://127.0.0.1:8001`) | `http://127.0.0.1:8001` |
| `NEXT_PUBLIC_CHAT_API_URL` | URL base del microservicio Chat IA (`volleyscan-chat-ia`) | No (por defecto `http://127.0.0.1:8010`) | `http://127.0.0.1:8010` |

## Microservicio Biomecánico (`VolleyScan_Next/backend`)
Variables leídas desde `VolleyScan_Next/.env` en `backend/core/config.py`:

| Variable | Descripción | Obligatoria | Ejemplo |
|---|---|---|---|
| `SERVER_HOST` | Host de escucha del servidor FastAPI | No (por defecto `0.0.0.0`) | `0.0.0.0` |
| `SERVER_PORT` | Puerto de escucha del servidor FastAPI | No (por defecto `8001`) | `8001` |
| `DEBUG` | Activa recarga automática en `uvicorn` (`true`, `1` o `t`) | No (por defecto `true`) | `true` |
| `CORS_ORIGINS` | Lista separada por comas de orígenes CORS adicionales permitidos | No (por defecto incluye `localhost:3000`, `127.0.0.1:3000` y `https://volley-scan-next.vercel.app`) | `https://mi-dominio.com` |

## Microservicio Chat IA (`chat_bot/VolleyIA/ia-fastapi` — `volleyscan-chat-ia`)
Variables leídas en `main.py`, `app/services/gemini_services.py`, `app/profiles/coach_profile.py` y `app/config.py` (no existe `.env.example` en el repo):

| Variable | Descripción | Obligatoria | Ejemplo |
|---|---|---|---|
| `GEMINI_API_KEY` | Clave de API de Google Gemini (`/salud` responde `503` si falta) | Sí | `tu_api_key_gemini` |
| `GEMINI_MODEL` | Modelo de Gemini a utilizar | No (por defecto `gemini-2.5-flash`) | `gemini-2.5-flash` |
| `BACKEND_URL` | URL base del backend Django para enriquecer el contexto con perfil, equipos y deportistas del entrenador | No (recomendada) | `http://127.0.0.1:8000` |
| `NUM_CTX` | Tamaño de ventana de contexto para generación | No (por defecto `4096`) | `4096` |
| `NUM_PREDICT` | Tope de tokens por respuesta | No (por defecto `700`) | `700` |
| `TEMPERATURE` | Temperatura de muestreo | No (por defecto `0.4`) | `0.4` |
| `TOP_P` | Parámetro `top_p` de muestreo | No (por defecto `0.9`) | `0.9` |
| `REPEAT_PENALTY` | Penalización de repetición | No (por defecto `1.1`) | `1.1` |
| `UMBRAL_RESUMEN` | Cantidad de mensajes a partir de la cual se resume la conversación | No (por defecto `16`) | `16` |
| `MENSAJES_RECIENTES` | Mensajes recientes conservados sin resumir | No (por defecto `6`) | `6` |
| `OLLAMA_HOST` | Host de Ollama (solo uso local alternativo a Gemini) | No (por defecto `http://127.0.0.1:11434`) | `http://127.0.0.1:11434` |
| `OLLAMA_MODELO` | Modelo principal en Ollama (solo uso local) | No (por defecto `llama3.2:3b`) | `llama3.2:3b` |
| `OLLAMA_MODELO_RAPIDO` | Modelo rápido en Ollama para resúmenes (solo uso local) | No (por defecto igual a `OLLAMA_MODELO`) | `llama3.2:3b` |
| `OLLAMA_KEEP_ALIVE` | Tiempo de retención del modelo en memoria en Ollama | No (por defecto `30m`) | `30m` |
| `OLLAMA_TIMEOUT` | Tiempo máximo de espera en segundos para Ollama | No (por defecto `120.0`) | `120.0` |
| `OLLAMA_MAX_CONCURRENTES` | Máximo de generaciones simultáneas en Ollama | No (por defecto `2`) | `2` |

## Móvil (`volleyscan_flutter`)
En Flutter las URLs se configuran mediante `--dart-define` en tiempo de compilación (`lib/services/api_service.dart` y `lib/services/chat_ia_service.dart`):

| Constante (`--dart-define`) | Descripción | Obligatoria | Ejemplo |
|---|---|---|---|
| `API_URL` | URL base de la API REST del backend | No (por defecto `https://volleyscan-backend.onrender.com/api`) | `http://127.0.0.1:8000/api` |
| `CHAT_API_URL` | URL base del microservicio Chat IA (`volleyscan-chat-ia`) | No (por defecto `https://volleyscan-chat-ia.onrender.com`) | `http://127.0.0.1:8010` |
