# Pendientes de documentación (`VolleyScan_Docs`)

Estado general: **Manual Técnico y Manual de Usuario completos** (sin pendientes abiertos).

## 1. Manual Técnico (`docs/technical/`) — Completo

- [x] **`docs/technical/01-introduccion/proposito.md`:** Documentado `volleyscan-chat-ia` (`chat_bot/VolleyIA/ia-fastapi`, FastAPI + Google Gemini API) como microservicio propio integrado en web y móvil.
- [x] **`docs/technical/02-arquitectura/diagrama-componentes.md`:** Actualizado con `volleyscan-chat-ia` y `volleyscan-fastapi` desplegados en Render, `volley-scan-next` en Vercel y MySQL 8 en Aiven.
- [x] **`docs/technical/02-arquitectura/patron-diseno.md`:** Documentada la justificación técnica de Django REST Framework sobre MySQL (`managed = False`) con JWT (`PyJWT` + `bcrypt`).
- [x] **`docs/technical/03-despliegue-configuracion/instalacion-local.md`:** Agregados estructura del proyecto, pasos locales de `volleyscan-chat-ia` (`:8010`), rutas `C:\volleyscan\`, `CHAT_API_URL` en Flutter y publicación de `VolleyScan_Docs` en GitHub Pages.
- [x] **`docs/technical/03-despliegue-configuracion/variables-entorno.md`:** Documentadas las variables reales de `volleyscan-chat-ia`, `NEXT_PUBLIC_CHAT_API_URL` en web y `CHAT_API_URL` en Flutter.
- [x] **`docs/technical/03-despliegue-configuracion/despliegue-produccion.md`:** Documentado el despliegue real en Render, Vercel y Aiven sin Docker.
- [x] **`docs/technical/04-apis-interfaces/autenticacion-seguridad.md`:** Actualizada la configuración real de CORS en Django y FastAPI, y nota de Google Login deshabilitado.
- [x] **`docs/technical/04-apis-interfaces/endpoints.md`:** Aclarada la coexistencia de `historial` vs. `analisis`, confirmado `204 No Content` en `DELETE /api/usuario/perfil/` y documentadas `GET /api/ia/vinculos/deportistas/<atleta_id>/progreso` y `GET /api/ia/estadisticas/entrenador`.
- [x] **`docs/technical/05-mantenimiento-operaciones/logs-monitoreo.md`:** Documentado el comportamiento real de `vinculos/correo.py` (`log.exception` en `enviar_invitacion`).
- [x] **`docs/technical/05-mantenimiento-operaciones/adr/0001-base-de-datos.md`:** Completadas fecha, alternativas evaluadas y motivo de decisión.
- [x] **`docs/technical/05-mantenimiento-operaciones/adr/0002-historial-ia-django-mysql.md`:** Completadas fecha, alternativas evaluadas, motivo de decisión y estado de `historial` frente a `analisis`.

---

## 2. Manual de Usuario (`docs/user-manual/`) — Completo

Todas las páginas redactadas e integradas en el `nav` de `mkdocs.yml`:

- [x] `docs/user-manual/control-de-cambios.md`
- [x] `docs/user-manual/01-primeros-pasos/bienvenida-y-requisitos.md`
- [x] `docs/user-manual/01-primeros-pasos/inicio-sesion.md`
- [x] `docs/user-manual/01-primeros-pasos/recuperacion-clave.md`
- [x] `docs/user-manual/02-gestion-perfil/datos-personales.md`
- [x] `docs/user-manual/02-gestion-perfil/roles-y-permisos.md`
- [x] `docs/user-manual/03-guias-operativas/analisis-video.md`
- [x] `docs/user-manual/03-guias-operativas/gestion-jugadores.md`
- [x] `docs/user-manual/03-guias-operativas/reportes-y-analitica.md`
- [x] `docs/user-manual/04-preguntas-frecuentes/faq.md`
- [x] `docs/user-manual/05-resolucion-problemas/alertas-y-errores.md`
