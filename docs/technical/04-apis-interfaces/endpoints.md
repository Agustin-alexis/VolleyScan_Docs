# Endpoints

## Módulo `autenticacion` (`/api/auth/...`)
!!! note "Nota"
    Las rutas `/api/auth/login` y `/api/auth/registro` están definidas en `panel_entrenador/urls.py` porque `LoginView` y `RegistroView` residen en esa app; y `/api/auth/recuperar` y `/api/auth/restablecer` provienen de `autenticacion/urls.py`.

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

!!! note "Nota"
    `POST /api/auth/google` existe en el backend pero el inicio de sesión con Google está deshabilitado en la web y en la app móvil.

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
!!! note "Nota"
    En `volleyscan/urls.py` se incluye `analisis.urls` bajo el prefijo `api/ia/`, por lo que las rutas completas inician en `/api/ia/analisis/...`. Los módulos `analisis` y `vinculos` comparten el prefijo `/api/ia/`.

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
!!! note "Nota"
    En `volleyscan/urls.py` se incluye `historial.urls` bajo el prefijo `api/`, y su única ruta es `/api/analisis/sesiones`.

    **Diferencia entre `analisis` y `historial`:**
    - `POST /api/ia/analisis/sesiones` (`analisis`, con prefijo `/api/ia/`) es el módulo principal y activo consumido tanto por `VolleyScan_Next` (`src/lib/historial/sesionAnalisis.js` y `src/lib/historial/api.js`) como por `volleyscan_flutter` (`lib/services/api_service.dart`); además ofrece `GET` (listado y detalle), `DELETE` y estadísticas.
    - `POST /api/analisis/sesiones` (`historial`, sin `/ia/`) sigue montado en `volleyscan/urls.py` y coexiste escribiendo en las mismas tablas (`sesiones_analisis`, `repeticiones_analisis`, `errores_detectados`), pero actualmente **no tiene consumidores en web ni móvil** (solo es ejercitado por `scripts/pruebas_api/probar_historial.py`).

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
- **`DELETE /api/usuario/perfil/`** — Rol: `atleta`. Desactiva lógicamente la cuenta propia (`activo = False` en `panel_usuario/perfil/views.py:30-34`). Respuesta: `204 No Content`. Errores: `401`, `403`.
- **`PUT /api/usuario/perfil/password/`** — Rol: `atleta`. Parámetros: `password_actual`, `password_nueva`. Respuesta: `200 OK`. Errores: `400`, `401`, `403`.
- **`POST /api/usuario/perfil/foto/`** — Rol: `atleta`. Parámetros: `multipart/form-data` con campo `foto` (JPG/PNG/WEBP). Respuesta: `200 OK` con `foto_url`. Errores: `400`, `401`, `403`, `413`, `429`.
- **`DELETE /api/usuario/perfil/foto/`** — Rol: `atleta`. Elimina la foto de perfil (`204 No Content` en `panel_usuario/perfil/views.py:99-105`). Errores: `401`, `403`.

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


## Módulo `vinculos` (`/api/ia/...`)
!!! note "Nota"
    En `volleyscan/urls.py` se incluye `vinculos.urls` bajo el prefijo `api/ia/` (prefijo compartido con el módulo `analisis`). Todas las rutas aceptan barra final opcional (`/?`).
    Este primer bloque cubre **vínculos atleta–entrenador, equipos e invitaciones** (las rutas de progreso, sesiones de deportistas, avisos, rutinas, niveles, horario y partidos se documentan en el bloque siguiente).

### Vínculos atleta–entrenador (Atleta y Entrenador)

#### `GET /api/ia/vinculos/entrenadores`
- **Rol requerido:** Atleta.
- **Parámetros (Query):** `q` (string, opcional; filtra por nombre y apellido del entrenador).
- **Respuesta exitosa (`200 OK`):**
```json
[
  {
    "id": 7,
    "nombre": "Carlos",
    "apellido": "Mendoza",
    "fotoUrl": null,
    "deportistas": 12
  }
]
```
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `atleta` o cuenta inactiva).

#### `GET /api/ia/vinculos/mi-entrenador`
- **Rol requerido:** Atleta.
- **Parámetros:** Ninguno.
- **Respuesta exitosa (`200 OK`):**
```json
{
  "vinculo": {
    "id": 21,
    "estado": "aceptado",
    "solicitadoEn": "2026-11-10T14:20:00Z",
    "respondidoEn": "2026-11-10T15:05:00Z",
    "entrenador": {
      "id": 7,
      "nombre": "Carlos",
      "apellido": "Mendoza",
      "fotoUrl": null
    }
  },
  "ultimoRechazo": null
}
```
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `atleta` o cuenta inactiva).

#### `DELETE /api/ia/vinculos/mi-entrenador`
- **Rol requerido:** Atleta. Cancela la solicitud pendiente (`cancelado`) o finaliza el vínculo activo (`finalizado`).
- **Parámetros:** Ninguno.
- **Respuesta exitosa (`204 No Content`):** Sin cuerpo.
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `atleta` o cuenta inactiva), `404` (`No tienes un entrenador ni una solicitud pendiente.`).

#### `POST /api/ia/vinculos/solicitudes`
- **Rol requerido:** Atleta.
- **Parámetros (JSON):** `entrenadorId` (entero, requerido).
- **Respuesta exitosa (`201 Created`):**
```json
{
  "id": 25
}
```
- **Errores posibles:** `400` (`Falta el entrenador que quieres elegir.` o `No puedes elegirte a ti mismo.`), `401` (no autenticado), `403` (rol distinto de `atleta` o cuenta inactiva), `404` (`Ese entrenador no existe o no está disponible.`), `409` (`Ya tienes un entrenador.`, `Ya tienes una solicitud pendiente...` o ya vinculado por equipo).

#### `GET /api/ia/vinculos/solicitudes-recibidas`
- **Rol requerido:** Entrenador.
- **Parámetros:** Ninguno.
- **Respuesta exitosa (`200 OK`):** Lista de atletas con solicitud `pendiente` (incluye perfil y resumen `ia`).
```json
[
  {
    "id": 14,
    "nombre": "Laura",
    "apellido": "Gómez",
    "fotoUrl": null,
    "email": "laura@ejemplo.com",
    "nivel": "intermedio",
    "posicion": "punta",
    "pesoKg": 62.5,
    "estaturaM": 1.74,
    "fechaNac": "2004-05-12",
    "edad": 22,
    "activo": true,
    "vinculoId": 25,
    "solicitadoEn": "2026-11-18T10:00:00Z",
    "desde": null,
    "ia": null
  }
]
```
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `entrenador` o cuenta inactiva).

#### `POST /api/ia/vinculos/solicitudes/<pk>/responder`
- **Rol requerido:** Entrenador.
- **Parámetros (URL):** `pk` (entero, ID del vínculo/solicitud).
- **Parámetros (JSON):** `accion` (`"aceptar"` | `"rechazar"`, requerido).
- **Respuesta exitosa (`200 OK`):**
```json
{
  "estado": "aceptado"
}
```
- **Errores posibles:** `400` (`La acción debe ser 'aceptar' o 'rechazar'.`), `401` (no autenticado), `403` (rol distinto de `entrenador` o cuenta inactiva), `404` (`Solicitud no encontrada.`), `409` (`Esa solicitud ya no está pendiente.`).

#### `GET /api/ia/vinculos/deportistas`
- **Rol requerido:** Entrenador.
- **Parámetros (Query):** `q` (string, opcional; filtra por nombre y apellido).
- **Respuesta exitosa (`200 OK`):** Lista de deportistas con vínculo `aceptado`, perfil deportivo y resumen `ia`.
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `entrenador` o cuenta inactiva).

