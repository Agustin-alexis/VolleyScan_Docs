# Trazabilidad de cambios

## Matriz de Trazabilidad de Cambios (ISO/IEC/IEEE 14764)

Vinculación entre las entregas recientes de producción, los componentes técnicos afectados, el tipo de mantenimiento según **ISO/IEC/IEEE 14764** y los documentos actualizados en `VolleyScan_Docs`:

| Entrega / Hito | Fecha | Tipo de mantenimiento (ISO 14764) | Componentes / Repositorios afectados | Documentos actualizados |
|---|---|---|---|---|
| **Despliegue en producción sin Docker** (Render, Vercel y Aiven MySQL) | `2026-12-10` | Adaptativo | `Backend_VolleyScan` (`volleyscan-backend`), `VolleyScan_Next` (`volley-scan-next`, `volleyscan-fastapi`), `chat_bot` (`volleyscan-chat-ia`), MySQL Aiven | `despliegue-produccion.md`, `instalacion-local.md`, `diagrama-componentes.md`, `mkdocs.yml` |
| **Integración del microservicio Chat IA** (`volleyscan-chat-ia` con Gemini) | `2026-12-10` | Adaptativo | `chat_bot/VolleyIA/ia-fastapi`, `VolleyScan_Next/volleyscan`, `volleyscan_flutter` | `proposito.md`, `diagrama-componentes.md`, `instalacion-local.md`, `variables-entorno.md`, `despliegue-produccion.md`, `glosario.md` |
| **Desactivación de Google OAuth y retiro de menciones de Firebase** | `2026-12-10` | Preventivo / Perfectivo | `VolleyScan_Next/volleyscan`, `volleyscan_flutter`, `Backend_VolleyScan` (nota de endpoint deshabilitado) | `diagrama-componentes.md`, `variables-entorno.md`, `despliegue-produccion.md`, `requisitos-previos.md`, `autenticacion-seguridad.md`, `endpoints.md` |
| **Limpieza de scripts de prueba y seguridad de ejecución local** | `2026-12-10` | Preventivo | `Backend_VolleyScan/scripts/pruebas_api/` (eliminación de scripts con credenciales y `package.json` residual; protección `PERMITIR_REMOTO`) | `scripts/pruebas_api/README.md`, `trazabilidad.md` |
| **Auditoría y cierre documental Docs-as-Code** (Manual Técnico, ADRs y Manual de Usuario completo) | `2026-12-10` | Perfectivo | `VolleyScan_Docs` (GitHub Pages vía `.github/workflows/deploy-docs.yml`) | `technical/index.md`, `user-manual/index.md`, 11 páginas de `user-manual/`, `autenticacion-seguridad.md`, `endpoints.md`, `logs-monitoreo.md`, `patron-diseno.md`, `adr/0001`, `adr/0002`, `mkdocs.yml`, `PENDIENTES.md` |

---

## Histórico de commits relevantes en los repositorios

Registro de commits observados durante el desarrollo de los repositorios (`Backend_VolleyScan`, `VolleyScan_Next`, `volleyscan_flutter` y `VolleyScan_Docs`):

| Commit | Componente modificado | Tipo de mantenimiento | Fecha |
|---|---|---|---|
| `VolleyScan_Docs` `9fca5b4` | Documentación técnica y manuales (`se sube trabajo adelantado de Docs`) | Perfectivo | `2026-11-20` |
| `VolleyScan_Next` `9c47c08` | Frontend web (`se elimina archivo vacio`) | Perfectivo | `2026-11-20` |
| `Backend_VolleyScan` `75e86ac` | Base de datos MySQL (`Agrega script de estructura de la base de datos`) | Preventivo | `2026-11-19` |
| `Backend_VolleyScan` `ed9e872` | Módulo `vinculos` (`actualiza asistencia`) | Adaptativo | `2026-11-19` |
| `Backend_VolleyScan` `3132375` | Módulo `vinculos` (`cambios en el componente de horario para ambos perfiles`) | Adaptativo | `2026-11-19` |
| `Backend_VolleyScan` `56d6f0a` | Enrutamiento API (`cambios en las rutas`) | Adaptativo | `2026-11-19` |
| `Backend_VolleyScan` `80b522a` | Autenticación Google OAuth (`cambios en la configuracion del proyecto, para iniciar con google`) | Adaptativo | `2026-11-19` |
| `VolleyScan_Next` `e82f0cc` | Paneles web (`cambios en el componente horario en ambos paneles`) | Adaptativo | `2026-11-19` |
| `VolleyScan_Docs` `f28b214` | Repositorio de documentación (`Initial commit`) | Preventivo | `2026-11-19` |
| `Backend_VolleyScan` `743235f` | Backend Django (`se suben arreglos en backend`) | Correctivo | `2026-11-18` |
| `VolleyScan_Next` `e9090c0` | Módulo de análisis IA (`cambios en analisis`) | Adaptativo | `2026-11-18` |
| `VolleyScan_Next` `112dcfb` | Autenticación web (`recuperacion de contraseña`) | Adaptativo | `2026-11-18` |
| `volleyscan_flutter` `72194be` | Móvil Flutter (`conectar GestionScreen con /ia/vinculos/* y eliminar duplicados`) | Adaptativo | `2026-11-18` |
| `volleyscan_flutter` `9f471cd` | Móvil Flutter (`conectar PerfilScreen con GET y PATCH /api/panel/perfil`) | Adaptativo | `2026-11-18` |
| `VolleyScan_Next` `4b4cc5a` | Registro de usuarios web (`se arreglan errores en registro`) | Correctivo | `2026-11-17` |
