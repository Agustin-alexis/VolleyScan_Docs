# Autenticación y seguridad

## Mecanismo
- **Autenticación JWT (`PyJWT`):** Los endpoints protegidos requieren el token de acceso (`access`) en la cabecera HTTP `Authorization: Bearer <token>`.
- **Hashing de contraseñas:** Las contraseñas se almacenan en `usuarios.password_hash` utilizando `bcrypt` (límite de 72 bytes).
- **Control de sesiones por dispositivo:** Cada sesión se vincula en la tabla `dispositivos` mediante el identificador `jti` del token (`token_sesion`), permitiendo listar o cerrar sesiones activas.
- **Control de acceso por roles:** El campo `usuarios.rol` define los permisos (`atleta`, `entrenador`, `admin`).
- **Recuperación de contraseña:** Soporta recuperación y restablecimiento de contraseña mediante token firmado enviado por SMTP.

!!! note "Nota"
    `POST /api/auth/google` existe en el backend pero el inicio de sesión con Google está deshabilitado en la web y en la app móvil.

### Flujo de autenticación JWT y control de sesiones

```mermaid
sequenceDiagram
    participant C as Cliente (Web / Flutter)
    participant B as Backend Django (/api/auth)
    participant DB as MySQL (usuarios, dispositivos)

    C->>B: POST /api/auth/login (email, password)
    B->>DB: Verifica usuario activo y hash bcrypt
    B->>DB: Registra sesión activa en dispositivos (jti)
    B-->>C: 200 OK (access JWT + datos de usuario)
    Note over C: Persistencia: localStorage con Recordarme o sessionStorage / almacenamiento seguro en móvil

    C->>B: GET /api/auth/me (Authorization: Bearer JWT)
    B->>DB: Valida firma JWT, expiración y sesión en dispositivos
    B-->>C: 200 OK (perfil y rol vigentes)

    C->>B: POST /api/usuario/dispositivos/cerrar-otros/
    B->>DB: Invalida jti de otras sesiones del usuario
    B-->>C: 200 OK (solo sesión actual permanece activa)
```

## Códigos de estado
| Código | Significado |
|---|---|
| 200 | OK |
| 201 | Recurso creado (por ejemplo, registro de atleta) |
| 400 | Solicitud incorrecta o error de validación de campos |
| 401 | No autenticado (token ausente, inválido o expirado, o credenciales incorrectas) |
| 403 | Prohibido (cuenta inactiva o rol sin permisos) |
| 404 | Recurso no encontrado |
| 409 | Conflicto (por ejemplo, correo electrónico ya registrado) |
| 413 | Archivo demasiado grande (por ejemplo, foto de perfil superior a 2 MB) |
| 429 | Demasiadas solicitudes (límite de intentos alcanzado) |
| 500 | Error interno del servidor |


## Consideraciones de seguridad y mejoras recomendadas
- **CORS en Django (`Backend_VolleyScan/volleyscan/settings.py:184-202`):** `CORS_ALLOW_ALL_ORIGINS = DEBUG`, por lo que en desarrollo (`DJANGO_DEBUG=1`) permite todos los orígenes y en producción (`DJANGO_DEBUG=0`) exige lista explícita mediante `CORS_ALLOWED_ORIGINS` (su valor por defecto solo incluye `localhost`/`127.0.0.1`, por lo que en Render debe incluir `https://volley-scan-next.vercel.app`, al igual que `CSRF_TRUSTED_ORIGINS`).
- **Almacenamiento de JWT en `localStorage` (`VolleyScan_Next/volleyscan/src/lib/api.js:4,17,22`):** El token de acceso (`vs_token`) se guarda en `localStorage`, lo que lo expone ante posibles vulnerabilidades XSS; en producción se recomienda evaluar cookies `HttpOnly`.
- **Endpoints con `AllowAny`:** Los endpoints de login, registro y recuperación/restablecimiento son públicos por diseño. En `vinculos/views.py:297` existe una vista con `permission_classes = [AllowAny]` que conviene revisar para confirmar si requiere autenticación.
- **JWT opcional en el servicio FastAPI (`VolleyScan_Next/backend/api/router.py`):** Los endpoints `/api/entrenamiento/iniciar`, `/api/entrenamiento/{sesion_id}/salto`, `/api/sesiones/finalizar` y `/ws/analizar/{sesion_id}` decodifican el payload del token Bearer mediante `extraer_usuario_jwt` **sin verificar la firma criptográfica** ni rechazar peticiones sin token (en ausencia de token usan el `usuario_id` enviado o `"atleta"`). Por ello, `usuario_id` es un dato informativo no autenticado y no debe usarse para autorización; si el servicio persiste datos por usuario en el futuro, deberá validar la firma del JWT. La autenticación estricta y la persistencia oficial residen en `Backend_VolleyScan` (Django).
- **CORS en el servicio FastAPI (`VolleyScan_Next/main.py:35-41` y `backend/core/config.py:27-36`):** Configura `CORSMiddleware` con `CORS_ORIGINS` incluyendo `http://localhost:3000`, `http://127.0.0.1:3000` y `https://volley-scan-next.vercel.app`, además de orígenes adicionales vía la variable de entorno `CORS_ORIGINS` (con `allow_credentials=True`, `allow_methods=["*"]` y `allow_headers=["*"]`).
- **Token en query string del WebSocket (`/ws/analizar/{sesion_id}`):** El canal WebSocket acepta el JWT mediante el parámetro de consulta `?token=<JWT>` además de la cabecera `Authorization`. Enviar tokens en la URL puede dejarlos registrados en logs de acceso, proxies o historial de red.


