# Instalación local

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

## 3. Web (`VolleyScan_Next`)
```powershell
cd D:\volleyscan\VolleyScan_Next\volleyscan
npm ci
Copy-Item .env.example .env.local
# Editar .env.local si se requiere una URL distinta a http://127.0.0.1:8000/api
npm run dev
```

## 4. Móvil (`volleyscan_flutter`)
```powershell
cd D:\volleyscan\volleyscan_flutter
flutter pub get
# En emulador Android usa http://10.0.2.2:8000/api (valor por defecto en Android)
# En Web/Windows/iOS usa http://127.0.0.1:8000/api
flutter run --dart-define=API_URL=http://127.0.0.1:8000/api
```

> [!NOTE]
> La constante `AI_API_URL` apunta a un servicio externo de IA Chat (puerto `8010` por defecto) que aún no forma parte de los repositorios; la función de chat en móvil no funcionará hasta que dicho servicio esté disponible (`TODO: confirmar` su despliegue).

## 5. Verificación
- **Backend:** Abrir `http://127.0.0.1:8000/api/` o probar un endpoint (por ejemplo `POST /api/auth/login`).
- **Web:** Abrir `http://localhost:3000` en el navegador.
- **Móvil:** Verificar que la aplicación compila y se conecta al backend configurado.
