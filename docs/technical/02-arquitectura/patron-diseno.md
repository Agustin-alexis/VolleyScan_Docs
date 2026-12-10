# Patrón de diseño

## Patrón elegido
El proyecto implementa una arquitectura **Cliente-Servidor desacoplada basada en API REST**, combinada con una **organización modular por dominios** en el backend:

- **Servidor (`Backend_VolleyScan`):** Construido sobre Django y Django REST Framework. Se organiza en aplicaciones independientes por dominio funcional (`autenticacion`, `analisis`, `historial`, `panel_usuario`, `panel_entrenador`, `vinculos` y el núcleo `volleyscan`), exponiendo endpoints REST bajo `/api/...` con respuestas en formato JSON y autenticación basada en JWT.
- **Clientes desacoplados:**
  - **Cliente web (`VolleyScan_Next`):** Aplicación en Next.js que consume la API REST del backend.
  - **Cliente móvil (`volleyscan_flutter`):** Aplicación en Flutter que centraliza la comunicación HTTP con el backend a través de `ApiService` y separa su estructura en modelos (`lib/models/`), pantallas (`lib/screens/`), widgets (`lib/widgets/`) y tema (`lib/theme/`).

## Justificación
Con base en la estructura del código y en `BITACORA_AVANCE.md`, este patrón aporta:

- **Reutilización de la lógica de negocio:** Al centralizar las reglas, validaciones, autenticación JWT y control de roles (`atleta`, `entrenador`, `admin`) en `Backend_VolleyScan`, tanto `VolleyScan_Next` como `volleyscan_flutter` consumen los mismos endpoints sin duplicar lógica de servidor.
- **Desacoplamiento entre frontend y backend:** La comunicación exclusiva por HTTP/JSON permite desarrollar y mantener la interfaz web y la aplicación móvil de forma independiente respecto al servidor.
- **Modularidad por dominio en el backend:** Dividir `Backend_VolleyScan` en aplicaciones específicas (`autenticacion`, `analisis`, `historial`, `panel_usuario`, `panel_entrenador`, `vinculos`) facilita aislar cada módulo funcional.

- **Selección del stack tecnológico:**
  - **Django REST Framework:** Elegido por su madurez para estructurar APIs REST modulares en Python (`APIView`, serializadores, paginación, throttling por alcance y permisos declarativos como `EsAtleta`, `EsEntrenador` y `EsAdministrador`), integrándose sobre el esquema MySQL existente (`managed = False`) con autenticación JWT propia (`PyJWT` + `bcrypt`) sin acoplarse al modelo de usuarios interno de Django.
  - **Next.js:** Seleccionado como framework de React con enrutamiento y renderizado integrados para el panel web.
  - **Flutter:** Elegido para mantener un único código base orientado a Android e iOS.
