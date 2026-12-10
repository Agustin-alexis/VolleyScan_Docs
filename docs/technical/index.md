# Manual Técnico de VolleyScan

Documentación de ingeniería estructurada bajo el enfoque **Docs-as-Code** y alineada con **ISO/IEC/IEEE 14764** (mantenimiento de software) e **ISO/IEC/IEEE 26514** (documentación técnica).

---

## Capas del Manual Técnico

### 1. Introducción
- [Propósito y alcance](01-introduccion/proposito.md): problema de negocio, alcance funcional y límites del sistema.
- [Glosario, acrónimos y convenciones de código](01-introduccion/glosario.md): matriz de acrónimos, términos de dominio y estándares por lenguaje.

### 2. Arquitectura y datos
- [Patrón de diseño](02-arquitectura/patron-diseno.md): arquitectura cliente-servidor REST desacoplada y justificación del stack.
- [Diagrama de componentes](02-arquitectura/diagrama-componentes.md): topología de producción entre Vercel, Render, Aiven y Google Gemini API.
- [Modelo de datos (DER)](02-arquitectura/modelo-datos-der.md): diagrama entidad-relación, diccionario de datos estandarizado y triggers SQL.

### 3. Despliegue y configuración
- [Requisitos previos](03-despliegue-configuracion/requisitos-previos.md): versiones de runtimes y dependencias por servicio.
- [Variables de entorno](03-despliegue-configuracion/variables-entorno.md): catálogo completo de variables locales y por servicio.
- [Instalación local](03-despliegue-configuracion/instalacion-local.md): estructura del proyecto, ramas de trabajo y puesta en marcha local.
- [Despliegue en producción](03-despliegue-configuracion/despliegue-produccion.md): configuración real en Render, Vercel y Aiven, orden de despliegue e importación de base de datos.

### 4. APIs e interfaces
- [Autenticación y seguridad](04-apis-interfaces/autenticacion-seguridad.md): JWT, permisos por módulo, CORS y controles de seguridad.
- [Endpoints](04-apis-interfaces/endpoints.md): contrato de rutas REST de Django y endpoints REST/WebSocket del motor biomecánico.

### 5. Mantenimiento, operaciones y ADRs
- [Logs y monitoreo](05-mantenimiento-operaciones/logs-monitoreo.md): logging real por módulo y endpoints de salud.
- [Backups y recuperación](05-mantenimiento-operaciones/backups-recuperacion.md): procedimiento de respaldo y restauración de MySQL.
- [Trazabilidad de cambios](05-mantenimiento-operaciones/trazabilidad.md): matriz de trazabilidad ISO 14764 e histórico de commits.
- [ADR 0001 — Base de datos](05-mantenimiento-operaciones/adr/0001-base-de-datos.md): elección de MySQL 8 con `managed = False`.
- [ADR 0002 — Historial de IA en Django + MySQL](05-mantenimiento-operaciones/adr/0002-historial-ia-django-mysql.md): centralización de persistencia frente a Supabase.
