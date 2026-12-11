# Backups y recuperación

!!! note "Nota"
    Este es el procedimiento recomendado para respaldar y restaurar la base de datos MySQL (`volleyscan`). **Actualmente no está automatizado** en los repositorios (no existen tareas cron ni scripts programados; en `Backend_VolleyScan/` solo se conserva el esquema oficial `database/volleyscan_schema.sql` y un respaldo manual puntual `respaldo_antes_replay.sql`).

## Respaldo con `mysqldump`
Guardar siempre los archivos **fuera del repositorio** (por ejemplo, en `D:\backups\volleyscan\`) e incluir la fecha en el nombre del archivo para evitar sobrescrituras y no subir datos al control de versiones.

### 1. Respaldo completo (estructura y datos)
Incluye tablas, datos, rutinas y triggers (`trg_ejercicio_antes_de_actualizar`, `trg_ejercicio_despues_de_actualizar`):

```powershell
$fecha = Get-Date -Format "yyyy-MM-dd"
mysqldump -u root -p --routines --triggers --single-transaction volleyscan > "D:\backups\volleyscan\volleyscan_$fecha.sql"
```

### 2. Respaldo solo de estructura (sin datos)
Útil para versionar o replicar el esquema vacío:

```powershell
$fecha = Get-Date -Format "yyyy-MM-dd"
mysqldump -u root -p --no-data --routines --triggers volleyscan > "D:\backups\volleyscan\volleyscan_schema_$fecha.sql"
```

!!! warning "Advertencia"
    Un script SQL exportado con `CREATE DATABASE` / `CREATE SCHEMA` y `DROP TABLE IF EXISTS` (como los generados por defecto por `mysqldump` o `Backend_VolleyScan/database/volleyscan_schema.sql`) **sobrescribe y elimina las tablas existentes y sus datos** al ejecutarse sobre una base de datos activa.

## Restauración
1. Verificar que el servidor MySQL (`8.0`) esté en ejecución y que la ruta del respaldo exista fuera del repositorio.
2. Si la base de datos destino ya contiene datos, generar primero un respaldo de seguridad antes de sobrescribirla.
3. Ejecutar la restauración con el cliente `mysql`:
```powershell
mysql -u root -p volleyscan < "D:\backups\volleyscan\volleyscan_YYYY-MM-DD.sql"
```
4. Verificar que las 19 tablas y los triggers se hayan cargado correctamente:
```powershell
mysql -u root -p -e "USE volleyscan; SHOW TABLES; SHOW TRIGGERS;"
```