## Patrón de permisos en `vinculos`
En `vinculos/views.py`, las vistas heredan de clases base con control explícito de sesión y rol:
- **`_Base`:** Exige `permission_classes = [IsAuthenticated]`.
- **`_Atleta` / `_Entrenador`:** Heredan de `_Base` y verifican en `actor(request)` el rol real contra la base de datos (`repositorio.rol_de(uid)`), lanzando `PermissionDenied` (`403`) si no coincide.
- **`_Cualquiera`:** Hereda de `_Base` para vistas donde cualquier usuario autenticado puede actuar y la invitación decide el rol.
- **`_Propio`:** Hereda de `_Base`; restringe las operaciones únicamente a los avisos del usuario autenticado (`usuario_id_de(request)`).
- **`_Publica` y `InvitacionEnlaceView`:** Público por diseño (`authentication_classes = []`, `permission_classes = [AllowAny]`) para previsualizar enlaces de invitación en modo solo lectura. Genera tokens de 256 bits (`secrets.token_urlsafe(32)`), los almacena como hash SHA-256, devuelve una respuesta mínima con el correo enmascarado (`emailPista`) y valida el vencimiento (`vence_en`).

## Análisis de permisos por módulo
!!! note "Nota"
    `ProgresoView` (`vinculos/views.py:322`) no acepta `usuario_id` por parámetro: cualquier usuario autenticado puede consultarlo, pero únicamente accede a su propio progreso (`usuario_id_de(request)`).

| Módulo | `permission_classes` efectivo | Verificación de rol | Vistas que aceptan cualquier token válido sin exigir rol | Verifica propiedad |
|---|---|---|---|---|
| `autenticacion` | `AllowAny` en `RecuperarView` y `RestablecerView` | No aplica (endpoints públicos de recuperación) | Ninguna (son públicos por diseño) | No aplica (sin `<pk>`) |
| `analisis` | `IsAuthenticated` (`_Base`) | No verifica rol (solo `usuario_id_de(request)` en `usuarios`) | `SesionesView`, `SesionDetalleView`, `EstadisticasView` (`analisis/views.py:54-99`) | Sí (`WHERE id = %s AND usuario_id = %s` en `analisis/repositorio.py:262,396`) |
| `historial` | `IsAuthenticated` | No verifica rol (usa `request.user.id`) | `SesionAnalisisView` (`historial/views.py:80-81`) | Sí (solo `POST`, asigna `request.user.id` y valida dueño en `cliente_uuid`) |
| `panel_usuario` | `EsAtleta` en sub-módulos; `IsAuthenticated` por defecto en `dispositivos.py` y `MeView` | `EsAtleta` (`panel_usuario/auth.py:3`) | `DispositivosView`, `DispositivoDetalleView`, `CerrarOtrosView`, `CerrarActualView` (intencional para sesiones propias) | Sí en recursos propios (`usuario=request.user` / `usuario_id`); `ContenidoDetalleView` (`panel_usuario/contenido/views.py:35`) filtra solo por `pk, activo=True` (catálogo global) |
| `panel_entrenador` | `EsEntrenador` (`BaseEntrenador`); `EsAdministrador` (`admin_entrenadores.py`); `IsAuthenticated` (`MeView`); `AllowAny` (`LoginView`, `RegistroView`) | `EsEntrenador` (`panel_entrenador/auth.py:213`) y `EsAdministrador` (`admin_entrenadores.py:22`) | `MeView` (`panel_entrenador/login.py:61`, intencional) | Sí (`BaseEntrenador.get_queryset` en `panel_entrenador/comun.py:52-53` filtra por `entrenador_id`); `AdminEntrenadorDetalleView` (`admin_entrenadores.py:102`) filtra por `id` bajo permiso `EsAdministrador` |
| `vinculos` | `IsAuthenticated` (`_Base`), `AllowAny` (`_Publica`) | `self.actor(request)` en `_Atleta` y `_Entrenador` | `ProgresoView` (`vinculos/views.py:322`, cualquier usuario autenticado, solo su propio progreso) | Sí (filtra por `entrenador_id`, `usuario_id` o vínculo `aceptado` en `vinculos_entrenador`) |
