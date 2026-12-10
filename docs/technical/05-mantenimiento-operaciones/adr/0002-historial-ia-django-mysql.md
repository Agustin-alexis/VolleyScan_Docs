# ADR 0002: Historial de IA en Django + MySQL frente a Supabase/FastAPI

- **Estado:** Aceptada
- **Fecha:** `2026-10-21` (integración inicial de `historial`; consolidación de `analisis` el `2026-11-05`)

## Contexto
El procesamiento biomecánico en tiempo real se ejecuta en el microservicio FastAPI `VolleyScan_Next/backend` (`volleyscan-fastapi` en Render, `:8001` en local), el cual mantiene búferes temporales en memoria RAM (`SESIONES_BUFFER`) y conserva módulos heredados no montados (`backend/db/database.py` y `backend/api/db_sync.py`) con referencias a Supabase. Al finalizar sesiones desde `VolleyScan_Next` (`src/lib/historial/sesionAnalisis.js`) o desde `volleyscan_flutter` (`lib/services/api_service.dart`), los clientes envían el historial oficial al backend Django `Backend_VolleyScan` mediante `POST /api/ia/analisis/sesiones` (`analisis`), almacenándolo en las tablas MySQL `sesiones_analisis`, `repeticiones_analisis`, `errores_detectados`, `puntos_clave` y `replays_sesion`.

## Alternativas evaluadas
- **Persistir directamente en Supabase desde FastAPI (`:8001`):** Descartado porque obligaba a mantener dos motores de base de datos, duplicar identidades de usuario/autenticación JWT en FastAPI y sincronizar sesiones de IA con los vínculos entrenador–atleta residentes en MySQL.
- **Base de datos independiente para el microservicio de IA:** Descartado por incrementar complejidad operativa, costos de despliegue y latencia al cruzar estadísticas de sesiones con equipos, rutinas y reportes del entrenador.
- **Centralizar la persistencia en Django + MySQL (opción elegida):** Unifica autenticación, autorización por rol/vínculo y persistencia transaccional en una sola base de datos.

## Decisión
Mantener la persistencia oficial del historial de IA en **`Backend_VolleyScan` (Django + MySQL)** en las tablas `sesiones_analisis`, `repeticiones_analisis`, `errores_detectados`, `puntos_clave` y `replays_sesion`, dejando a FastAPI (`volleyscan-fastapi`) exclusivamente como motor de cálculo biomecánico en memoria RAM sin persistencia directa en base de datos.

- **Motivo de la decisión:** Eliminar la dependencia operativa de Supabase, garantizar que toda escritura pase por la autenticación JWT estricta y control de propiedad de Django, y permitir consultas directas entre sesiones de IA, progreso, reportes y vínculos entrenador–atleta dentro de la misma base MySQL.

## Consecuencias
- La autenticación JWT, los vínculos entrenador–atleta (`vinculos/repositorio.py` consulta `sesiones_analisis`) y el historial de IA comparten la misma base de datos MySQL sin sincronización entre dos motores distintos.
- Los módulos `backend/db/database.py` y `backend/api/db_sync.py` en `VolleyScan_Next/backend` no son importados por `main.py` ni por `api/router.py`, y `volleyscan-fastapi` opera sin credenciales de Supabase.
- En `Backend_VolleyScan` coexisten actualmente `analisis` (`/api/ia/analisis/sesiones`, consumido activamente por web y móvil) e `historial` (`/api/analisis/sesiones`, mantenido montado en `volleyscan/urls.py` por compatibilidad y sin consumidores en web ni móvil).
