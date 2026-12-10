# ADR 0001: Decisión de base de datos

- **Estado:** Aceptada
- **Fecha:** `2026-10-06` (inicio del backend en `Backend_VolleyScan`; esquema SQL consolidado en `2026-11-19`)

## Contexto
`Backend_VolleyScan` requiere persistencia relacional para usuarios (`atleta`, `entrenador`, `admin`), sesiones de análisis biomecánico, repeticiones, errores detectados, rutinas, horarios, partidos, estadísticas, equipos, vínculos e invitaciones. En el repositorio existe el esquema `Backend_VolleyScan/database/volleyscan_schema.sql` sobre MySQL `8.0` (`utf8mb4_unicode_ci`) con 35 tablas (36 tras `000_analisis_columnas.sql`), claves foráneas y triggers (`trg_ejercicio_antes_de_actualizar` y `trg_ejercicio_despues_de_actualizar`). Los modelos de Django en `panel_entrenador/models.py` y `panel_usuario/models.py` están declarados con `managed = False`, conectándose mediante `PyMySQL` (`pymysql.install_as_MySQLdb()` en `volleyscan/settings.py`).

## Alternativas evaluadas
- **SQLite:** Descartado para entorno multiusuario y producción por sus limitaciones de concurrencia en escritura y ausencia de servidor gestionado.
- **PostgreSQL / Supabase (Postgres):** Evaluado inicialmente en prototipos del módulo biomecánico (`VolleyScan_Next/backend/db/database.py`), pero descartado como motor principal para evitar fragmentar el modelo relacional ya diseñado en MySQL Workbench y duplicar bases de datos.
- **Migraciones automáticas de Django (`managed = True`):** Descartado porque el esquema relacional (incluyendo tipos `ENUM`, índices compuestos y triggers en `ejercicios_rutina`) se diseñó y mantuvo directamente en SQL/MySQL Workbench, y múltiples módulos (`analisis`, `autenticacion`, `historial`, `vinculos`) ejecutan consultas SQL directas con `connection.cursor()`.

## Decisión
Utilizar **MySQL 8** (`volleyscan` en local / MySQL gestionado en Aiven en producción, charset `utf8mb4`) como base de datos única de `Backend_VolleyScan`, gestionando la estructura desde `database/volleyscan_schema.sql` y scripts incrementales en `database/migraciones/`, y manteniendo los modelos ORM de Django con `managed = False`.

- **Motivo de la decisión:** Mantener una única fuente de verdad relacional controlada explícitamente en SQL (con integridad referencial, `ENUM`s y triggers nativos de MySQL) que soporta tanto el ORM de Django como consultas SQL directas sin riesgo de que `makemigrations`/`migrate` altere tablas de negocio.

## Consecuencias
- Django no genera ni aplica migraciones (`makemigrations` / `migrate`) sobre las tablas de negocio; cualquier cambio estructural requiere scripts SQL manuales (por ejemplo en `Backend_VolleyScan/database/migraciones/`) y mantener sincronizados `volleyscan_schema.sql` y los modelos/consultas.
- Varios módulos (`analisis`, `autenticacion`, `historial`, `vinculos`) ejecutan SQL directo sobre `connection.cursor()` apoyándose en restricciones e integridad referencial definidas en MySQL.
- La instalación local exige importar previamente `database/volleyscan_schema.sql` antes de levantar el servidor Django.
