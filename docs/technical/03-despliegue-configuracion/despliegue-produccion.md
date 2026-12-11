# Despliegue en producción

Guía de arquitectura desplegada, variables de entorno y procedimiento de base de datos para el entorno de producción de VolleyScan.

!!! note "Nota"
    El despliegue en producción se realiza directamente con los runtimes gestionados de Render y Vercel (no utiliza Docker). Los repositorios no incluyen `render.yaml`, `Procfile` ni `vercel.json`, por lo que la configuración de compilación y arranque se administra en los paneles de cada plataforma.

---

## 1. Componentes y plataforma de despliegue

| Componente | Código fuente | Plataforma | Servicio / Nombre | URL pública |
|---|---|---|---|---|
| **Base de datos MySQL 8** | `Backend_VolleyScan/database/` | Aiven | MySQL gestionado | Endpoint privado TLS de Aiven (sin exposición HTTP pública) |
| **Backend API (Django REST Framework)** | `Backend_VolleyScan/` | Render | `volleyscan-backend` | `https://volleyscan-backend.onrender.com` (API en `/api`) |
| **Microservicio Biomecánico (FastAPI)** | `VolleyScan_Next/` (`main.py`, `backend/`) | Render | `volleyscan-fastapi` | `https://volleyscan-fastapi.onrender.com` |
| **Microservicio Chat IA (FastAPI + Gemini)** | `chat_bot/VolleyIA/ia-fastapi/` | Render | `volleyscan-chat-ia` | `https://volleyscan-chat-ia.onrender.com` |
| **Web (Next.js)** | `VolleyScan_Next/volleyscan/` | Vercel | `volley-scan-next` | `https://volley-scan-next.vercel.app` |
| **Aplicación Móvil (Flutter)** | `volleyscan_flutter/` | Compilación distribuida (Android / iOS / Desktop) | `volleyscan_mobile` | Consume por defecto `volleyscan-backend` y `volleyscan-chat-ia` |

### Flujo CI/CD y topología en la nube

```mermaid
flowchart LR
    GH["GitHub (Repositorios VolleyScan)"] -->|Auto-deploy main| Vercel["Vercel (Next.js - volley-scan-next)"]
    GH -->|Auto-deploy develop| RenderBack["Render (Django REST - volleyscan-backend)"]
    GH -->|Auto-deploy main| RenderIA["Render (FastAPI IA - volleyscan-fastapi)"]
    GH -->|Auto-deploy develop| RenderChat["Render (Chat IA - volleyscan-chat-ia)"]
    GH -->|GitHub Actions deploy-docs.yml| GHPages["GitHub Pages (VolleyScan_Docs)"]

    Vercel -->|HTTPS / JSON + JWT| RenderBack
    Vercel -->|HTTPS + WebSocket| RenderIA
    Vercel -->|HTTPS / POST /chat| RenderChat
    RenderChat -->|Perfil entrenador / JWT| RenderBack
    RenderChat -->|API Gemini| Gemini["Google Gemini API"]
    RenderBack -->|TLS / PyMySQL| Aiven[("Aiven MySQL 8")]
```

### Configuración real de despliegue por servicio

| Servicio | Plataforma | Repositorio | Rama | Directorio raíz | Runtime / Framework | Comando de build / instalación | Comando de arranque / salida | Auto-deploy |
|---|---|---|---|---|---|---|---|---|
| `volleyscan-backend` | Render | `Backend_VolleyScan` | `develop` | *(vacío — raíz del repo)* | Python 3 | `pip install -r requirements.txt gunicorn` | `python manage.py migrate --noinput && gunicorn volleyscan.wsgi:application` | Sí (en cada commit) |
| `volleyscan-fastapi` | Render | `VolleyScan_Next` | `main` | *(vacío — `main.py` en raíz)* | Python 3 | `pip install -r requirements.txt` | `uvicorn main:app --host 0.0.0.0 --port $PORT` | Sí (en cada commit) |
| `volleyscan-chat-ia` | Render | `chat_bot` | `develop` | `VolleyIA/ia-fastapi` | Python 3 | `pip install -r requirements.txt` | `uvicorn main:app --host 0.0.0.0 --port $PORT` | Sí (en cada commit) |
| `volley-scan-next` (Web) | Vercel | `VolleyScan_Next` | `main` | `volleyscan` | Next.js (Node.js por defecto en Vercel; `package.json` no define `engines`) | Instalación y build por defecto de Vercel (`npm install` / `next build`) | Directorio de salida por defecto de Next.js en Vercel | Sí (en cada commit) |

