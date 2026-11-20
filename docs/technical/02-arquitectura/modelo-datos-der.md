# Modelo de datos (DER)

## Modelo Entidad-Relación (conceptual)

```mermaid
erDiagram
    usuarios ||--o| configuracion : "tiene"
    usuarios ||--o{ notificaciones : "recibe"
    usuarios ||--o{ progreso : "registra"
    usuarios ||--o{ dispositivos : "usa"
    usuarios ||--o{ rutinas : "tiene"
    usuarios ||--o{ equipo_deportista : "pertenece"
    usuarios ||--o{ estadisticas_jugador : "registra"
    usuarios ||--o{ horarios : "participa"
    usuarios ||--o{ sesiones_analisis : "realiza (en desarrollo)"

    equipos ||--o{ equipo_deportista : "contiene"
    equipos ||--o{ horarios : "programa"
    equipos ||--o{ partidos : "juega"

    horarios ||--o{ partidos : "asocia"
    partidos ||--o{ estadisticas_jugador : "genera"

    rutinas_plantillas ||--o{ plantilla_ejercicios : "contiene"
    rutinas ||--o{ ejercicios_rutina : "contiene"

    sesiones_analisis ||--o{ errores_detectados : "detecta (en desarrollo)"
    sesiones_analisis ||--o{ puntos_clave : "evalua (en desarrollo)"
    sesiones_analisis ||--o{ repeticiones_analisis : "registra (en desarrollo)"
```

## Modelo relacional (físico)
Todos los modelos de Django en `Backend_VolleyScan` (`panel_entrenador/models.py` y `panel_usuario/models.py`) están definidos con `managed = False` sobre tablas ya existentes en MySQL. Las restricciones `ON DELETE` las gestiona MySQL directamente (`on_delete=DO_NOTHING`, `db_constraint=False` en Django).

