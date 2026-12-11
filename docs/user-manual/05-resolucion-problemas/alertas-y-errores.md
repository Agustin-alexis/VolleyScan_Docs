# Alertas y resolución de problemas

Guía práctica para resolver los inconvenientes más comunes al usar VolleyScan.

---

## La cámara no se detecta o aparece bloqueada
- **En la web:** Verifica en la barra de direcciones del navegador (icono de candado o cámara) que el permiso de cámara esté en **Permitir** para `volley-scan-next.vercel.app`, luego recarga la página. Asegúrate de que ninguna otra aplicación (como videollamadas) esté usando la cámara al mismo tiempo.
- **En la app Android:** Abre los **Ajustes del teléfono → Aplicaciones → VolleyScan → Permisos → Cámara** y selecciona **Permitir mientras la app está en uso**.

![Alerta de permiso de cámara denegado en navegador web y cómo habilitar permisos desde la barra de direcciones](../../screenshots/usuario/permiso-camara-navegador.png)

1. **Alerta de Permiso Denegado:** Aviso en pantalla indicando que el navegador bloqueó el acceso a la cámara.
2. **Habilitar Permisos en Navegador:** Menú de permisos junto a la barra de direcciones para cambiar **Cámara** a **Permitir** y recargar la página.

---

## Mala detección de postura o repeticiones descartadas
- **Mejora la iluminación:** Evita entrenar a contraluz o en espacios muy oscuros.
- **Ajusta el encuadre:** Aléjate lo suficiente para que se vea tu cuerpo completo de pies a cabeza, incluyendo tus manos al saltar.
- **Estabiliza la cámara:** Coloca el teléfono o computador en un soporte fijo; si la cámara se mueve, los ángulos calculados pierden precisión.
- **Evita obstrucciones:** Procura que no pasen otras personas entre tú y la cámara durante la serie.

---

## Sesión expirada o redirección al inicio de sesión
Por seguridad, las sesiones tienen un tiempo de vigencia limitado. Si ves un aviso de sesión expirada o vuelves automáticamente a la pantalla de **Iniciar sesión**:
1. Ingresa nuevamente con tu correo y contraseña.
2. Si el problema ocurre de inmediato tras iniciar sesión, verifica que la fecha y hora de tu dispositivo estén ajustadas automáticamente.

---

## No llega el correo de recuperación de contraseña o invitación
1. Revisa las carpetas de **Spam**, **Correo no deseado** o **Promociones**.
2. Confirma que escribiste exactamente el correo con el que te registraste.
3. Espera un par de minutos antes de volver a intentarlo; si realizas muchos intentos seguidos, el sistema aplicará una pausa temporal de seguridad.
4. Si el enlace ya llegó pero indica que es inválido o expiró, solicita uno nuevo desde **¿Olvidaste tu contraseña?**.

---

## Carga inicial lenta o mensaje "No se pudo conectar con el servidor"
- **Primer acceso tras inactividad:** Los servicios en la nube pueden tardar entre 20 y 45 segundos en activarse si llevaban un tiempo sin uso. Espera unos segundos y vuelve a intentar la acción.
- **Conexión a internet:** Comprueba tu señal Wi-Fi o datos móviles e intenta recargar la pantalla.
- **Error al subir foto de perfil:** Verifica que el archivo sea **JPG**, **PNG** o **WEBP** y no supere **2 MB**.

---

## Mensaje "Demasiados intentos"
Por protección frente a accesos no autorizados, las pantallas de inicio de sesión, recuperación de contraseña y envío de solicitudes limitan la cantidad de intentos en un periodo corto. Espera unos minutos antes de intentar nuevamente.