### Observaciones de despliegue

1. El backend ejecuta `python manage.py migrate --noinput` en cada arranque; como los modelos de negocio de VolleyScan están definidos con `managed = False`, esta operación solo afecta a las 10 tablas internas de Django.
2. El comando de build del backend incluye `gunicorn` explícitamente (`pip install -r requirements.txt gunicorn`); actualmente `gunicorn==23.0.0` sí figura en `Backend_VolleyScan/requirements.txt` (línea 25), por lo que el paquete queda declarado en ambos lugares.
3. Los cuatro servicios se despliegan automáticamente en cada commit a su rama configurada; al no existir `render.yaml` ni `vercel.json` en los repositorios, la configuración de despliegue vive únicamente en los paneles de Render y Vercel.

---

## 2. Variables de entorno de producción

!!! important "Importante"
    Por seguridad, en esta documentación se listan únicamente los **nombres y descripciones** de las variables. Los valores reales, contraseñas, claves API y cadenas de conexión se administran exclusivamente en los paneles de Render, Vercel y Aiven.

### Backend Django (`volleyscan-backend` en Render)
Leídas en `Backend_VolleyScan/volleyscan/settings.py`:

| Variable | Obligatoria | Descripción |
|---|---|---|
| `DJANGO_SECRET_KEY` | Sí | Clave criptográfica de Django; también firma los tokens JWT de sesión. |
| `DJANGO_DEBUG` | Sí | Debe permanecer desactivada en producción (`0`) para deshabilitar trazas y exigir `CORS_ALLOWED_ORIGINS`. |
| `DJANGO_ALLOWED_HOSTS` | Sí | Lista separada por comas de dominios permitidos (por defecto `*`; en producción restringir al host de Render). |
| `DB_NAME` | Sí | Nombre de la base de datos en Aiven MySQL. |
| `DB_USER` | Sí | Usuario de conexión a Aiven MySQL. |
| `DB_PASSWORD` | Sí | Contraseña del usuario de Aiven MySQL. |
| `DB_HOST` | Sí | Host del servidor MySQL gestionado en Aiven. |
| `DB_PORT` | Sí | Puerto TCP del servidor MySQL en Aiven. |
| `CORS_ALLOWED_ORIGINS` | Sí | Lista separada por comas de orígenes web autorizados (debe incluir el dominio de Vercel). |
| `CSRF_TRUSTED_ORIGINS` | Sí | Lista separada por comas de orígenes confiables para protección CSRF (con esquema `https://`). |
| `FRONTEND_URL` | Sí | URL base del frontend web en Vercel usada para construir enlaces de invitación y recuperación de contraseña. |
| `EMAIL_HOST` | Recomendada | Servidor SMTP para envío de correos transaccionales. |
| `EMAIL_PORT` | Recomendada | Puerto del servidor SMTP (TLS). |
| `EMAIL_HOST_USER` | Recomendada | Cuenta/usuario de autenticación SMTP. |
| `EMAIL_HOST_PASSWORD` | Recomendada | Contraseña o clave de aplicación SMTP. |
| `EMAIL_BACKEND` | No | Backend de correo de Django (si se omite, selecciona SMTP cuando hay usuario/contraseña o consola en caso contrario). |
| `DEFAULT_FROM_EMAIL` | No | Dirección remitente por defecto para correos salientes. |

### FastAPI Biomecánico (`volleyscan-fastapi` en Render)
Leídas en `VolleyScan_Next/backend/core/config.py` y `backend/api/db_sync.py`:

| Variable | Obligatoria | Descripción |
|---|---|---|
| `SERVER_HOST` | No | Interfaz de escucha del servidor (`0.0.0.0` por defecto). |
| `SERVER_PORT` | No | Puerto de escucha cuando se inicia mediante `python main.py` (en Render suele inyectarse `PORT` al comando `uvicorn`). |
| `DEBUG` | Recomendada | Controla la recarga automática de `uvicorn`; debe fijarse desactivada en producción. |
| `CORS_ORIGINS` | No | Lista separada por comas de orígenes adicionales permitidos (el dominio de Vercel ya está incluido en código). |
| `SUPABASE_URL` | No | URL heredada opcional para sincronización auxiliar (`db_sync.py`); no requerida si la persistencia corre únicamente vía Django + MySQL. |
| `SUPABASE_KEY` | No | Clave heredada opcional asociada a `SUPABASE_URL`. |

