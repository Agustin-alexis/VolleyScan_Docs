# Glosario

| Término | Definición |
|---|---|
| Análisis técnico | Evaluación de la ejecución de una técnica de voleibol mediante detección de pose con MediaPipe en el navegador (`VolleyScan_Next`) y registro de sesiones en `Backend_VolleyScan`. |
| API | Interfaz de programación de aplicaciones expuesta por `Backend_VolleyScan` bajo arquitectura REST (`/api/...`) para consumo de los clientes web y móvil. |
| Atleta | Usuario con rol `atleta` que realiza análisis técnicos, consulta su progreso, ejecuta rutinas asignadas y accede a contenido educativo. |
| Entrenador | Usuario con rol `entrenador` que gestiona atletas vinculados, asigna rutinas y realiza seguimiento de su evolución técnica. |
| JWT | *JSON Web Token*. Estándar de tokens utilizado para autenticar peticiones a la API mediante el token de acceso (`access`). |
| Rol | Nivel de acceso asignado a una cuenta de usuario en el sistema (`atleta`, `entrenador` o `admin`). |
| Rutina | Conjunto de ejercicios o actividades de entrenamiento asignadas a un atleta para su ejecución diaria o semanal. |
| Vínculo | Relación formal registrada en el módulo `vinculos` que conecta a un atleta con un entrenador dentro de la plataforma. |