#### `GET /api/ia/vinculos/deportistas/<atleta_id>`
- **Rol requerido:** Entrenador.
- **Parámetros (URL):** `atleta_id` (entero, ID del atleta).
- **Respuesta exitosa (`200 OK`):** Ficha completa del deportista con perfil y resumen de sesiones de IA.
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `entrenador` o cuenta inactiva), `404` (atleta sin vínculo aceptado con este entrenador).

#### `DELETE /api/ia/vinculos/deportistas/<atleta_id>`
- **Rol requerido:** Entrenador. Retira al deportista de la lista del entrenador y de los equipos donde este entrena.
- **Parámetros (URL):** `atleta_id` (entero, ID del atleta).
- **Respuesta exitosa (`204 No Content`):** Sin cuerpo.
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `entrenador` o cuenta inactiva), `404` (`Ese deportista no está en tu lista.`).

---

### Equipos (Entrenador y Deportista)

#### `GET /api/ia/equipos`
- **Rol requerido:** Entrenador.
- **Parámetros:** Ninguno.
- **Respuesta exitosa (`200 OK`):**
```json
[
  {
    "id": 3,
    "nombre": "Juvenil Femenino A",
    "categoria": "Sub-19",
    "temporada": "2026-2",
    "esPropietario": true,
    "deportistas": 10,
    "entrenadores": 2,
    "invitacionesPendientes": 1,
    "creadoEn": "2026-09-01T12:00:00Z"
  }
]
```
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `entrenador` o cuenta inactiva).

#### `POST /api/ia/equipos`
- **Rol requerido:** Entrenador.
- **Parámetros (JSON):** `nombre` (string, requerido, 2–100 caracteres), `categoria` (string, opcional, máx. 50), `temporada` (string, opcional, máx. 20).
- **Respuesta exitosa (`201 Created`):**
```json
{
  "id": 4
}
```
- **Errores posibles:** `400` (nombre obligatorio, corto o campos inválidos), `401` (no autenticado), `403` (rol distinto de `entrenador` o cuenta inactiva), `409` (`Ya tienes un equipo con ese nombre.`).

#### `GET /api/ia/equipos/<pk>`
- **Rol requerido:** Entrenador (miembro activo del equipo).
- **Parámetros (URL):** `pk` (entero, ID del equipo).
- **Respuesta exitosa (`200 OK`):**
```json
{
  "id": 3,
  "nombre": "Juvenil Femenino A",
  "categoria": "Sub-19",
  "temporada": "2026-2",
  "esPropietario": true,
  "deportistas": [
    {
      "id": 14,
      "nombre": "Laura",
      "apellido": "Gómez",
      "fotoUrl": null,
      "nivel": "intermedio",
      "posicion": "punta",
      "numeroCamiseta": 7,
      "desde": "2026-09-05"
    }
  ],
  "entrenadores": [
    {
      "id": 7,
      "nombre": "Carlos",
      "apellido": "Mendoza",
      "email": "carlos.coach@ejemplo.com",
      "fotoUrl": null,
      "esPropietario": true,
      "soyYo": true,
      "desde": "2026-09-01"
    }
  ],
  "invitaciones": [
    {
      "id": 18,
      "tipo": "deportista",
      "email": "nueva@ejemplo.com",
      "creadaEn": "2026-11-19T16:00:00Z",
      "venceEn": "2026-11-26T16:00:00Z",
      "vencida": false,
      "invitadoPor": "Carlos Mendoza"
    }
  ]
}
```
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `entrenador` o cuenta inactiva), `404` (`Equipo no encontrado.`).

#### `PUT /api/ia/equipos/<pk>`
- **Rol requerido:** Entrenador (miembro activo del equipo).
- **Parámetros (URL):** `pk` (entero, ID del equipo).
- **Parámetros (JSON):** `nombre` (string, requerido), `categoria` (string, opcional), `temporada` (string, opcional).
- **Respuesta exitosa (`200 OK`):** `{ "id": 3 }`.
- **Errores posibles:** `400` (validación), `401`, `403`, `404` (`Equipo no encontrado.`), `409` (`Ya tienes un equipo con ese nombre.`).

#### `DELETE /api/ia/equipos/<pk>`
- **Rol requerido:** Entrenador (solo el propietario del equipo). Archiva el equipo, cierra asignaciones de deportistas y revoca invitaciones pendientes.
- **Parámetros (URL):** `pk` (entero, ID del equipo).
- **Respuesta exitosa (`204 No Content`):** Sin cuerpo.
- **Errores posibles:** `401`, `403` (`Solo el propietario del equipo puede archivarlo.` o rol inválido), `404` (`Equipo no encontrado.`).

#### `PUT /api/ia/equipos/<pk>/deportistas/<atleta_id>`
- **Rol requerido:** Entrenador (miembro activo del equipo).
- **Parámetros (URL):** `pk` (entero, ID del equipo), `atleta_id` (entero, ID del atleta).
- **Parámetros (JSON):** `posicion` (string, opcional, máx. 50), `numeroCamiseta` (entero `0..99` o `null`, opcional).
- **Respuesta exitosa (`200 OK`):** `{ "id": 14 }`.
- **Errores posibles:** `400` (número o posición inválida), `401`, `403`, `404` (`Equipo no encontrado.` o `Ese deportista no está en el equipo.`), `409` (`El número <n> ya lo tiene otro deportista del equipo.`).

#### `DELETE /api/ia/equipos/<pk>/deportistas/<atleta_id>`
- **Rol requerido:** Entrenador (miembro activo del equipo).
- **Parámetros (URL):** `pk` (entero, ID del equipo), `atleta_id` (entero, ID del atleta).
- **Respuesta exitosa (`204 No Content`):** Sin cuerpo.
- **Errores posibles:** `401`, `403`, `404` (`Equipo no encontrado.` o `Ese deportista no está en el equipo.`).

#### `DELETE /api/ia/equipos/<pk>/entrenadores/<entrenador_id>`
- **Rol requerido:** Entrenador. El propietario puede quitar a otro entrenador; cualquier entrenador puede salirse; el propietario no puede salir.
- **Parámetros (URL):** `pk` (entero, ID del equipo), `entrenador_id` (entero, ID del entrenador).
- **Respuesta exitosa (`204 No Content`):** Sin cuerpo.
- **Errores posibles:** `400` (`El propietario no puede salir del equipo...`), `401`, `403` (`Solo el propietario puede quitar a otro entrenador.`), `404` (`Equipo no encontrado.` o `Ese entrenador no está en el equipo.`).

#### `GET /api/ia/mis-equipos`
- **Rol requerido:** Atleta.
- **Parámetros:** Ninguno.
- **Respuesta exitosa (`200 OK`):**
```json
[
  {
    "id": 3,
    "nombre": "Juvenil Femenino A",
    "categoria": "Sub-19",
    "temporada": "2026-2",
    "posicion": "punta",
    "numeroCamiseta": 7,
    "desde": "2026-09-05",
    "integrantes": 10,
    "entrenadores": [
      {
        "id": 7,
        "nombre": "Carlos",
        "apellido": "Mendoza",
        "fotoUrl": null,
        "esPropietario": true
      }
    ]
  }
]
```
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `atleta` o cuenta inactiva).

---

### Invitaciones a equipos