### Chat IA (`volleyscan-chat-ia` en Render)
Leídas en `chat_bot/VolleyIA/ia-fastapi/main.py`, `app/services/gemini_services.py`, `app/profiles/coach_profile.py` y `app/config.py`:

| Variable | Obligatoria | Descripción |
|---|---|---|
| `GEMINI_API_KEY` | Sí | Clave de API de Google Gemini; el endpoint `/salud` devuelve `503` si no está definida. |
| `GEMINI_MODEL` | No | Nombre del modelo de Gemini a consultar (por defecto `gemini-2.5-flash`). |
| `BACKEND_URL` | Recomendada | URL base del backend Django en Render para consultar perfil, equipos y deportistas del entrenador autenticado. |
| `NUM_CTX` | No | Tamaño máximo de ventana de contexto para generación. |
| `NUM_PREDICT` | No | Tope de tokens generados por respuesta. |
| `TEMPERATURE` | No | Temperatura de muestreo del modelo. |
| `TOP_P` | No | Parámetro *nucleus sampling* (`top_p`). |
| `REPEAT_PENALTY` | No | Penalización de repetición en la generación. |
| `UMBRAL_RESUMEN` | No | Cantidad de mensajes a partir de la cual se resume el historial de la conversación. |
| `MENSAJES_RECIENTES` | No | Cantidad de mensajes recientes conservados sin resumir tras alcanzar el umbral. |

!!! note "Nota"
    Las variables `OLLAMA_HOST`, `OLLAMA_MODELO`, `OLLAMA_MODELO_RAPIDO`, `OLLAMA_KEEP_ALIVE`, `OLLAMA_TIMEOUT` y `OLLAMA_MAX_CONCURRENTES` de `app/config.py` corresponden únicamente a ejecución local con Ollama y no son necesarias en producción con Gemini.

### Web Next.js (`volley-scan-next` en Vercel)
Leídas en `VolleyScan_Next/volleyscan/src/`:

| Variable | Obligatoria | Descripción |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | Sí | URL base de la API REST de Django en Render (incluyendo `/api`). |
| `NEXT_PUBLIC_FASTAPI_URL` | Sí | URL base del microservicio biomecánico FastAPI en Render (HTTP y derivación WebSocket). |
| `NEXT_PUBLIC_CHAT_API_URL` | Sí | URL base del microservicio Chat IA en Render. |
| `NEXT_PUBLIC_APP_VERSION` | No | Versión visible en el modal de información de la aplicación. |
| `NEXT_PUBLIC_APP_BUILD` | No | Número de compilación visible en el modal de información. |

### Móvil Flutter (`volleyscan_flutter`)
Inyectadas opcionalmente en tiempo de compilación mediante `--dart-define`:

| Constante (`--dart-define`) | Obligatoria | Descripción |
|---|---|---|
| `API_URL` | No | URL base del backend Django (por defecto apunta a producción en Render). |
| `CHAT_API_URL` | No | URL base del servicio Chat IA (por defecto apunta a producción en Render). |

---

## 3. Orden de despliegue

Para un despliegue inicial limpio o reconstrucción completa del entorno:

1. **Base de datos (Aiven MySQL):** Crear el servicio MySQL 8, confirmar el nombre de la base de datos y habilitar acceso TLS. Importar el esquema y las migraciones SQL (sección 4).
2. **Backend Django (`volleyscan-backend` en Render):** Configurar las variables de entorno apuntando a Aiven MySQL, desplegar el servicio, ejecutar `python manage.py migrate` (para las tablas internas de Django) y crear el usuario administrador inicial con `python manage.py crear_admin`.
3. **Microservicios de IA en Render (`volleyscan-fastapi` y `volleyscan-chat-ia`):**
   - Desplegar `volleyscan-fastapi` con `DEBUG` desactivado y verificar `GET /` o `GET /api/health`.
   - Desplegar `volleyscan-chat-ia` con `GEMINI_API_KEY` y `BACKEND_URL` apuntando al backend Django; verificar `GET /salud`.
