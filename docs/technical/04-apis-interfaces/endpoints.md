# Endpoints

## Módulo `autenticacion` (`/api/auth/...`)
> [!NOTE]
> Las rutas `/api/auth/login` y `/api/auth/registro` están definidas en `panel_entrenador/urls.py` porque `LoginView` y `RegistroView` residen en esa app; `/api/auth/google` se enruta desde `volleyscan/urls.py` hacia `panel_usuario.google.GoogleLoginView`; y `/api/auth/recuperar` y `/api/auth/restablecer` provienen de `autenticacion/urls.py`.

### `POST /api/auth/login`
- **Rol requerido:** Público (sin token).
- **Parámetros (JSON):** `email` (string, requerido), `password` (string, requerido).
- **Respuesta exitosa (`200 OK`):**
```json
{
  "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.ejemplo",
  "usuario": {
    "id": 1,
    "nombre": "Ana",
    "apellido": "López",
    "email": "ana@ejemplo.com",
    "rol": "atleta",
    "foto_url": null
  }
}
```
- **Errores posibles:** `400` (campos faltantes), `401` (credenciales inválidas), `403` (cuenta inactiva), `429` (límite de intentos).

### `POST /api/auth/registro`
- **Rol requerido:** Público (sin token). Crea siempre un usuario con rol `atleta`.
- **Parámetros (JSON):** `nombre` (string, requerido), `apellido` (string, requerido), `email` (string, requerido), `password` (string, requerido).
- **Respuesta exitosa (`201 Created`):**
```json
{
  "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.ejemplo",
  "usuario": {
    "id": 2,
    "nombre": "Carlos",
    "apellido": "Pérez",
    "email": "carlos@ejemplo.com",
    "rol": "atleta"
  }
}
```
- **Errores posibles:** `400` (validación de campos), `409` (correo ya registrado).

### `POST /api/auth/google`
- **Rol requerido:** Público (sin token).
- **Parámetros (JSON):** `credential` (string, requerido; token ID emitido por Google).
- **Respuesta exitosa (`200 OK`):** Devuelve `{ "access": "...", "usuario": { ... } }`.
- **Errores posibles:** `400` (campo faltante o inválido), `401` (token de Google inválido), `403` (cuenta inactiva), `503` (`GOOGLE_CLIENT_ID` no configurado).

### `POST /api/auth/recuperar`
- **Rol requerido:** Público (sin token).
- **Parámetros (JSON):** `email` (string, requerido).
- **Respuesta exitosa (`200 OK`):**
```json
{
  "detail": "Si el correo existe, se enviará un enlace de recuperación."
}
```
- **Errores posibles:** `400` (correo inválido o faltante), `429` (límite de intentos).

### `POST /api/auth/restablecer`
- **Rol requerido:** Público (sin token JWT de sesión; requiere token de recuperación).
- **Parámetros (JSON):** `token` (string, requerido), `password_nueva` (string, requerido).
- **Respuesta exitosa (`200 OK`):**
```json
{
  "detail": "Contraseña actualizada correctamente."
}
```
- **Errores posibles:** `400` (token inválido/vencido o contraseña inválida).


## Módulo `analisis` (`/api/ia/analisis/...`)
> [!NOTE]
> En `volleyscan/urls.py` se incluye `analisis.urls` bajo el prefijo `api/ia/`, por lo que las rutas completas inician en `/api/ia/analisis/...`.

### `POST /api/ia/analisis/sesiones`
- **Rol requerido:** Autenticado (`IsAuthenticated`, cualquier usuario registrado en `usuarios`).
- **Parámetros (JSON):** Datos de la sesión de análisis (técnica, repeticiones, errores, etc.; validados en `analisis.mapeo`).
- **Respuesta exitosa (`201 Created` o `200 OK` si ya existía por `cliente_uuid`):**
```json
{
  "id": 15,
  "duplicada": false
}
```
- **Errores posibles:** `400` (`ErrorValidacion`), `401` (no autenticado), `403` (cuenta no registrada en `usuarios`).

### `GET /api/ia/analisis/sesiones`
- **Rol requerido:** Autenticado (`IsAuthenticated`).
- **Parámetros (Query):** `tecnica` (opcional, por defecto `"remate"`), `limite` (opcional, por defecto `50`), `desplazamiento` (opcional, por defecto `0`).
- **Respuesta exitosa (`200 OK`):** Lista JSON de sesiones del usuario autenticado (`[...]`).
- **Errores posibles:** `401` (no autenticado), `403` (cuenta no registrada en `usuarios`).