#### `POST /api/ia/equipos/<pk>/invitaciones`
- **Rol requerido:** Entrenador (miembro activo del equipo).
- **Parámetros (URL):** `pk` (entero, ID del equipo).
- **Parámetros (JSON):** `tipo` (`"deportista"` | `"entrenador"`, requerido), `email` (string, requerido).
- **Respuesta exitosa (`201 Created`):**
```json
{
  "id": 18,
  "email": "nueva@ejemplo.com",
  "tipo": "deportista",
  "enlace": "https://app.ejemplo.com/invitacion/token_ejemplo",
  "emailEnviado": true,
  "venceEn": "2026-11-27T16:00:00Z"
}
```
- **Errores posibles:** `400` (tipo/correo inválido, auto-invitación o límite de 100 pendientes en el equipo), `401`, `403`, `404` (`Equipo no encontrado.`), `409` (ya pertenece al equipo o ya existe invitación pendiente), `429` (límite diario de 40 invitaciones).

#### `DELETE /api/ia/equipos/<pk>/invitaciones/<inv>`
- **Rol requerido:** Entrenador (miembro activo del equipo).
- **Parámetros (URL):** `pk` (entero, ID del equipo), `inv` (entero, ID de la invitación).
- **Respuesta exitosa (`204 No Content`):** Sin cuerpo.
- **Errores posibles:** `401`, `403`, `404` (`Equipo no encontrado.` o `Invitación no encontrada.`).

#### `POST /api/ia/equipos/<pk>/invitaciones/<inv>/reenviar`
- **Rol requerido:** Entrenador (miembro activo del equipo). Genera un nuevo token, renueva vigencia (7 días) y reenvía el correo.
- **Parámetros (URL):** `pk` (entero, ID del equipo), `inv` (entero, ID de la invitación).
- **Respuesta exitosa (`200 OK`):** Mismo formato JSON que `POST /api/ia/equipos/<pk>/invitaciones`.
- **Errores posibles:** `401`, `403`, `404` (`Equipo no encontrado.` o `Invitación no encontrada.`), `429` (espera mínima de 60 segundos entre reenvíos o límite diario de 40).

#### `GET /api/ia/invitaciones/mias`
- **Rol requerido:** Cualquier usuario autenticado (`atleta` o `entrenador`). Lista invitaciones pendientes dirigidas al correo y rol del usuario autenticado.
- **Parámetros:** Ninguno.
- **Respuesta exitosa (`200 OK`):**
```json
[
  {
    "id": 18,
    "tipo": "deportista",
    "equipo": {
      "id": 3,
      "nombre": "Juvenil Femenino A",
      "categoria": "Sub-19",
      "temporada": "2026-2"
    },
    "invitadoPor": "Carlos Mendoza",
    "creadaEn": "2026-11-19T16:00:00Z",
    "venceEn": "2026-11-26T16:00:00Z"
  }
]
```
- **Errores posibles:** `401` (no autenticado).

#### `POST /api/ia/invitaciones/<pk>/<accion>`
- **Rol requerido:** Cualquier usuario autenticado (`atleta` o `entrenador`, debe coincidir con el correo y el `tipo` de la invitación).
- **Parámetros (URL):** `pk` (entero, ID de la invitación), `accion` (`"aceptar"` | `"rechazar"`).
- **Respuesta exitosa (`200 OK`):**
```json
{
  "estado": "aceptada",
  "equipoId": 3,
  "equipo": "Juvenil Femenino A",
  "tipo": "deportista"
}
```
- **Errores posibles:** `400` (acción inválida), `401`, `403` (cuenta inactiva, correo o rol no coincide con la invitación), `404` (invitación inexistente), `409` (ya respondida/revocada), `410` (invitación vencida o equipo inactivo).

#### `GET /api/ia/invitaciones/enlace/<token>`
- **Rol requerido:** Público (sin sesión). Vista previa mínima del enlace recibido por correo.
- **Parámetros (URL):** `token` (string `[A-Za-z0-9_-]{20,100}`).
- **Respuesta exitosa (`200 OK`):**
```json
{
  "estado": "pendiente",
  "tipo": "deportista",
  "equipo": "Juvenil Femenino A",
  "categoria": "Sub-19",
  "temporada": "2026-2",
  "invitadoPor": "Carlos Mendoza",
  "emailPista": "n***@ejemplo.com",
  "venceEn": "2026-11-26T16:00:00Z"
}
```
- **Errores posibles:** `404` (`Esta invitación no existe o el enlace es incorrecto.`).

#### `POST /api/ia/invitaciones/enlace/<token>/<accion>`
- **Rol requerido:** Cualquier usuario autenticado (`atleta` o `entrenador`, debe coincidir con el correo y el `tipo` de la invitación).
- **Parámetros (URL):** `token` (string `[A-Za-z0-9_-]{20,100}`), `accion` (`"aceptar"` | `"rechazar"`).
- **Respuesta exitosa (`200 OK`):** Mismo formato JSON que `POST /api/ia/invitaciones/<pk>/<accion>`.
- **Errores posibles:** `400`, `401`, `403`, `404`, `409`, `410`.

---

### Sesiones y progreso de deportistas (Entrenador)

#### `GET /api/ia/vinculos/deportistas/<atleta_id>/progreso`
- **Rol requerido:** Entrenador (`DeportistaProgresoView`, requiere vínculo `aceptado` con el atleta).
- **Parámetros (URL):** `atleta_id` (entero, ID del atleta).
- **Parámetros (Query):** `tz` (entero opcional, desfase horario en minutos).
- **Respuesta exitosa (`200 OK`):** Objeto JSON con el progreso del deportista (racha, actividad semanal, análisis, rutinas y logros).
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `entrenador`), `404` (sin vínculo aceptado con ese atleta).

#### `GET /api/ia/vinculos/deportistas/<atleta_id>/sesiones`
- **Rol requerido:** Entrenador (con vínculo `aceptado` con el atleta).
- **Parámetros (URL):** `atleta_id` (entero, ID del atleta).
- **Respuesta exitosa (`200 OK`):** Lista JSON de sesiones de análisis de IA del deportista.
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `entrenador`), `404` (sin vínculo aceptado con ese atleta).

#### `GET /api/ia/vinculos/deportistas/<atleta_id>/sesiones/<pk>`
- **Rol requerido:** Entrenador (con vínculo `aceptado` con el atleta).
- **Parámetros (URL):** `atleta_id` (entero, ID del atleta), `pk` (entero, ID de la sesión).
- **Respuesta exitosa (`200 OK`):** Detalle JSON de la sesión (repeticiones, errores y recomendaciones).
- **Errores posibles:** `401`, `403`, `404` (`Sesión no encontrada.` o sin vínculo aceptado).

#### `POST /api/ia/vinculos/deportistas/<atleta_id>/sesiones/<pk>/revision`
- **Rol requerido:** Entrenador (con vínculo `aceptado` con el atleta). Marca o desmarca la revisión de la sesión; la primera vez que se marca como revisada crea un aviso para el atleta.
- **Parámetros (URL):** `atleta_id` (entero, ID del atleta), `pk` (entero, ID de la sesión).
- **Parámetros (JSON):** `revisada` (booleano, opcional, por defecto `true`).
- **Respuesta exitosa (`200 OK`):** Objeto JSON de la sesión actualizada.
- **Errores posibles:** `400` (`'revisada' debe ser true o false.`), `401`, `403`, `404` (`Sesión no encontrada.` o sin vínculo aceptado).

---

### Horario y asistencia (Entrenador y Atleta)