4. **Web Next.js (`volley-scan-next` en Vercel):** Configurar las variables `NEXT_PUBLIC_*` apuntando a los tres servicios de Render y ejecutar el build de producción.
5. **Ajuste final de orígenes y verificación:** Confirmar que `CORS_ALLOWED_ORIGINS`, `CSRF_TRUSTED_ORIGINS` y `FRONTEND_URL` en `volleyscan-backend` (y `CORS_ORIGINS` en `volleyscan-fastapi` si se añade un dominio propio) coincidan exactamente con la URL pública de Vercel. Validar flujo de login, análisis biomecánico y chat IA.

---

## 4. Importación del esquema y migraciones en producción

Todos los modelos de negocio de VolleyScan en Django están definidos con `managed = False`. Por ello, el esquema de negocio se administra mediante scripts SQL y Django únicamente gestiona sus tablas internas.

### Paso 1: Preparar `volleyscan_schema.sql` para MySQL gestionado (Aiven)
Antes de importar `Backend_VolleyScan/database/volleyscan_schema.sql` en Aiven:
1. **Eliminar cláusulas `DEFINER` de los triggers:** El dump contiene dos triggers sobre `ejercicios_rutina` (`trg_ejercicio_antes_de_actualizar` y `trg_ejercicio_despues_de_actualizar`) con `/*!50017 DEFINER=`root`@`localhost`*/`. En MySQL gestionado el usuario administrador no posee privilegio `SUPER`/`SET_USER_ID`, por lo que esa cláusula debe eliminarse antes de importar.
2. **Verificar base destino:** Las primeras líneas del dump ejecutan `CREATE DATABASE IF NOT EXISTS volleyscan` y `USE volleyscan`. Si se importa sobre la base por defecto de Aiven (por ejemplo `defaultdb`) u otro nombre configurado en `DB_NAME`, omitir o ajustar esas dos líneas.

### Paso 2: Importar el esquema base (35 tablas + 2 triggers)
Ejecutar desde un equipo con cliente `mysql` instalado, forzando conexión cifrada TLS:

```bash
mysql --host=<DB_HOST> --port=<DB_PORT> --user=<DB_USER> -p --ssl-mode=REQUIRED <DB_NAME> < volleyscan_schema_limpio.sql
```

### Paso 3: Aplicar migraciones SQL incrementales
Ejecutar en orden los scripts de `Backend_VolleyScan/database/migraciones/`:

```bash
mysql --host=<DB_HOST> --port=<DB_PORT> --user=<DB_USER> -p --ssl-mode=REQUIRED <DB_NAME> < Backend_VolleyScan/database/migraciones/000_analisis_columnas.sql
mysql --host=<DB_HOST> --port=<DB_PORT> --user=<DB_USER> -p --ssl-mode=REQUIRED <DB_NAME> < Backend_VolleyScan/database/migraciones/001_replays_sesion.sql
```

- `000_analisis_columnas.sql` agrega columnas a `sesiones_analisis`, `errores_detectados` y `puntos_clave`, y crea la tabla `repeticiones_analisis` (completando **36 tablas de VolleyScan**).
- `001_replays_sesion.sql` crea `replays_sesion` con `IF NOT EXISTS` (idempotente respecto al esquema base).

### Paso 4: Ejecutar migraciones internas de Django (10 tablas)
Desde el shell del servicio `volleyscan-backend` (o con el entorno configurado apuntando a Aiven):

```bash
python manage.py migrate
```

Esto crea las 10 tablas internas requeridas por las aplicaciones de Django (`auth_*`, `django_admin_log`, `django_content_type`, `django_migrations`, `django_session`) sin modificar las 36 tablas de negocio de VolleyScan.

### Paso 5: Verificación y usuario administrador inicial
1. Comprobar en MySQL con `SHOW TABLES;` que existan **46 tablas** en total (36 de VolleyScan + 10 de Django) y los 2 triggers sobre `ejercicios_rutina`.
2. Si es un entorno nuevo, crear el administrador inicial:

```bash
python manage.py crear_admin --email <correo_admin> --nombre <Nombre> --apellido <Apellido>
```