### `GET /api/ia/analisis/sesiones/<pk>`
- **Rol requerido:** Autenticado (`IsAuthenticated`).
- **Parámetros (URL):** `pk` (entero, ID de la sesión).
- **Respuesta exitosa (`200 OK`):** Objeto JSON con el detalle de la sesión, repeticiones, errores y recomendaciones.
- **Errores posibles:** `401` (no autenticado), `403` (cuenta no registrada), `404` (`No existe esa sesión.`).

### `DELETE /api/ia/analisis/sesiones/<pk>`
- **Rol requerido:** Autenticado (`IsAuthenticated`).
- **Parámetros (URL):** `pk` (entero, ID de la sesión).
- **Respuesta exitosa (`204 No Content`):** Sin cuerpo.
- **Errores posibles:** `401` (no autenticado), `403` (cuenta no registrada), `404` (`No existe esa sesión.`).

### `GET /api/ia/analisis/estadisticas`
- **Rol requerido:** Autenticado (`IsAuthenticated`).
- **Parámetros (Query):** `tecnica` (opcional, por defecto `"remate"`).
- **Respuesta exitosa (`200 OK`):** Objeto JSON con cifras de cabecera, evolución y qué trabajar primero.
- **Errores posibles:** `401` (no autenticado), `403` (cuenta no registrada en `usuarios`).


## Módulo `historial` (`/api/analisis/...`)
> [!NOTE]
> En `volleyscan/urls.py` se incluye `historial.urls` bajo el prefijo `api/`, y su única ruta es `/api/analisis/sesiones`.
>
> **Diferencia entre `analisis` y `historial`:**
> - `POST /api/ia/analisis/sesiones` (`analisis`, con prefijo `/api/ia/`) es el módulo principal de historial consumido por `VolleyScan_Next` (`src/lib/historial/api.js` usa `PREFIJO = '/ia'`), que además ofrece `GET` (listado y detalle), `DELETE` y estadísticas.
> - `POST /api/analisis/sesiones` (`historial`, sin `/ia/`) expone únicamente `POST` y guarda en las mismas tablas (`sesiones_analisis`, `repeticiones_analisis`, `errores_detectados`); es llamado desde `VolleyScan_Next/src/lib/historial/sesionAnalisis.js:77` (`TODO: confirmar` si `historial` quedará en desuso frente a `analisis`).

### `POST /api/analisis/sesiones`
- **Rol requerido:** Autenticado (`IsAuthenticated`, con límite de peticiones `LimiteSesiones`).
- **Parámetros (JSON):** Datos de la sesión de análisis validados por `limpiar_sesion` (`cliente_uuid`, técnica, repeticiones, etc.).
- **Respuesta exitosa (`201 Created` si es nueva, `200 OK` si ya existía para el mismo usuario):**
```json
{
  "id": 15,
  "cliente_uuid": "550e8400-e29b-41d4-a716-446655440000",
  "creada": true,
  "total_repeticiones": 12,
  "repeticiones_validas": 10
}
```
- **Errores posibles:** `400` (`PayloadInvalido`), `401` (no autenticado), `409` (`Identificador de sesión no disponible.` si el `cliente_uuid` pertenece a otro usuario), `429` (límite de peticiones `LimiteSesiones`).


## Módulo `panel_usuario` (`/api/usuario/...`)

### Perfil y seguridad
- **`GET /api/usuario/perfil/`** — Rol: `atleta` (`EsAtleta`). Devuelve los datos del perfil del atleta autenticado (`200 OK`). Errores: `401`, `403`.
- **`PUT /api/usuario/perfil/`** — Rol: `atleta`. Actualiza campos editables (`nombre`, `apellido`, `email`, `nivel`, `posicion`, `peso`, `estatura`, `fecha_nac`). Respuesta: `200 OK` con perfil actualizado. Errores: `400`, `401`, `403`.
- **`DELETE /api/usuario/perfil/`** — Rol: `atleta`. Desactiva/elimina lógicamente la cuenta propia (`204 No Content` o `200 OK`; `TODO: confirmar` código exacto). Errores: `401`, `403`.
- **`PUT /api/usuario/perfil/password/`** — Rol: `atleta`. Parámetros: `password_actual`, `password_nueva`. Respuesta: `200 OK`. Errores: `400`, `401`, `403`.
- **`POST /api/usuario/perfil/foto/`** — Rol: `atleta`. Parámetros: `multipart/form-data` con campo `foto` (JPG/PNG/WEBP). Respuesta: `200 OK` con `foto_url`. Errores: `400`, `401`, `403`, `413`, `429`.
- **`DELETE /api/usuario/perfil/foto/`** — Rol: `atleta`. Elimina la foto de perfil (`200 OK` o `204 No Content`). Errores: `401`, `403`.