#### `GET /api/ia/horario`
- **Rol requerido:** Entrenador. Lista eventos de sus equipos activos, eventos con deportistas citados y eventos personales dentro del rango.
- **Parámetros (Query):** `desde` (`AAAA-MM-DD`, opcional; por defecto hoy `-45` días), `hasta` (`AAAA-MM-DD`, opcional; por defecto hoy `+90` días; máx. `400` días de rango).
- **Respuesta exitosa (`200 OK`):**
```json
[
  {
    "id": 12,
    "titulo": "Entrenamiento de remate",
    "tipo": "entrenamiento",
    "estado": "programado",
    "fecha": "2026-11-22",
    "horaInicio": "18:00",
    "horaFin": "20:00",
    "ubicacion": "Coliseo Central",
    "notas": "Trabajo de aproximación y salto.",
    "equipo": { "id": 3, "nombre": "Juvenil Femenino A" },
    "deportistas": [],
    "deportista": null,
    "creadoPor": "Carlos Mendoza",
    "puedeEditar": true,
    "asistenciaMarcada": 0
  }
]
```
- **Errores posibles:** `400` (fechas o rango inválido), `401`, `403`.

#### `POST /api/ia/horario`
- **Rol requerido:** Entrenador. Crea un evento (de equipo, de deportistas citados o personal) y notifica a los destinatarios.
- **Parámetros (JSON):** `titulo` (string, requerido, máx. 150), `tipo` (`"entrenamiento"` | `"partido"` | `"evaluacion"` | `"reunion"` | `"otro"`, opcional, por defecto `"entrenamiento"`), `estado` (`"programado"` | `"en_curso"` | `"completado"` | `"cancelado"`, opcional, por defecto `"programado"`), `fecha` (`AAAA-MM-DD`, requerido), `horaInicio` (`HH:MM`, requerido), `horaFin` (`HH:MM`, requerido, posterior a `horaInicio`), `ubicacion` (string, opcional, máx. 150), `notas` (string, opcional, máx. 2000), `equipoId` (entero, opcional), `deportistaIds` (lista de enteros, opcional, máx. 100; incompatible con `equipoId`) o `deportistaId` (entero, opcional por compatibilidad).
- **Respuesta exitosa (`201 Created`):** `{ "id": 12 }`.
- **Errores posibles:** `400` (validación o mezcla de `equipoId` y `deportistaIds`), `401`, `403`, `404` (equipo o deportista no pertenece al entrenador).

#### `PUT /api/ia/horario/<pk>`
- **Rol requerido:** Entrenador (creador o miembro activo del equipo del evento).
- **Parámetros (URL):** `pk` (entero, ID del evento).
- **Parámetros (JSON):** Mismos campos que `POST /api/ia/horario`.
- **Respuesta exitosa (`200 OK`):** `{ "id": 12 }`.
- **Errores posibles:** `400`, `401`, `403`, `404` (`Evento no encontrado.`).

#### `DELETE /api/ia/horario/<pk>`
- **Rol requerido:** Entrenador (creador o miembro activo del equipo del evento).
- **Parámetros (URL):** `pk` (entero, ID del evento).
- **Respuesta exitosa (`204 No Content`):** Sin cuerpo.
- **Errores posibles:** `401`, `403`, `404` (`Evento no encontrado.`).

#### `GET /api/ia/horario/<pk>/asistencia`
- **Rol requerido:** Entrenador (creador o miembro activo del equipo del evento; no aplica a eventos personales).
- **Parámetros (URL):** `pk` (entero, ID del evento).
- **Respuesta exitosa (`200 OK`):**
```json
{
  "evento": { "id": 12, "titulo": "Entrenamiento de remate", "fecha": "2026-11-22" },
  "deportistas": [
    {
      "id": 14,
      "nombre": "Laura",
      "apellido": "Gómez",
      "fotoUrl": null,
      "posicion": "punta",
      "numeroCamiseta": 7,
      "activo": true,
      "estado": "presente",
      "observacion": "",
      "observacionVisible": false
    }
  ],
  "resumen": { "presente": 1, "tarde": 0, "ausente": 0, "justificado": 0, "sinMarcar": 0 },
  "puedePasarLista": true
}
```
- **Errores posibles:** `400` (`Los eventos personales no llevan asistencia.`), `401`, `403`, `404` (`Evento no encontrado.`).

#### `PUT /api/ia/horario/<pk>/asistencia`
- **Rol requerido:** Entrenador (solo eventos con fecha de hoy o anterior y no cancelados).
- **Parámetros (URL):** `pk` (entero, ID del evento).
- **Parámetros (JSON):** `registros` (lista no vacía, máx. 300): `{ "deportistaId": int, "estado": "presente"|"tarde"|"ausente"|"justificado"|null, "observacion": string|null, "observacionVisible": bool }`.
- **Respuesta exitosa (`200 OK`):** Mismo formato JSON que `GET /api/ia/horario/<pk>/asistencia`.
- **Errores posibles:** `400` (registros inválidos, evento cancelado o futuro), `401`, `403`, `404` (`Evento no encontrado.`).

#### `GET /api/ia/mi-horario`
- **Rol requerido:** Atleta. Lista eventos de sus equipos activos y eventos donde fue citado, incluyendo su propia asistencia y observación (si es visible).
- **Parámetros (Query):** `desde` (`AAAA-MM-DD`, opcional), `hasta` (`AAAA-MM-DD`, opcional).
- **Respuesta exitosa (`200 OK`):**
```json
[
  {
    "id": 12,
    "titulo": "Entrenamiento de remate",
    "tipo": "entrenamiento",
    "estado": "programado",
    "fecha": "2026-11-22",
    "horaInicio": "18:00",
    "horaFin": "20:00",
    "ubicacion": "Coliseo Central",
    "notas": "Trabajo de aproximación y salto.",
    "equipo": { "id": 3, "nombre": "Juvenil Femenino A" },
    "convocados": 0,
    "entrenador": "Carlos Mendoza",
    "miAsistencia": "presente",
    "miObservacion": null
  }
]
```
- **Errores posibles:** `400` (fechas o rango inválido), `401`, `403`.

---

### Partidos (Entrenador y Atleta)

#### `GET /api/ia/partidos`
- **Rol requerido:** Entrenador. Lista partidos registrados en sus equipos activos y resumen acumulado.
- **Parámetros (Query):** `equipo` (entero o `"todos"`, opcional).
- **Respuesta exitosa (`200 OK`):**
```json
{
  "partidos": [
    {
      "id": 5,
      "equipoId": 3,
      "equipo": "Juvenil Femenino A",
      "horarioId": 15,
      "rival": "Club Norte",
      "fecha": "2026-11-18",
      "setsGanados": 3,
      "setsPerdidos": 1,
      "resultado": "victoria",
      "ubicacion": "Coliseo Central",
      "jugadores": 8,
      "puntosEquipo": 64
    }
  ],
  "resumen": {
    "jugados": 1,
    "ganados": 1,
    "perdidos": 0,
    "setsGanados": 3,
    "setsPerdidos": 1,
    "porcentajeVictorias": 100
  }
}
```
- **Errores posibles:** `400` (`Equipo no válido.`), `401`, `403`, `404` (si `equipo` no pertenece al entrenador).

