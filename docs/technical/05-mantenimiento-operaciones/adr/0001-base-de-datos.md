# ADR 0001: Decisión de base de datos

- **Estado:** Aceptada (`TODO: confirmar` fecha exacta)
- **Fecha:** `TODO: confirmar`

## Contexto
`Backend_VolleyScan` requiere persistencia relacional para usuarios (`atleta`, `entrenador`, `admin`), sesiones de análisis biomecánico, repeticiones, errores detectados, rutinas, horarios, partidos, estadísticas, equipos, vínculos e invitaciones. En el repositorio existe el esquema `Backend_VolleyScan/database/volleyscan_schema.sql` sobre MySQL `8.0` (`utf8mb4_unicode_ci`) con 19 tablas, claves foráneas y triggers (`trg_ejercicio_antes_de_actualizar` y `trg_ejercicio_despues_de_actualizar`). Los modelos de Django en `panel_entrenador/models.py` y `panel_usuario/models.py` están declarados con `managed = False`, conectándose mediante `PyMySQL` (`pymysql.install_as_MySQLdb()` en `volleyscan/settings.py`).

## Alternativas evaluadas
`TODO: confirmar` — ¿Qué otras bases de datos o motores se evaluaron antes de elegir MySQL (por ejemplo PostgreSQL, SQLite o Supabase/Postgres) y por qué se descartaron?

## Decisión
Utilizar **MySQL** (`volleyscan`, charset `utf8mb4`) como base de datos única de `Backend_VolleyScan`, gestionando la estructura desde `database/volleyscan_schema.sql` y manteniendo los modelos ORM de Django con `managed = False`.

- **Motivo de la decisión:** `TODO: confirmar` — ¿Por qué se decidió usar MySQL con esquema gestionado por SQL (`managed = False`) y triggers en base de datos en lugar de usar migraciones automáticas de Django?

## Consecuencias
- Django no genera ni aplica migraciones (`makemigrations` / `migrate`) sobre las tablas de negocio; cualquier cambio estructural requiere scripts SQL manuales (por ejemplo en `Backend_VolleyScan/database/migraciones/`) y mantener sincronizados `volleyscan_schema.sql` y los modelos/consultas.
- Varios módulos (`analisis`, `autenticacion`, `historial`, `vinculos`) ejecutan SQL directo sobre `connection.cursor()` apoyándose en restricciones e integridad referencial definidas en MySQL.
- La instalación local exige importar previamente `database/volleyscan_schema.sql` antes de levantar el servidor Django.
