# Instalación local

## Estructura del proyecto

| Carpeta | Contenido | Tecnología | Rama de trabajo | Dónde se despliega |
|---|---|---|---|---|
| `Backend_VolleyScan` | API REST principal, autenticación, gestión y persistencia en MySQL | Python, Django REST Framework, PyMySQL | `develop` | Render (`volleyscan-backend`) |
| `VolleyScan_Next/volleyscan` | Aplicación web (panel de usuario, entrenador y administrador) | Next.js, React, Tailwind CSS, MediaPipe | `main` | Vercel (`volley-scan-next`) |
| `VolleyScan_Next/backend` | Microservicio de análisis biomecánico (REST y WebSockets) | Python, FastAPI, OpenCV, MediaPipe | `main` | Render (`volleyscan-fastapi`) |
| `chat_bot/VolleyIA/ia-fastapi` | Microservicio de chat IA para entrenadores | Python, FastAPI, Google Gemini API | `develop` | Render (`volleyscan-chat-ia`) |
| `volleyscan_flutter` | Aplicación móvil multiplataforma | Dart, Flutter | `main` | APK (compilación distribuida) |
| `VolleyScan_Docs` | Manual técnico y manual de usuario | Markdown, MkDocs Material | `main` | TODO: confirmar |

> [!IMPORTANT]
> La rama `main` de `Backend_VolleyScan` y `chat_bot` solo tiene el commit inicial, así que después de clonarlos hay que ejecutar `git checkout develop`.

## 1. Base de datos (MySQL)
Los modelos de `Backend_VolleyScan` tienen `managed = False`, por lo que Django **no** crea ni migra las tablas de negocio. Importa el esquema y triggers desde `Backend_VolleyScan/database/volleyscan_schema.sql`:

```powershell
mysql -u root -p < D:\volleyscan\Backend_VolleyScan\database\volleyscan_schema.sql
```

## 2. Backend (`Backend_VolleyScan`)
```powershell
cd D:\volleyscan\Backend_VolleyScan
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
# Editar .env con DB_NAME, DB_USER, DB_PASSWORD y DJANGO_SECRET_KEY
python manage.py runserver
```

### Crear el primer administrador
Con la base de datos creada y el entorno virtual activo, ejecuta:
```powershell
python manage.py crear_admin --email admin@ejemplo.com --nombre Admin --apellido VolleyScan
```
El comando solicitará la contraseña de forma interactiva (también acepta la variable de entorno `ADMIN_PASSWORD`). Se recomienda cambiar la contraseña tras el primer ingreso.

## 3. Microservicio Biomecánico (`VolleyScan_Next/backend`)
```powershell
cd D:\volleyscan\VolleyScan_Next
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py
```
El comando `python main.py` inicia `uvicorn` en `0.0.0.0:8001` (configurable mediante `SERVER_HOST`, `SERVER_PORT` y `DEBUG` en `VolleyScan_Next/.env`).

## 4. Web (`VolleyScan_Next`)
```powershell
cd D:\volleyscan\VolleyScan_Next\volleyscan
npm ci
Copy-Item .env.example .env.local
# Editar .env.local si se requiere una URL distinta a http://127.0.0.1:8000/api o http://127.0.0.1:8001
npm run dev
```

## 5. Móvil (`volleyscan_flutter`)
```powershell
cd D:\volleyscan\volleyscan_flutter
flutter pub get
# En emulador Android usa http://10.0.2.2:8000/api (valor por defecto en Android)
# En Web/Windows/iOS usa http://127.0.0.1:8000/api
flutter run --dart-define=API_URL=http://127.0.0.1:8000/api
```

> [!NOTE]
> La constante `AI_API_URL` apunta a un servicio externo de IA Chat (puerto `8010` por defecto) que aún no forma parte de los repositorios; la función de chat en móvil no funcionará hasta que dicho servicio esté disponible (`TODO: confirmar` su despliegue).

## 6. Verificación
- **Backend Django:** Abrir `http://127.0.0.1:8000/api/` o probar un endpoint (por ejemplo `POST /api/auth/login`).
- **Microservicio FastAPI:** Consultar `http://127.0.0.1:8001/api/health` (`{"status": "ok", ...}`).
- **Web:** Abrir `http://localhost:3000` en el navegador.
- **Móvil:** Verificar que la aplicación compila y se conecta al backend configurado.