#### `POST /api/ia/partidos`
- **Rol requerido:** Entrenador (miembro activo del equipo). Registra un partido con fecha de hoy o anterior, resultado por sets sin empate y estadísticas por jugador; notifica a los jugadores incluidos.
- **Parámetros (JSON):** `equipoId` (entero, requerido), `horarioId` (entero, opcional; evento de tipo `"partido"` no cancelado), `rival` (string, requerido, máx. 150), `fecha` (`AAAA-MM-DD`, requerido, `<= hoy`), `setsGanados` (entero `0..3`, requerido), `setsPerdidos` (entero `0..3`, requerido, distinto de `setsGanados` y máximo `>= 2`), `ubicacion` (string, opcional, máx. 150), `notas` (string, opcional, máx. 2000), `jugadores` (lista de hasta 40 objetos con `deportistaId`, `saquesExitosos`, `saquesFallidos`, `ataquesExitosos`, `ataquesFallidos`, `bloqueos`, `recepcionesExitosas`, `recepcionesFalladas`, `erroresNoForzados`, `minutosJugados`, `observacion`).
- **Respuesta exitosa (`201 Created`):** `{ "id": 5 }`.
- **Errores posibles:** `400` (validación), `401`, `403`, `404` (equipo, evento o jugadores ajenos), `409` (`Ese evento ya tiene su partido registrado.`).

#### `GET /api/ia/partidos/equipo/<pk>/plantilla`
- **Rol requerido:** Entrenador (miembro activo del equipo). Devuelve jugadores activos del equipo y eventos de tipo `"partido"` sin partido registrado.
- **Parámetros (URL):** `pk` (entero, ID del equipo).
- **Respuesta exitosa (`200 OK`):**
```json
{
  "equipo": { "id": 3, "nombre": "Juvenil Femenino A" },
  "jugadores": [
    {
      "id": 14,
      "nombre": "Laura",
      "apellido": "Gómez",
      "fotoUrl": null,
      "posicion": "punta",
      "numeroCamiseta": 7
    }
  ],
  "eventos": [
    {
      "id": 15,
      "titulo": "Final Liga",
      "fecha": "2026-11-18",
      "ubicacion": "Coliseo Central"
    }
  ]
}
```
- **Errores posibles:** `401`, `403`, `404` (equipo no pertenece al entrenador).

#### `GET /api/ia/partidos/<pk>`
- **Rol requerido:** Entrenador (miembro activo del equipo del partido).
- **Parámetros (URL):** `pk` (entero, ID del partido).
- **Respuesta exitosa (`200 OK`):** Detalle del partido con `notas`, `jugadores` (cifras individuales y efectividades) y `totales`.
- **Errores posibles:** `401`, `403`, `404` (`Partido no encontrado.`).

#### `PUT /api/ia/partidos/<pk>`
- **Rol requerido:** Entrenador (miembro activo del equipo del partido).
- **Parámetros (URL):** `pk` (entero, ID del partido).
- **Parámetros (JSON):** Mismos campos que `POST /api/ia/partidos` (excepto `equipoId`).
- **Respuesta exitosa (`200 OK`):** Mismo formato JSON que `GET /api/ia/partidos/<pk>`.
- **Errores posibles:** `400`, `401`, `403`, `404`, `409`.

#### `DELETE /api/ia/partidos/<pk>`
- **Rol requerido:** Entrenador (miembro activo del equipo del partido). Elimina el partido y en cascada sus estadísticas.
- **Parámetros (URL):** `pk` (entero, ID del partido).
- **Respuesta exitosa (`204 No Content`):** Sin cuerpo.
- **Errores posibles:** `401`, `403`, `404` (`Partido no encontrado.`).

#### `GET /api/ia/mis-partidos`
- **Rol requerido:** Atleta. Lista los partidos donde tiene estadísticas registradas (sus cifras y su observación, sin notas privadas del entrenador) y su acumulado histórico.
- **Parámetros:** Ninguno.
- **Respuesta exitosa (`200 OK`):**
```json
{
  "partidos": [
    {
      "id": 5,
      "equipoId": 3,
      "equipo": "Juvenil Femenino A",
      "horarioId": 15,
      "rival": "Club Norte",
      "fecha": "2026-11-18",
      "setsGanados": 3,
      "setsPerdidos": 1,
      "resultado": "victoria",
      "ubicacion": "Coliseo Central",
      "misCifras": {
        "saquesExitosos": 3,
        "saquesFallidos": 1,
        "ataquesExitosos": 10,
        "ataquesFallidos": 2,
        "bloqueos": 2,
        "recepcionesExitosas": 8,
        "recepcionesFalladas": 1,
        "erroresNoForzados": 2,
        "puntosTotales": 15,
        "minutosJugados": 65,
        "efectividadSaque": 75,
        "efectividadAtaque": 83,
        "efectividadRecepcion": 89
      },
      "miObservacion": "Buen cierre en diagonal."
    }
  ],
  "acumulado": {
    "partidos": 1,
    "puntosTotales": 15
  }
}
```
- **Errores posibles:** `401`, `403`.

---

### Progreso, avisos, rutinas del entrenador, registro de rutinas y niveles

#### Progreso y estadísticas
- **`GET /api/ia/progreso`** — **Rol requerido:** Cualquier usuario autenticado (consulta únicamente su propio progreso). **Query:** `tz` (entero opcional, desfase horario en minutos, ej. `300`). **Respuesta (`200 OK`):** Racha, actividad semanal, análisis, rutinas, logros y actividad reciente. **Errores:** `401`.
- **`GET /api/ia/estadisticas/entrenador`** — **Rol requerido:** Entrenador (`EstadisticasEntrenadorView`). Devuelve métricas agregadas del entrenador y sus deportistas vinculados. **Query:** `dias` (entero opcional, periodo en días), `tz` (entero opcional, desfase horario en minutos), `equipo` (entero opcional o `"todos"`). **Respuesta (`200 OK`):** Objeto JSON con estadísticas del periodo. **Errores:** `400` (`Equipo no válido.`), `401`, `403`.

#### Avisos (campana y notificaciones)
- **`GET /api/ia/avisos`** — **Rol requerido:** Cualquier usuario autenticado (solo sus avisos). **Query:** `soloNoLeidas` (`1`/`true`, opcional), `limite` (entero `1..100`, por defecto `30`), `todas` (`1`/`true`, opcional; incluye todas las notificaciones). **Respuesta (`200 OK`):** `{ "avisos": [...], "noLeidas": 2 }`. **Errores:** `401`.
- **`DELETE /api/ia/avisos`** — **Rol requerido:** Cualquier usuario autenticado. **Query:** `todas` (`1`/`true`, opcional). **Respuesta (`204 No Content`):** Sin cuerpo. **Errores:** `401`.
- **`GET /api/ia/avisos/contador`** — **Rol requerido:** Cualquier usuario autenticado. **Query:** `todas` (`1`/`true`, opcional). **Respuesta (`200 OK`):** `{ "noLeidas": 2 }`. **Errores:** `401`.
- **`POST /api/ia/avisos/leer-todas`** — **Rol requerido:** Cualquier usuario autenticado. **Query:** `todas` (`1`/`true`, opcional). **Respuesta (`200 OK`):** `{ "noLeidas": 0 }`. **Errores:** `401`.
- **`POST /api/ia/avisos/<pk>/leida`** — **Rol requerido:** Cualquier usuario autenticado. **URL:** `pk` (entero). **Query:** `todas` (`1`/`true`, opcional). **Respuesta (`200 OK`):** `{ "noLeidas": 1 }`. **Errores:** `401`, `404` (`Aviso no encontrado.`).
- **`DELETE /api/ia/avisos/<pk>`** — **Rol requerido:** Cualquier usuario autenticado. **URL:** `pk` (entero). **Respuesta (`204 No Content`):** Sin cuerpo. **Errores:** `401`, `404` (`Aviso no encontrado.`).

