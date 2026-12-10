# Pendientes de documentación (`VolleyScan_Docs`)

## 1. Confirmaciones pendientes en el Manual Técnico (`docs/technical/`)

### Arquitectura y propósito
- **`docs/technical/01-introduccion/proposito.md`:** Confirmar el repositorio y estado del servicio externo de chat con entrenador virtual (`AI_API_URL` en `volleyscan_flutter`).
- **`docs/technical/02-arquitectura/patron-diseno.md`:** Confirmar la razón de la elección de Django REST Framework frente a otras alternativas (el proyecto implementa autenticación propia con `PyJWT` y `bcrypt` y modelos con `managed = False` sobre MySQL).

### Despliegue y configuración
- **`docs/technical/03-despliegue-configuracion/instalacion-local.md`:** Confirmar el despliegue del servicio externo de IA Chat (`AI_API_URL`, puerto `8010`).
- **`docs/technical/03-despliegue-configuracion/variables-entorno.md`:** Confirmar la URL final de `AI_API_URL` en `volleyscan_flutter`.

### APIs e interfaces
- **`docs/technical/04-apis-interfaces/endpoints.md`:**
  - Confirmar si `historial` (`POST /api/analisis/sesiones`) quedará en desuso frente a `analisis` (`POST /api/ia/analisis/sesiones`).
  - Confirmar el código HTTP exacto devuelto por `DELETE /api/usuario/perfil/` (`204 No Content` o `200 OK`).
  - Documentar las rutas restantes de `vinculos/urls.py`: `GET /api/ia/vinculos/deportistas/<atleta_id>/progreso` y `GET /api/ia/estadisticas/entrenador`.

### Mantenimiento, operaciones y ADRs
- **`docs/technical/05-mantenimiento-operaciones/logs-monitoreo.md`:** Revisar el registro de direcciones de correo en `vinculos/correo.py` si se habilita persistencia de logs en disco.
- **`docs/technical/05-mantenimiento-operaciones/adr/0001-base-de-datos.md`:**
  - Confirmar fecha exacta de la decisión.
  - Completar **Alternativas evaluadas** (qué otros motores de base de datos se evaluaron y por qué se descartaron).
  - Completar **Motivo de la decisión** (por qué se eligió MySQL con `managed = False` y triggers en SQL frente a migraciones de Django).
- **`docs/technical/05-mantenimiento-operaciones/adr/0002-historial-ia-django-mysql.md`:**
  - Confirmar fecha exacta de la decisión.
  - Completar **Alternativas evaluadas** (por qué se descartó persistir directamente en Supabase desde FastAPI `:8001` u otra alternativa).
  - Completar **Motivo de la decisión** (por qué se centralizó el historial de IA en Django + MySQL y se retiró la dependencia de Supabase).
  - Confirmar si `historial` (`POST /api/analisis/sesiones`) quedará en desuso frente a `analisis`.

---

## 2. Manual de Usuario (`docs/user-manual/`)
Páginas pendientes de redactar o completar:
- `docs/user-manual/control-de-cambios.md`
- `docs/user-manual/01-primeros-pasos/bienvenida-y-requisitos.md` (navegador compatible)
- `docs/user-manual/01-primeros-pasos/recuperacion-clave.md`
- `docs/user-manual/02-gestion-perfil/datos-personales.md`
- `docs/user-manual/02-gestion-perfil/roles-y-permisos.md`
- `docs/user-manual/03-guias-operativas/analisis-video.md`
- `docs/user-manual/03-guias-operativas/gestion-jugadores.md`
- `docs/user-manual/03-guias-operativas/reportes-y-analitica.md`
- `docs/user-manual/04-preguntas-frecuentes/faq.md`
- `docs/user-manual/05-resolucion-problemas/alertas-y-errores.md`