### Dashboard, progreso y configuración
- **`GET /api/usuario/dashboard/`** — Rol: `atleta`. Devuelve resumen del dashboard (último análisis, rutina del día, métricas). Respuesta: `200 OK`. Errores: `401`, `403`.
- **`GET /api/usuario/progreso/`** — Rol: `atleta`. Devuelve métricas semanales de progreso (`200 OK`). Errores: `401`, `403`.
- **`GET /api/usuario/configuracion/`** — Rol: `atleta`. Devuelve preferencias (`unidad_medida`, `idioma`, `tema`, `calidad_video`, `guardar_videos`, `notif_*`, `compartir_progreso`, `permitir_comentarios`, `visibilidad_analisis`). Respuesta: `200 OK`. Errores: `401`, `403`.
- **`PUT /api/usuario/configuracion/`** — Rol: `atleta`. Actualiza preferencias de configuración (`200 OK`). Errores: `400`, `401`, `403`.

### Rutinas
- **`GET /api/usuario/rutinas/`** — Rol: `atleta`. Lista las rutinas asignadas al atleta (`200 OK`). Errores: `401`, `403`.
- **`GET /api/usuario/rutinas/<pk>/`** — Rol: `atleta`. Detalle de una rutina propia y sus ejercicios (`200 OK`). Errores: `401`, `403`, `404`.
- **`PUT /api/usuario/rutinas/<pk>/ejercicios/<eid>/completar/`** — Rol: `atleta`. Marca/desmarca un ejercicio de la rutina como completado (`200 OK`). Errores: `400`, `401`, `403`, `404`.

### Contenido educativo
- **`GET /api/usuario/contenido/`** — Rol: `atleta`. Lista contenido educativo activo (`200 OK`). Errores: `401`, `403`.
- **`GET /api/usuario/contenido/<pk>/`** — Rol: `atleta`. Detalle de un recurso educativo activo (`200 OK`). Errores: `401`, `403`, `404`.

### Notificaciones
- **`GET /api/usuario/notificaciones/`** — Rol: `atleta`. Lista notificaciones del atleta (`200 OK`). Errores: `401`, `403`.
- **`DELETE /api/usuario/notificaciones/`** — Rol: `atleta`. Elimina todas las notificaciones propias (`200 OK` / `204 No Content`). Errores: `401`, `403`.
- **`DELETE /api/usuario/notificaciones/<pk>/`** — Rol: `atleta`. Elimina una notificación propia (`204 No Content` / `200 OK`). Errores: `401`, `403`, `404`.
- **`PUT /api/usuario/notificaciones/<pk>/leer/`** — Rol: `atleta`. Marca una notificación propia como leída (`200 OK`). Errores: `401`, `403`, `404`.
- **`PUT /api/usuario/notificaciones/leer-todas/`** — Rol: `atleta`. Marca todas las notificaciones propias como leídas (`200 OK`). Errores: `401`, `403`.

### Sesiones de análisis (ORM)
- **`GET /api/usuario/sesiones/`** — Rol: `atleta`. Lista sesiones de análisis del atleta (`200 OK`). Errores: `401`, `403`.
- **`POST /api/usuario/sesiones/`** — Rol: `atleta`. Crea una sesión de análisis (`201 Created` o `200 OK` si ya existe por `cliente_uuid`). Errores: `400`, `401`, `403`.
- **`GET /api/usuario/sesiones/<pk>/`** — Rol: `atleta`. Detalle de una sesión propia (`200 OK`). Errores: `401`, `403`, `404`.
- **`DELETE /api/usuario/sesiones/<pk>/`** — Rol: `atleta`. Elimina una sesión propia (`204 No Content`). Errores: `401`, `403`, `404`.

### Dispositivos y sesiones activas
- **`GET /api/usuario/dispositivos/`** — Rol: `IsAuthenticated` (cualquier usuario autenticado). Lista dispositivos activos del usuario (`200 OK`). Errores: `401`.
- **`DELETE /api/usuario/dispositivos/<pk>/`** — Rol: `IsAuthenticated`. Desactiva un dispositivo propio (`204 No Content` / `200 OK`). Errores: `401`, `404`.
- **`POST /api/usuario/dispositivos/cerrar-otros/`** — Rol: `IsAuthenticated`. Cierra las demás sesiones activas excepto la actual (`200 OK`). Errores: `401`.
- **`POST /api/usuario/dispositivos/cerrar-actual/`** — Rol: `IsAuthenticated`. Cierra la sesión actual (`200 OK`). Errores: `401`.