#### Rutinas del entrenador
- **`GET /api/ia/rutinas/entrenador`** — **Rol requerido:** Entrenador. Lista rutinas asignadas por el entrenador autenticado con el avance de cada atleta (`200 OK`). **Errores:** `401`, `403`.
- **`POST /api/ia/rutinas/entrenador`** — **Rol requerido:** Entrenador. Crea rutinas para uno o varios atletas con vínculo `aceptado`. **JSON:** `atletaIds` (lista de enteros, máx. 100), `nombre` (string, requerido), `tipo` (`"Técnico"` | `"Físico"` | `"Táctico"` | `"Potencia"` | `"Resistencia"` | `"Recuperación"` | `"Precompetencia"`, requerido), `nivel` (`"principiante"` | `"intermedio"` | `"avanzado"` | `"profesional"` | `"todos"`, opcional), `objetivo`, `notas`, `horaInicio` (`HH:MM`), `fechaProgramada` (`AAAA-MM-DD`), `duracionMin` (`5..600`), `intensidad` (`1..10`), `ejercicios` (lista `1..30` con `nombre`, `series`, `repeticiones`). **Respuesta (`201 Created`):** `{ "ids": [10, 11] }`. **Errores:** `400`, `401`, `403`, `404`.
- **`PUT /api/ia/rutinas/entrenador/<pk>`** — **Rol requerido:** Entrenador (solo si el atleta aún no tiene avance). **URL:** `pk` (entero). **JSON:** Mismos campos que `POST` (excepto `atletaIds`). **Respuesta (`200 OK`):** `{ "id": 10 }`. **Errores:** `400`, `401`, `403`, `404`, `409`.
- **`DELETE /api/ia/rutinas/entrenador/<pk>`** — **Rol requerido:** Entrenador (no permite eliminar si ya tiene revisión). **URL:** `pk` (entero). **Respuesta (`204 No Content`):** Sin cuerpo. **Errores:** `401`, `403`, `404`, `409`.

#### Registro de rutinas cumplidas y revisión
- **`GET /api/ia/registro-rutinas`** — **Rol requerido:** Entrenador. Lista rutinas completadas por sus deportistas vinculados y resumen. **Query:** `estado` (`"pendientes"` | `"revisadas"` | `"todas"`, opcional), `atleta` (entero, opcional), `equipo` (entero, opcional), `desde` / `hasta` (`AAAA-MM-DD`, opcionales), `tz` (entero, opcional). **Respuesta (`200 OK`):** `{ "resumen": {...}, "items": [...] }`. **Errores:** `400`, `401`, `403`, `404`.
- **`GET /api/ia/registro-rutinas/<pk>`** — **Rol requerido:** Entrenador. **URL:** `pk` (entero, ID de la rutina). **Query:** `tz` (entero, opcional). **Respuesta (`200 OK`):** Detalle de la rutina, ejercicios con fecha/hora de completado y revisión (`200 OK`). **Errores:** `401`, `403`, `404`.
- **`PUT /api/ia/registro-rutinas/<pk>/revision`** — **Rol requerido:** Entrenador. Registra o actualiza la revisión de una rutina completada. **URL:** `pk` (entero). **JSON:** `calificacion` (`1..5`), `comentario` (string, opcional, visible al atleta), `notaPrivada` (string, opcional, solo entrenador). **Respuesta (`200 OK`):** Mismo formato JSON que `GET /api/ia/registro-rutinas/<pk>`. **Errores:** `400`, `401`, `403`, `404`.

#### Niveles de deportistas
- **`GET /api/ia/niveles/deportistas`** — **Rol requerido:** Entrenador. Lista sus deportistas vinculados con nivel actual, avance y sugerencia de ascenso. **Query:** `equipo` (entero, opcional), `tz` (entero, opcional). **Respuesta (`200 OK`):** Lista JSON. **Errores:** `401`, `403`, `404`.
- **`GET /api/ia/niveles/deportistas/<atleta_id>`** — **Rol requerido:** Entrenador. **URL:** `atleta_id` (entero). **Query:** `tz` (entero, opcional). **Respuesta (`200 OK`):** Avance e historial de cambios de nivel del deportista. **Errores:** `401`, `403`, `404` (`Deportista no encontrado.`).
- **`PUT /api/ia/niveles/deportistas/<atleta_id>`** — **Rol requerido:** Entrenador. Cambia el nivel del deportista (`principiante`, `intermedio`, `avanzado`, `profesional`). **URL:** `atleta_id` (entero). **JSON:** `nivel` (string, requerido), `motivo` (string, obligatorio al bajar de nivel). **Respuesta (`200 OK`):** Mismo formato JSON que `GET /api/ia/niveles/deportistas/<atleta_id>`. **Errores:** `400`, `401`, `403`, `404`.
- **`GET /api/ia/mi-nivel`** — **Rol requerido:** Atleta. **Query:** `tz` (entero, opcional). **Respuesta (`200 OK`):** Nivel propio, historial de cambios y revisiones visibles (sin `notaPrivada`). **Errores:** `401`, `403`.


## Módulo `panel_entrenador` (`/api/panel/...` y `/api/admin/...`)
!!! note "Nota"
    En `panel_entrenador/urls.py` se exponen las rutas del panel de entrenador bajo `/api/panel/...` (`equipos`, `integrantes`, `deportistas`, `horarios`, `plantillas`, `partidos`, `estadisticas`, `analisis`, `dashboard`, `perfil`, `configuracion`), las rutas de autenticación (`/api/auth/login`, `/api/auth/me`, `/api/auth/registro`) y la administración de entrenadores (`/api/admin/entrenadores*`).

### Rutas del panel (`/api/panel/...`)
Todas las rutas `/api/panel/...` requieren rol **Entrenador** (`EsEntrenador`) y restringen los datos a los recursos propiedad del entrenador autenticado.

- **Equipos (`panel_entrenador/equipos`):**
  - `GET /api/panel/equipos`, `POST /api/panel/equipos` — Lista o crea equipos del entrenador (`200 OK` / `201 Created`). Errores: `400`, `401`, `403`.
  - `GET /api/panel/equipos/<pk>`, `PUT /api/panel/equipos/<pk>`, `PATCH /api/panel/equipos/<pk>`, `DELETE /api/panel/equipos/<pk>` — Detalle, edición o eliminación de un equipo propio (`200 OK` / `204 No Content`). Errores: `400`, `401`, `403`, `404`, `409` (si tiene partidos registrados al intentar eliminar).
- **Integrantes (`panel_entrenador/equipos`):**
  - `GET /api/panel/integrantes`, `POST /api/panel/integrantes` — Lista o registra integrantes en equipos propios (`?equipo=`, `?vigentes=`). Errores: `400`, `401`, `403`.
  - `GET /api/panel/integrantes/<pk>`, `PUT /api/panel/integrantes/<pk>`, `PATCH /api/panel/integrantes/<pk>`, `DELETE /api/panel/integrantes/<pk>` — Detalle, edición o baja de integrante (`200 OK` / `204 No Content`). Errores: `400`, `401`, `403`, `404`.
- **Deportistas (`panel_entrenador/equipos`):**
  - `GET /api/panel/deportistas` — Solo lectura; lista atletas de sus equipos (o busca por `?email=<exacto>`). Errores: `401`, `403`.
  - `GET /api/panel/deportistas/<pk>` — Detalle de un deportista visible para el entrenador. Errores: `401`, `403`, `404`.
- **Horarios (`panel_entrenador/horarios`):**
  - `GET /api/panel/horarios`, `POST /api/panel/horarios` — Lista (filtros `?fecha_desde=`, `?fecha_hasta=`, `?equipo=`, `?estado=`) o crea horarios propios (`200 OK` / `201 Created`). Errores: `400`, `401`, `403`.
  - `GET /api/panel/horarios/<pk>`, `PUT /api/panel/horarios/<pk>`, `PATCH /api/panel/horarios/<pk>`, `DELETE /api/panel/horarios/<pk>` — Detalle, edición o eliminación (`200 OK` / `204 No Content`). Errores: `400`, `401`, `403`, `404`.
