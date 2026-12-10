# Variables de entorno

Copiar `.env.example` a `.env` (en `Backend_VolleyScan/`) y a `.env.local` (en `VolleyScan_Next/volleyscan/`) y completar los valores correspondientes.

> [!NOTE]
> El backend utiliza **`PyMySQL`** como conector real de MySQL (`pymysql.install_as_MySQLdb()` en `volleyscan/settings.py`); `mysqlclient` no se utiliza en tiempo de ejecución.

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

## Microservicio Biomecánico (`VolleyScan_Next/backend`)
Variables leídas desde `VolleyScan_Next/.env` en `backend/core/config.py`:

| Variable | Descripción | Obligatoria | Ejemplo |
|---|---|---|---|
| `SERVER_HOST` | Host de escucha del servidor FastAPI | No (por defecto `0.0.0.0`) | `0.0.0.0` |
| `SERVER_PORT` | Puerto de escucha del servidor FastAPI | No (por defecto `8001`) | `8001` |
| `DEBUG` | Activa recarga automática en `uvicorn` (`true`, `1` o `t`) | No (por defecto `true`) | `true` |

## Móvil (`volleyscan_flutter`)
En Flutter las URLs se configuran mediante `--dart-define` en tiempo de compilación (`lib/services/api_service.dart`):

| Constante (`--dart-define`) | Descripción | Obligatoria | Ejemplo |
|---|---|---|---|
| `API_URL` | URL base de la API REST del backend | No (por defecto `http://10.0.2.2:8000/api` en Android o `http://127.0.0.1:8000/api` en Web/Desktop) | `http://127.0.0.1:8000/api` |
| `AI_API_URL` | URL base del servicio externo de IA Chat (pendiente de integración; la función de chat del móvil no funcionará hasta que esté disponible; `TODO: confirmar` URL final) | No (por defecto `http://10.0.2.2:8010` en Android o `http://127.0.0.1:8010` en Web/Desktop) | `http://127.0.0.1:8010` |
