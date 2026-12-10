# ADR 0002: Historial de IA en Django + MySQL frente a Supabase/FastAPI

- **Estado:** Aceptada (`TODO: confirmar` fecha exacta)
- **Fecha:** `TODO: confirmar`

## Contexto
El procesamiento biomecánico en tiempo real se ejecuta en el microservicio FastAPI `VolleyScan_Next/backend` (`:8001`), el cual mantiene búferes temporales en memoria RAM (`SESIONES_BUFFER`) y conserva módulos heredados no montados (`backend/db/database.py` y `backend/api/db_sync.py`) con referencias a Supabase. Al finalizar o registrar saltos desde `VolleyScan_Next` (`src/lib/historial/sesionAnalisis.js`), el frontend envía el historial oficial al backend Django `Backend_VolleyScan` (`:8000`) mediante `POST /api/ia/analisis/sesiones` (`analisis`) y `POST /api/analisis/sesiones` (`historial`), almacenándolo en las tablas MySQL `sesiones_analisis`, `repeticiones_analisis` y `errores_detectados`.

## Alternativas evaluadas
`TODO: confirmar` — ¿Qué alternativas se evaluaron para guardar el historial de análisis de IA (por ejemplo persistir directamente en Supabase desde FastAPI `:8001`, usar una base de datos independiente para IA o centralizarlo en Django + MySQL) y por qué se descartaron?

## Decisión
Mantener la persistencia oficial del historial de IA en **`Backend_VolleyScan` (Django + MySQL)** en las tablas `sesiones_analisis`, `repeticiones_analisis` y `errores_detectados`, dejando a FastAPI (`:8001`) exclusivamente como motor de cálculo en memoria RAM sin persistencia en base de datos.

- **Motivo de la decisión:** `TODO: confirmar` — ¿Por qué se decidió centralizar el historial de IA en Django + MySQL y retirar la dependencia de Supabase?

## Consecuencias
- La autenticación JWT, los vínculos entrenador–atleta (`vinculos/repositorio.py` consulta `sesiones_analisis`) y el historial de IA comparten la misma base de datos MySQL sin sincronización entre dos motores distintos.
- Los módulos `backend/db/database.py` y `backend/api/db_sync.py` en `VolleyScan_Next/backend` no son importados por `main.py` ni por `api/router.py`, y el servicio `:8001` opera sin credenciales de Supabase.
- En `Backend_VolleyScan` coexisten actualmente los endpoints `analisis` (`/api/ia/analisis/sesiones`) e `historial` (`/api/analisis/sesiones`) escribiendo sobre las mismas tablas (`TODO: confirmar` si `historial` quedará en desuso frente a `analisis`).