- **Plantillas (`panel_entrenador/plantillas`):**
  - `GET /api/panel/plantillas`, `POST /api/panel/plantillas` — Lista (`?categoria=`) o crea plantillas de rutina (`200 OK` / `201 Created`). Errores: `400`, `401`, `403`.
  - `GET /api/panel/plantillas/<pk>`, `PUT /api/panel/plantillas/<pk>`, `PATCH /api/panel/plantillas/<pk>`, `DELETE /api/panel/plantillas/<pk>` — Detalle, edición o eliminación (`200 OK` / `204 No Content`). Errores: `400`, `401`, `403`, `404`.
  - `POST /api/panel/plantillas/<pk>/asignar` — Copia la plantilla como rutina personal para `deportista` (`201 Created` con `{"rutina_id": ...}`). Errores: `400`, `401`, `403`, `404`.
- **Partidos (`panel_entrenador/partidos`):**
  - `GET /api/panel/partidos`, `POST /api/panel/partidos` — Lista (`?equipo=`, `?fecha_desde=`, `?fecha_hasta=`) o registra partidos (`200 OK` / `201 Created`). Errores: `400`, `401`, `403`.
  - `GET /api/panel/partidos/<pk>`, `PUT /api/panel/partidos/<pk>`, `PATCH /api/panel/partidos/<pk>`, `DELETE /api/panel/partidos/<pk>` — Detalle, edición o eliminación (`200 OK` / `204 No Content`). Errores: `400`, `401`, `403`, `404`.
- **Estadísticas (`panel_entrenador/estadisticas`):**
  - `GET /api/panel/estadisticas`, `POST /api/panel/estadisticas` — Lista (`?partido=`, `?equipo=`, `?deportista=`, `?fecha_desde=`, `?fecha_hasta=`) o registra estadísticas por jugador (`200 OK` / `201 Created`). Errores: `400`, `401`, `403`.
  - `GET /api/panel/estadisticas/resumen` — Totales y porcentajes acumulados por deportista (`200 OK`). Errores: `400`, `401`, `403`.
  - `GET /api/panel/estadisticas/<pk>`, `PUT /api/panel/estadisticas/<pk>`, `PATCH /api/panel/estadisticas/<pk>`, `DELETE /api/panel/estadisticas/<pk>` — Detalle, edición o eliminación (`200 OK` / `204 No Content`). Errores: `400`, `401`, `403`, `404`.
- **Análisis (`panel_entrenador/analisis`):**
  - `GET /api/panel/analisis` — Solo lectura; lista sesiones de análisis visibles (`?deportista=`, `?tecnica=`, `?revisado=`). Errores: `401`, `403`.
  - `GET /api/panel/analisis/<pk>` — Detalle de una sesión visible (`200 OK`). Errores: `401`, `403`, `404`.
  - `POST /api/panel/analisis/<pk>/revisar` — Marca la sesión como revisada de forma idempotente (`200 OK`). Errores: `401`, `403`, `404`.
- **Dashboard, perfil y configuración:**
  - `GET /api/panel/dashboard` — Resumen del entrenador (equipos, deportistas, análisis pendientes, próximos eventos y últimos partidos) (`200 OK`). Errores: `401`, `403`.
  - `GET /api/panel/perfil`, `PATCH /api/panel/perfil` — Consulta o actualización parcial del perfil propio (`200 OK`). Errores: `400`, `401`, `403`.
  - `GET /api/panel/configuracion`, `PATCH /api/panel/configuracion` — Consulta o actualización parcial de preferencias propias (`200 OK`). Errores: `400`, `401`, `403`.

### Administración de entrenadores (`/api/admin/entrenadores*`)

#### `GET /api/admin/entrenadores`
- **Rol requerido:** Administrador (`rol = admin`).
- **Parámetros:** Ninguno.
- **Respuesta exitosa (`200 OK`):**
```json
[
  {
    "id": 7,
    "nombre": "Carlos",
    "apellido": "Mendoza",
    "email": "carlos.coach@ejemplo.com",
    "rol": "entrenador",
    "foto_url": null,
    "activo": true
  }
]
```
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `admin` o cuenta inactiva).

#### `POST /api/admin/entrenadores`
- **Rol requerido:** Administrador (`rol = admin`). Crea un usuario forzando `rol = "entrenador"`.
- **Parámetros (JSON):** `nombre` (string, requerido, máx. 100), `apellido` (string, requerido, máx. 100), `email` (email, requerido, máx. 150), `password` (string, requerido, máx. 72 bytes UTF-8, validado con validadores de Django).
- **Respuesta exitosa (`201 Created`):**
```json
{
  "mensaje": "Entrenador creado exitosamente.",
  "entrenador": {
    "id": 8,
    "nombre": "Marta",
    "apellido": "Ríos",
    "email": "marta.coach@ejemplo.com",
    "rol": "entrenador",
    "foto_url": null,
    "activo": true
  }
}
```
- **Errores posibles:** `400` (validación de campos o contraseña), `401` (no autenticado), `403` (rol distinto de `admin` o cuenta inactiva), `409` (correo ya registrado).

#### `PATCH /api/admin/entrenadores/<pk>`
- **Rol requerido:** Administrador (`rol = admin`). Alterna el estado `activo` del entrenador (`true`/`false`).
- **Parámetros (URL):** `pk` (entero, ID del entrenador).
- **Respuesta exitosa (`200 OK`):**
```json
{
  "id": 8,
  "nombre": "Marta",
  "apellido": "Ríos",
  "email": "marta.coach@ejemplo.com",
  "rol": "entrenador",
  "foto_url": null,
  "activo": false
}
```
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `admin` o cuenta inactiva), `404` (`Entrenador no encontrado.`).

#### `DELETE /api/admin/entrenadores/<pk>`
- **Rol requerido:** Administrador (`rol = admin`). Elimina definitivamente al entrenador de la tabla `usuarios`.
- **Parámetros (URL):** `pk` (entero, ID del entrenador).
- **Respuesta exitosa (`204 No Content`):** Sin cuerpo.
- **Errores posibles:** `401` (no autenticado), `403` (rol distinto de `admin` o cuenta inactiva), `404` (`Entrenador no encontrado.`), `409` (`No se puede eliminar porque tiene equipos o registros asociados. Desactívalo en su lugar.`).


## Microservicio Biomecánico FastAPI (`VolleyScan_Next/backend`, `:8001`)

