# Requisitos previos

## Base de datos
| Herramienta | Versión |
|---|---|
| MySQL | `8.0.22-13` |

## Backend (`Backend_VolleyScan`)
| Herramienta / Paquete | Versión | Notas |
|---|---|---|
| Python | `3.11.9` | Runtime |
| Django | `5.2.18` | Framework web |
| djangorestframework | `3.18.3` | API REST |
| django-cors-headers | `4.9.0` | Manejo de CORS |
| PyJWT | `2.15.1` | Autenticación JWT |
| mysqlclient | `2.3.0` | Conector nativo MySQL (requiere librerías cliente de MySQL en el sistema) |
| PyMySQL | `1.2.3` | Conector MySQL en Python puro |
| pillow | `13.0.0` | Procesamiento de imágenes |
| python-dotenv | `1.2.4` | Carga de variables de entorno |
| google-auth | `2.62.0` | Autenticación con Google |
| bcrypt | `5.0.0` | Hashing de contraseñas |
| cryptography | `50.0.2` | Soporte criptográfico |
| requests | `2.34.2` | Peticiones HTTP |

## Web (`VolleyScan_Next`)
| Herramienta / Paquete | Versión | Notas |
|---|---|---|
| Node.js | `24.14.0` | Runtime |
| npm | `11.9.0` | Gestor de paquetes |
| next | `16.2.6` | Framework React |
| react | `19.2.4` | Librería UI |
| react-dom | `19.2.4` | Renderizado DOM |
| chart.js | `^4.5.1` | Gráficos |
| @react-oauth/google | `^0.13.5` | OAuth de Google |
| @mediapipe/tasks-vision | `^1.0.1` | Dependencia instalada en `package.json` |
| react-icons | `^5.7.0` | Iconos |
| tailwindcss | `^4` | Estilos (devDependency) |
| eslint | `^9` | Linter (devDependency) |
| eslint-config-next | `16.2.6` | Configuración ESLint (devDependency) |

## Móvil (`volleyscan_flutter`)
| Herramienta / Paquete | Versión | Notas |
|---|---|---|
| Flutter | `3.44.8` (stable) | SDK móvil |
| Dart | `3.12.2` (`sdk: ^3.12.2`) | Lenguaje |
| http | `^1.6.0` | Cliente HTTP |
| flutter_secure_storage | `^11.2.0` | Almacenamiento seguro de tokens |
| image_picker | `^1.1.2` | Selección de imágenes |
| google_fonts | `^8.2.1` | Tipografías |
| youtube_player_iframe | `^6.0.2` | Reproductor de video |
| url_launcher | `^6.3.3` | Apertura de enlaces externos |
| font_awesome_flutter | `^11.0.0` | Iconos |
| cupertino_icons | `^1.0.8` | Iconos iOS |
| flutter_lints | `^6.0.0` | Linter (dev_dependency) |