## Diccionario de datos
| Tabla | Campo | Tipo | Llave | Descripción |
|---|---|---|---|---|
| `usuarios` | `id` | `AutoField` | PK | Identificador único del usuario |
| `usuarios` | `nombre` | `CharField(100)` | | Nombre del usuario |
| `usuarios` | `apellido` | `CharField(100)` | | Apellido del usuario |
| `usuarios` | `email` | `CharField(150)` | | Correo electrónico |
| `usuarios` | `password_hash` | `CharField(255)` | | Hash de la contraseña |
| `usuarios` | `rol` | `CharField(20)` | | Rol (`atleta`, `entrenador`, `admin`) |
| `usuarios` | `nivel` | `CharField(20)` | | Nivel (`principiante`, `intermedio`, `avanzado`, `profesional`) |
| `usuarios` | `posicion` | `CharField(20)` | | Posición (`opuesto`, `armador`, `central`, `punta`, `libero`) |
| `usuarios` | `peso` | `DecimalField(5,2)` | | Peso del usuario |
| `usuarios` | `estatura` | `DecimalField(4,2)` | | Estatura del usuario |
| `usuarios` | `fecha_nac` | `DateField` | | Fecha de nacimiento |
| `usuarios` | `foto_url` | `CharField(500)` | | Ruta o URL de la foto de perfil |
| `usuarios` | `activo` | `BooleanField` | | Estado activo de la cuenta |
| `usuarios` | `creado_en` | `DateTimeField` | | Fecha de creación |
| `usuarios` | `actualizado_en` | `DateTimeField` | | Fecha de última actualización |
| `configuracion` | `id` | `AutoField` | PK | Identificador de configuración |
| `configuracion` | `usuario_id` | `IntegerField` | FK (único) | Referencia a `usuarios.id` |
| `configuracion` | `unidad_medida` | `CharField(10)` | | `metric` o `imperial` |
| `configuracion` | `idioma` | `CharField(2)` | | `es`, `en` o `pt` |
| `configuracion` | `tema` | `CharField(10)` | | `dark`, `light` o `auto` |
| `configuracion` | `calidad_video` | `CharField(10)` | | `baja`, `media`, `alta` o `auto` |
| `configuracion` | `guardar_videos` | `BooleanField` | | Indica si se guardan videos |
| `configuracion` | `notif_sesion` | `BooleanField` | | Notificaciones de sesión |
| `configuracion` | `notif_analisis` | `BooleanField` | | Notificaciones de análisis |
| `configuracion` | `notif_contenido` | `BooleanField` | | Notificaciones de contenido |
| `configuracion` | `compartir_progreso` | `BooleanField` | | Permitir compartir progreso |
| `configuracion` | `permitir_comentarios` | `BooleanField` | | Permitir comentarios |
| `configuracion` | `visibilidad_analisis` | `CharField(12)` | | `solo`, `entrenador`, `equipo` o `todos` |
| `equipos` | `id` | `AutoField` | PK | Identificador del equipo |
| `equipos` | `entrenador_id` | `IntegerField` | FK | ID del entrenador propietario |
| `equipos` | `nombre` | `CharField(100)` | | Nombre del equipo |
| `equipos` | `categoria` | `CharField(50)` | | Categoría del equipo |
| `equipos` | `temporada` | `CharField(20)` | | Temporada |
| `equipos` | `activo` | `BooleanField` | | Estado activo |
| `equipos` | `created_at` | `DateTimeField` | | Fecha de creación |
| `equipos` | `updated_at` | `DateTimeField` | | Fecha de actualización |
| `equipo_deportista` | `id` | `AutoField` | PK | Identificador de membresía |
| `equipo_deportista` | `equipo_id` | `ForeignKey` | FK | Referencia a `equipos.id` |
| `equipo_deportista` | `deportista_id` | `ForeignKey` | FK | Referencia a `usuarios.id` |
| `equipo_deportista` | `fecha_inicio` | `DateField` | | Fecha de ingreso al equipo |
| `equipo_deportista` | `fecha_fin` | `DateField` | | Fecha de salida del equipo |
| `equipo_deportista` | `posicion` | `CharField(50)` | | Posición en el equipo |
| `equipo_deportista` | `numero_camiseta` | `PositiveSmallIntegerField` | | Número de camiseta |
| `horarios` | `id` | `BigAutoField` | PK | Identificador del horario/evento |
| `horarios` | `entrenador_id` | `IntegerField` | FK | ID del entrenador |
| `horarios` | `equipo_id` | `ForeignKey` | FK | Referencia opcional a `equipos.id` |
| `horarios` | `deportista_id` | `ForeignKey` | FK | Referencia opcional a `usuarios.id` |
| `horarios` | `titulo` | `CharField(150)` | | Título del evento |
| `horarios` | `tipo_evento` | `CharField(20)` | | `entrenamiento`, `partido`, `evaluacion`, `reunion`, `otro` |
| `horarios` | `fecha` | `DateField` | | Fecha del evento |
| `horarios` | `hora_inicio` | `TimeField` | | Hora de inicio |
| `horarios` | `hora_fin` | `TimeField` | | Hora de fin |
| `horarios` | `ubicacion` | `CharField(150)` | | Ubicación |
| `horarios` | `estado` | `CharField(20)` | | `programado`, `en_curso`, `completado`, `cancelado` |
| `horarios` | `notas` | `TextField` | | Notas adicionales |
| `horarios` | `created_at` | `DateTimeField` | | Fecha de creación |
| `horarios` | `updated_at` | `DateTimeField` | | Fecha de actualización |
| `rutinas_plantillas` | `id` | `AutoField` | PK | Identificador de la plantilla |
| `rutinas_plantillas` | `entrenador_id` | `IntegerField` | FK | ID del entrenador |
| `rutinas_plantillas` | `nombre` | `CharField(150)` | | Nombre de la plantilla |
| `rutinas_plantillas` | `descripcion` | `TextField` | | Descripción |
| `rutinas_plantillas` | `categoria` | `CharField(20)` | | `fuerza`, `tecnica`, `resistencia`, `velocidad`, `flexibilidad`, `tactica` |
| `rutinas_plantillas` | `nivel` | `CharField(20)` | | `principiante`, `intermedio`, `avanzado` |
| `rutinas_plantillas` | `duracion_minutos` | `PositiveSmallIntegerField` | | Duración estimada en minutos |
| `rutinas_plantillas` | `created_at` | `DateTimeField` | | Fecha de creación |
| `rutinas_plantillas` | `updated_at` | `DateTimeField` | | Fecha de actualización |
| `plantilla_ejercicios` | `id` | `AutoField` | PK | Identificador del ejercicio de plantilla |
| `plantilla_ejercicios` | `rutina_plantilla_id` | `ForeignKey` | FK | Referencia a `rutinas_plantillas.id` |
| `plantilla_ejercicios` | `nombre_ejercicio` | `CharField(150)` | | Nombre del ejercicio |
| `plantilla_ejercicios` | `series` | `PositiveSmallIntegerField` | | Número de series |
| `plantilla_ejercicios` | `repeticiones` | `CharField(30)` | | Repeticiones |
| `plantilla_ejercicios` | `descanso_segundos` | `PositiveSmallIntegerField` | | Descanso en segundos |
| `plantilla_ejercicios` | `orden` | `PositiveSmallIntegerField` | | Orden del ejercicio |
| `plantilla_ejercicios` | `notas` | `CharField(255)` | | Notas |
| `rutinas` | `id` | `AutoField` | PK | Identificador de la rutina asignada |
| `rutinas` | `usuario_id` | `ForeignKey` | FK | Referencia a `usuarios.id` |
| `rutinas` | `entrenador_id` | `IntegerField` | FK | ID del entrenador |
| `rutinas` | `plantilla_id` | `IntegerField` | FK | ID de la plantilla origen |
| `rutinas` | `nombre` | `CharField(150)` | | Nombre de la rutina |
| `rutinas` | `descripcion` | `TextField` | | Descripción |
| `rutinas` | `nivel` | `CharField(20)` | | `principiante`, `intermedio`, `avanzado` |
| `rutinas` | `objetivo` | `CharField(255)` | | Objetivo de la rutina |
| `rutinas` | `generada_por_ia` | `BooleanField` | | Indica si fue generada por IA |
| `rutinas` | `activa` | `BooleanField` | | Estado activo |
| `rutinas` | `creado_en` | `DateTimeField` | | Fecha de creación |
| `ejercicios_rutina` | `id` | `AutoField` | PK | Identificador del ejercicio en rutina |
| `ejercicios_rutina` | `rutina_id` | `ForeignKey` | FK | Referencia a `rutinas.id` |
| `ejercicios_rutina` | `nombre` | `CharField(150)` | | Nombre del ejercicio |
| `ejercicios_rutina` | `series` | `PositiveSmallIntegerField` | | Número de series |
| `ejercicios_rutina` | `repeticiones` | `PositiveSmallIntegerField` | | Número de repeticiones |
| `ejercicios_rutina` | `orden` | `PositiveSmallIntegerField` | | Orden del ejercicio |
| `ejercicios_rutina` | `completado` | `BooleanField` | | Indica si fue completado |
| `partidos` | `id` | `AutoField` | PK | Identificador del partido |
| `partidos` | `entrenador_id` | `IntegerField` | FK | ID del entrenador |
| `partidos` | `equipo_id` | `ForeignKey` | FK | Referencia a `equipos.id` |
| `partidos` | `horario_id` | `ForeignKey` | FK | Referencia opcional a `horarios.id` |
| `partidos` | `rival` | `CharField(150)` | | Nombre del rival |
| `partidos` | `fecha` | `DateField` | | Fecha del partido |
| `partidos` | `sets_ganados` | `PositiveSmallIntegerField` | | Sets ganados |
| `partidos` | `sets_perdidos` | `PositiveSmallIntegerField` | | Sets perdidos |
| `partidos` | `ubicacion` | `CharField(150)` | | Ubicación |
| `partidos` | `notas` | `TextField` | | Notas |
| `partidos` | `created_at` | `DateTimeField` | | Fecha de creación |
| `estadisticas_jugador` | `id` | `BigAutoField` | PK | Identificador de estadística |
| `estadisticas_jugador` | `partido_id` | `ForeignKey` | FK | Referencia a `partidos.id` |
| `estadisticas_jugador` | `deportista_id` | `ForeignKey` | FK | Referencia a `usuarios.id` |
| `estadisticas_jugador` | `saques_exitosos` | `PositiveSmallIntegerField` | | Saques exitosos |
| `estadisticas_jugador` | `saques_fallidos` | `PositiveSmallIntegerField` | | Saques fallidos |
| `estadisticas_jugador` | `ataques_exitosos` | `PositiveSmallIntegerField` | | Ataques exitosos |
| `estadisticas_jugador` | `ataques_fallidos` | `PositiveSmallIntegerField` | | Ataques fallidos |
| `estadisticas_jugador` | `bloqueos` | `PositiveSmallIntegerField` | | Bloqueos |
| `estadisticas_jugador` | `recepciones_exitosas` | `PositiveSmallIntegerField` | | Recepciones exitosas |
| `estadisticas_jugador` | `recepciones_falladas` | `PositiveSmallIntegerField` | | Recepciones falladas |
| `estadisticas_jugador` | `errores_no_forzados` | `PositiveSmallIntegerField` | | Errores no forzados |
| `estadisticas_jugador` | `puntos_totales` | `PositiveSmallIntegerField` | | Puntos totales |
| `estadisticas_jugador` | `minutos_jugados` | `PositiveSmallIntegerField` | | Minutos jugados |
| `sesiones_analisis` *(reservada / en desarrollo)* | `id` | `AutoField` | PK | Identificador de sesión de análisis |
| `sesiones_analisis` *(reservada / en desarrollo)* | `usuario_id` | `ForeignKey` | FK | Referencia a `usuarios.id` |
| `sesiones_analisis` *(reservada / en desarrollo)* | `entrenador_id` | `IntegerField` | FK | ID del entrenador |
| `sesiones_analisis` *(reservada / en desarrollo)* | `cliente_uuid` | `CharField(36)` | | UUID del cliente |
| `sesiones_analisis` *(reservada / en desarrollo)* | `tecnica` | `CharField(20)` | | Técnica evaluada |
| `sesiones_analisis` *(reservada / en desarrollo)* | `puntuacion` | `PositiveSmallIntegerField` | | Puntuación general |
| `sesiones_analisis` *(reservada / en desarrollo)* | `total_repeticiones` | `PositiveSmallIntegerField` | | Total de repeticiones |
| `sesiones_analisis` *(reservada / en desarrollo)* | `repeticiones_validas` | `PositiveSmallIntegerField` | | Repeticiones válidas |
| `sesiones_analisis` *(reservada / en desarrollo)* | `mejor_puntuacion` | `PositiveSmallIntegerField` | | Mejor puntuación |
| `sesiones_analisis` *(reservada / en desarrollo)* | `duracion_seg` | `PositiveSmallIntegerField` | | Duración en segundos |
| `sesiones_analisis` *(reservada / en desarrollo)* | `video_url` | `CharField(500)` | | URL del video |
| `sesiones_analisis` *(reservada / en desarrollo)* | `miniatura_url` | `CharField(500)` | | URL de la miniatura |
| `sesiones_analisis` *(reservada / en desarrollo)* | `modelo_ia` | `CharField(50)` | | Modelo de IA utilizado |
| `sesiones_analisis` *(reservada / en desarrollo)* | `version_estandar` | `CharField(10)` | | Versión del estándar |
| `sesiones_analisis` *(reservada / en desarrollo)* | `creado_en` | `DateTimeField` | | Fecha de creación |
| `sesiones_analisis` *(reservada / en desarrollo)* | `revisado_por_entrenador` | `BooleanField` | | Revisado por entrenador |
| `sesiones_analisis` *(reservada / en desarrollo)* | `fecha_revision` | `DateTimeField` | | Fecha de revisión |
| `errores_detectados` *(reservada / en desarrollo)* | `id` | `AutoField` | PK | Identificador del error |
| `errores_detectados` *(reservada / en desarrollo)* | `sesion_id` | `ForeignKey` | FK | Referencia a `sesiones_analisis.id` |
| `errores_detectados` *(reservada / en desarrollo)* | `tipo_error` | `CharField(100)` | | Tipo de error detectado |
| `errores_detectados` *(reservada / en desarrollo)* | `severidad` | `CharField(10)` | | Severidad |
| `errores_detectados` *(reservada / en desarrollo)* | `ocurrencias` | `PositiveSmallIntegerField` | | Número de ocurrencias |
| `errores_detectados` *(reservada / en desarrollo)* | `descripcion` | `TextField` | | Descripción del error |
| `puntos_clave` *(reservada / en desarrollo)* | `id` | `AutoField` | PK | Identificador del punto clave |
| `puntos_clave` *(reservada / en desarrollo)* | `sesion_id` | `ForeignKey` | FK | Referencia a `sesiones_analisis.id` |
| `puntos_clave` *(reservada / en desarrollo)* | `nombre` | `CharField(100)` | | Nombre del punto clave |
| `puntos_clave` *(reservada / en desarrollo)* | `aprobado` | `BooleanField` | | Indica si fue aprobado |
| `puntos_clave` *(reservada / en desarrollo)* | `angulo_grados` | `DecimalField(6,2)` | | Ángulo medido en grados |
| `repeticiones_analisis` *(reservada / en desarrollo)* | `id` | `BigAutoField` | PK | Identificador de la repetición |
| `repeticiones_analisis` *(reservada / en desarrollo)* | `sesion_id` | `ForeignKey` | FK | Referencia a `sesiones_analisis.id` |
| `repeticiones_analisis` *(reservada / en desarrollo)* | `numero` | `PositiveSmallIntegerField` | | Número de repetición |
| `repeticiones_analisis` *(reservada / en desarrollo)* | `registrada_en` | `DateTimeField` | | Fecha y hora de registro |
| `repeticiones_analisis` *(reservada / en desarrollo)* | `valida` | `BooleanField` | | Indica si la repetición es válida |
| `repeticiones_analisis` *(reservada / en desarrollo)* | `puntuacion` | `PositiveSmallIntegerField` | | Puntuación de la repetición |
| `repeticiones_analisis` *(reservada / en desarrollo)* | `brazo` | `CharField(10)` | | Brazo utilizado |
| `repeticiones_analisis` *(reservada / en desarrollo)* | `motivo_descarte` | `CharField(255)` | | Motivo de descarte |
| `repeticiones_analisis` *(reservada / en desarrollo)* | `duracion_vuelo_ms` | `PositiveSmallIntegerField` | | Duración de vuelo en ms |
| `repeticiones_analisis` *(reservada / en desarrollo)* | `altura_salto` | `DecimalField(5,2)` | | Altura del salto |
| `repeticiones_analisis` *(reservada / en desarrollo)* | `version_estandar` | `CharField(10)` | | Versión del estándar |
| `repeticiones_analisis` *(reservada / en desarrollo)* | `medidas` | `JSONField` | | Medidas en formato JSON |
| `dispositivos` | `id` | `AutoField` | PK | Identificador del dispositivo |
| `dispositivos` | `usuario_id` | `ForeignKey` | FK | Referencia a `usuarios.id` |
| `dispositivos` | `nombre` | `CharField(100)` | | Nombre del dispositivo |
| `dispositivos` | `tipo` | `CharField(10)` | | `movil`, `escritorio` o `tablet` |
| `dispositivos` | `token_sesion` | `CharField(500)` | | `jti` de la sesión |
| `dispositivos` | `ultimo_acceso` | `DateTimeField` | | Último acceso |
| `dispositivos` | `ip` | `CharField(45)` | | Dirección IP |
| `dispositivos` | `activo` | `BooleanField` | | Estado activo |
| `notificaciones` | `id` | `AutoField` | PK | Identificador de la notificación |
| `notificaciones` | `usuario_id` | `ForeignKey` | FK | Referencia a `usuarios.id` |
| `notificaciones` | `tipo` | `CharField(20)` | | `logro`, `rutina`, `racha`, `recordatorio`, `analisis` |
| `notificaciones` | `titulo` | `CharField(200)` | | Título |
| `notificaciones` | `mensaje` | `TextField` | | Mensaje |
| `notificaciones` | `leida` | `BooleanField` | | Indica si fue leída |
| `notificaciones` | `creado_en` | `DateTimeField` | | Fecha de creación |
| `progreso` | `id` | `AutoField` | PK | Identificador del registro de progreso |
| `progreso` | `usuario_id` | `ForeignKey` | FK | Referencia a `usuarios.id` |
| `progreso` | `semana` | `DateField` | | Lunes de la semana |
| `progreso` | `puntuacion_promedio` | `DecimalField(5,2)` | | Puntuación promedio |
| `progreso` | `sesiones_completadas` | `PositiveSmallIntegerField` | | Sesiones completadas |
| `progreso` | `tiempo_entreno_min` | `PositiveSmallIntegerField` | | Tiempo de entrenamiento en minutos |
| `progreso` | `racha_dias` | `PositiveSmallIntegerField` | | Racha de días |
| `progreso` | `mejora_porcentaje` | `DecimalField(5,2)` | | Porcentaje de mejora |
| `contenido` | `id` | `AutoField` | PK | Identificador del contenido educativo |
| `contenido` | `titulo` | `CharField(200)` | | Título |
| `contenido` | `categoria` | `CharField(20)` | | `saque`, `recepcion`, `bloqueo`, `pose`, `preparacion` |
| `contenido` | `duracion` | `CharField(20)` | | Duración |
| `contenido` | `descripcion` | `TextField` | | Descripción |
| `contenido` | `video_url` | `CharField(500)` | | URL del video |
| `contenido` | `imagen_url` | `CharField(500)` | | URL de la imagen |
| `contenido` | `activo` | `BooleanField` | | Estado activo |
| `contenido` | `creado_en` | `DateTimeField` | | Fecha de creación |


## Triggers y procedimientos almacenados
Definidos en `Backend_VolleyScan/database/volleyscan_schema.sql` (no hay procedimientos almacenados ni funciones):

| Nombre | Tabla | Evento | Descripción |
|---|---|---|---|
| `trg_ejercicio_antes_de_actualizar` | `ejercicios_rutina` | `BEFORE UPDATE` | Si `completado` pasa a `1`, registra la fecha/hora UTC en `completado_en`; si vuelve a `0` o `NULL`, limpia `completado_en` (`NULL`). |
| `trg_ejercicio_despues_de_actualizar` | `ejercicios_rutina` | `AFTER UPDATE` | Cuando un ejercicio se marca como `completado = 1` y no quedan ejercicios pendientes en la rutina, inserta una notificación de tipo `rutina` para el entrenador asignado (`entrenador_id`). |