### Propósito, consumidor, CORS y diferencia frente a MediaPipe en navegador
- **Qué hace:** Microservicio en FastAPI (`VolleyScan_Next/main.py` y `backend/api/router.py`) dedicado al procesamiento biomecánico en tiempo real en memoria RAM (`SESIONES_BUFFER`). Gestiona la calibración en postura `'T'` (`CALIBRATION_REQUIRED_FRAMES = 45`), el búfer circular temporal (`TemporalPoseBuffer` de 60 frames, `PRE_FRAMES = 20`, `POST_FRAMES = 12`), la detección del instante crítico `t0`, el suavizado/reconstrucción 3D temporal (`Reconstructor3DTemporal`), el pipeline biomecánico (`PipelineBiomecanicoPrincipal`: clasificador Random Forest de gestos, motor físico 3D de salto vertical y coach experto en 4 fases) y el laboratorio de ablación (`LaboratorioAblacionCientifica`). La persistencia oficial y la autenticación residen en Django (`:8000`).
- **Quién lo llama:** Únicamente el **navegador** desde `VolleyScan_Next` (`useAsistenteBackend.js`, `backendBridge.js`, `sesionAnalisis.js`) usando `NEXT_PUBLIC_FASTAPI_URL` (por defecto `http://127.0.0.1:8001`). Ni `volleyscan_flutter` ni `Backend_VolleyScan` (Django) consumen este servicio.
- **CORS (`VolleyScan_Next/main.py` y `backend/core/config.py`):** Configura `CORSMiddleware` únicamente para los orígenes `http://localhost:3000` y `http://127.0.0.1:3000` (`allow_credentials=True`, `allow_methods=["*"]`, `allow_headers=["*"]`).
- **Nota sobre `extraer_usuario_jwt`:** Este helper decodifica el payload Base64 del token Bearer **sin verificar la firma criptográfica**. En consecuencia, `usuario_id` es un dato informativo no autenticado y no debe utilizarse para autorización; si en el futuro el servicio persiste datos por usuario, deberá validar la firma del JWT.
- **Diferencia frente a MediaPipe en el navegador:** En el navegador, `@mediapipe/tasks-vision` (`PoseLandmarker`) procesa el video de la cámara para extraer los 33 landmarks 2D/3D y dibujar el esqueleto en el canvas (y permite operar en modo local si `:8001` no responde). El microservicio FastAPI `:8001` **no** recibe video crudo; recibe los landmarks ya extraídos vía WebSocket para ejecutar el análisis temporal, reconstrucción 3D, clasificación de gestos, cálculo de salto vertical, evaluación en 4 fases y ablación.

### Endpoints (`backend/api/router.py`)

#### `GET /health` y `GET /api/health`
- **Autenticación JWT:** No exige (público).
- **Parámetros:** Ninguno.
- **Respuesta exitosa (`200 OK`):**
```json
{
  "status": "ok",
  "motor": "VolleyScan AI — MediaPipe Strict 8-Angles & 4-Phases Engine",
  "puerto": 8001
}
```

#### `POST /api/entrenamiento/iniciar`
- **Autenticación JWT:** Opcional (`extraer_usuario_jwt`).
  - **Con token:** Decodifica el payload Base64 del JWT (sin verificar firma) para extraer `sub` o `user_id` y lo asigna como `usuario_id` en la respuesta.
  - **Sin token:** No devuelve `401`; usa `datos.usuario_id` si se envía o `"atleta"` por defecto.
  - **Persistencia:** No guarda nada en base de datos a nombre del usuario; solo inicializa el búfer temporal en memoria RAM (`SESIONES_BUFFER`).
- **Parámetros (JSON, cuerpo opcional):** `usuario_id` (string, opcional), `dispositivo` (string, opcional).
- **Respuesta exitosa (`200 OK`):**
```json
{
  "sesion_id": "trn_1732140000000",
  "usuario_id": "14",
  "dispositivo": "VolleyScan Next.js Analisis IA 3D",
  "fecha_inicio": "2026-11-20T22:00:00+00:00",
  "total_gestos": 0
}
```

#### `POST /api/entrenamiento/{sesion_id}/salto`
- **Autenticación JWT:** Opcional (`extraer_usuario_jwt`).
  - **Con token:** Extrae `sub` o `user_id` del payload JWT (sin verificar firma) y lo devuelve en `usuario_id`.
  - **Sin token:** No devuelve `401`; usa `payload.usuario_id` si se envía o `"atleta"` por defecto.
  - **Persistencia:** No guarda nada en base de datos; solo devuelve un acuse de recibo en RAM (`modo: "biomecanica_ram_8001"`). La persistencia oficial en MySQL la realiza Django en `POST /api/ia/analisis/sesiones`.
- **Parámetros (URL):** `sesion_id` (string, por defecto `"activa"`).
- **Parámetros (JSON, cuerpo opcional):** Objeto con métricas del salto/gesto evaluado.
- **Respuesta exitosa (`200 OK`):**
```json
{
  "status": "ok",
  "codigo": 200,
  "sesion_id": "trn_1732140000000",
  "usuario_id": "14",
  "modo": "biomecanica_ram_8001"
}
```

#### `POST /api/sesiones/finalizar`
- **Autenticación JWT:** Opcional (`extraer_usuario_jwt`).
  - **Con token:** Extrae `sub` o `user_id` del payload JWT (sin verificar firma) y lo devuelve en `usuario_id`.
  - **Sin token:** No devuelve `401`; usa `datos_sesion.usuario_id` si se envía o `"atleta"` por defecto.
  - **Persistencia:** No guarda nada en base de datos; únicamente elimina la sesión de `SESIONES_BUFFER` en RAM.
- **Parámetros (JSON, requerido):** Objeto con `sesion_id` (o `id`) y opcionalmente `usuario_id`.
- **Respuesta exitosa (`200 OK`):**
```json
{
  "status": "ok",
  "mensaje": "Búfer biomecánico finalizado en FastAPI (:8001)",
  "usuario_id": "14"
}
```

#### `WS /ws/analizar/{sesion_id}`
- **Autenticación JWT:** Opcional (`extraer_usuario_jwt`, lee cabecera `Authorization: Bearer <token>` o query param `token`, además de `usuario_id` y `modo` en query params).
  - **Con token:** Extrae `sub` o `user_id` del payload JWT (sin verificar firma) y lo etiqueta en `usuario_id` dentro de los eventos `telemetria_frame` y `evaluacion_secuencia_completa` (puede ser sobrescrito si un mensaje entrante envía `payload.usuario_id`).
  - **Sin token:** No rechaza la conexión; usa el query param `usuario_id` si se envía o `"atleta"` por defecto.
  - **Persistencia:** No guarda nada en base de datos a nombre del usuario; mantiene únicamente el `TemporalPoseBuffer` en RAM durante la conexión y lo elimina al desconectar.
- **Parámetros (URL / Query):** `sesion_id` (string, requerido); query opcionales `token`, `usuario_id`, `modo` (`"activo"` omite calibración inicial).
- **Mensajes entrantes (JSON por frame o acción):**
```json
{
  "frame_id": 102,
  "timestamp": 1732140003.4,
  "puntos": { "hombro_der": [0.52, 0.34, -0.1, 0.98] },
  "puntos_mundo": { "hombro_der": [0.18, 0.42, -0.05, 0.98] },
  "gesto_tecnico": "auto"
}
```
  También acepta acciones de control: `{"accion": "saltar_calibracion"}`, `{"saltar_calibracion": true}` o `{"accion": "reiniciar_calibracion"}`.
- **Mensajes salientes (JSON):** Emite eventos `estado_calibracion`, `calibracion_exitosa`, `telemetria_frame` (telemetría en vivo, 8 ángulos, `skeleton_3d`, `fases_en_vivo`), `secuencia_descartada`, `frame_corrupto` o `evaluacion_secuencia_completa`:
```json
{
  "tipo": "evaluacion_secuencia_completa",
  "sesion_id": "trn_1732140000000",
  "usuario_id": "14",
  "salto_index": 1,
  "gesto_tecnico": "remate",
  "score_global": 84.5,
  "salto_vertical_cm": 46.2,
  "angulos": {
    "codoI": 142.0,
    "codoD": 168.5,
    "hombroI": 115.0,
    "hombroD": 148.2,
    "rodillaI": 112.4,
    "rodillaD": 114.0,
    "caderaI": 135.0,
    "caderaD": 136.8
  }
}
```
