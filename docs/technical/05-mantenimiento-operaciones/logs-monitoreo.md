# Logs y monitoreo

## Configuración real de logging en `Backend_VolleyScan`
En `Backend_VolleyScan/volleyscan/settings.py` **no** existe un diccionario `LOGGING` configurado, por lo que Django utiliza su configuración predeterminada (`django.utils.log.DEFAULT_LOGGING`), enviando los mensajes a la salida estándar/error de la consola según el valor de `DJANGO_DEBUG` y sin archivos rotativos en disco.

En el código fuente existen loggers declarados por módulo mediante `logging.getLogger(__name__)`:

| Archivo | Nivel utilizado | Qué registra |
|---|---|---|
| `analisis/mapeo.py` | `WARNING` | Avisa cuando el campo `replay` recibido no es un objeto JSON, contiene JSON inválido o supera `MAX_BYTES_REPLAY`. |
| `autenticacion/recuperacion.py` | `EXCEPTION` | Traza de error cuando falla el envío del correo de recuperación de contraseña. |
| `historial/views.py` | `EXCEPTION` | Traza de error ante un `IntegrityError` inesperado al guardar una sesión de análisis. |
| `vinculos/avisos.py` | `EXCEPTION` | Traza de error cuando falla la inserción de una notificación en `notificaciones` para un `usuario_id`. |
| `vinculos/correo.py` | `EXCEPTION` | En `enviar_invitacion` captura cualquier `Exception` al enviar por SMTP (retorna `False` sin interrumpir el flujo) y registra la traza con `log.exception("No se pudo enviar la invitación a %s", destino)`. Al incluir la dirección de correo en el mensaje, conviene enmascararla si se habilita persistencia de logs en disco. |

!!! note "Nota"
    Los ejemplos y registros de logs nunca deben incluir contraseñas, tokens JWT, claves secretas (`DJANGO_SECRET_KEY`, `DB_PASSWORD`) ni datos personales sensibles.

### Ejemplo de salida actual en consola (sin datos sensibles)
```text
WARNING analisis.mapeo replay ignorado: supera MAX_BYTES_REPLAY (524288 bytes)
ERROR historial.views Integridad inesperada al guardar una sesión de análisis
```

### Propuesta mínima de `LOGGING` para `Backend_VolleyScan/volleyscan/settings.py`
Si se requiere persistencia de logs en archivo con rotación:

```python
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "estandar": {
            "format": "[{asctime}] {levelname} {name}: {message}",
            "style": "{",
        },
    },
    "handlers": {
        "consola": {
            "class": "logging.StreamHandler",
            "formatter": "estandar",
        },
        "archivo": {
            "class": "logging.handlers.RotatingFileHandler",
            "filename": BASE_DIR / "logs" / "volleyscan.log",
            "maxBytes": 5 * 1024 * 1024,
            "backupCount": 3,
            "formatter": "estandar",
        },
    },
    "root": {
        "handlers": ["consola", "archivo"],
        "level": "INFO",
    },
}
```

## Monitoreo de salud del microservicio FastAPI (`VolleyScan_Next/backend`, `:8001`)
El microservicio biomecánico expone un endpoint público de verificación de salud en `backend/api/router.py`:

- **Endpoint:** `GET /api/health` (también disponible en `GET /health`)
- **Respuesta esperada (`200 OK`):**
```json
{
  "status": "ok",
  "motor": "VolleyScan AI — MediaPipe Strict 8-Angles & 4-Phases Engine",
  "puerto": 8001
}
```
- **Chequeo desde PowerShell:**
```powershell
Invoke-RestMethod -Uri http://127.0.0.1:8001/api/health
```
