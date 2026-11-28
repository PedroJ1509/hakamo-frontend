# Informe de auditoría QA — Hakamo (frontend + backend)

Estado: **completa en lo verificable desde la sesión de desarrollo; con 3 puntos pendientes** (ver sección 4).

## 1. Qué se probó y resultado

| Área | Entorno | Resultado |
|---|---|---|
| Navegación (clic en cada enlace interno de 17 páginas) | Edge, local y producción | 349 clics, 0 problemas, 0 recargas completas por enlaces `<a>` |
| Navegación | Safari/WebKit, local | 16 páginas, 326 clics, 0 problemas |
| Rutas directas, recarga, atrás/adelante, un solo `h1` | Edge, local | 87 de 87 |
| Consola, red e imágenes (17 rutas) | Edge, local y producción | Sin avisos; solo el 404 esperado de `demo-vac-1` en producción (las vacantes demo existen solo en desarrollo) |
| Formularios, filtros, FAQ, historial, menú | Edge, local (modo desarrollo) | 36 de 36 |
| Paginación de vacantes | Edge, local (tamaño de página temporal de 2) | 6 de 6 |
| Solicitud de empresa (WhatsApp, correo y guardado del lead) | Edge y WebKit | Pasa: lead guardado (201), WhatsApp abierto, correo entregado a `mailto:` |
| CV (crear, subir, descargar PDF) | Edge y WebKit | Pasa |
| Móvil emulado (iPhone 13, Pixel 7): 15 rutas y menú móvil | Edge, producción | Sin desborde horizontal, un solo `h1`, menú abre y navega |
| Hidratación de React (errores #418, #423, #425) | Edge escritorio y móvil, producción, 17 rutas | 0 avisos |
| Accesibilidad básica, 404, desbordes en 5 anchos | Edge, local | Pasa |

## 2. Problemas encontrados y corregidos

- **Frontend**
  - Los logos llevaban a la raíz; ahora llevan a la portada de cada audiencia.
  - Los desplegables del menú se cerraban en cada clic; ahora se fijan al pulsar.
  - Descarga de PDF reforzada, imagen principal con prioridad y arreglos de lint en `scroll-expand` y `talent-board`.
  - 41 errores de lint reducidos a 0 (hooks del navegador, `Lanyard` tipado sin `any`, efectos sin `setState`).
  - Regresión propia detectada y corregida durante la verificación: el material de la cinta del `Lanyard` se recreaba en cada render y hacía caer la pestaña.
- **Backend**
  - Registro público de usuarios cerrado (verificado en producción: registro, login local, recuperar contraseña y listar usuarios responden 403).
  - Validación del contenido real de los CV (firma del archivo), límite de tamaño y límite de envíos por IP.
  - Formulario de mensajes con lista blanca de campos y validación.
  - CORS configurable por entorno y `.env.example` documentado.

## 3. Despliegue

Backend y frontend desplegados en el servidor; ambos procesos de pm2 en línea. `/_health` responde 204 y las 14 rutas públicas responden 200 (la inexistente, 404).

## 3b. Hallazgo crítico en producción (28-nov-2026)

**Los formularios del sitio en vivo no pueden enviar datos.** El sitio se sirve por HTTPS (`https://hakamo.com.do`), pero el JavaScript publicado tiene Strapi grabado como `http://2.24.220.152:1337` (sin cifrar). Los formularios de postulación, CV, solicitud de empresa y contacto envían **desde el navegador del visitante** directamente a esa dirección, y los navegadores bloquean ese envío (contenido mixto).

- Comprobado en Edge contra producción, con una petición `GET /_health` que no envía datos: `Mixed Content ... This request has been blocked`. `https://2.24.220.152:1337` tampoco responde (error SSL), y `http://hakamo.com.do` redirige a HTTPS, así que no hay camino alternativo.
- Las pruebas de envío anteriores (CV, solicitud, mensajes) se hicieron **en local**, donde el sitio y Strapi van por `http://localhost`. En producción solo se hicieron pruebas de lectura, por eso no se había detectado.
- La lectura de contenido (vacantes, proyectos) sí funciona porque se hace desde el servidor de Next, no desde el navegador.
- Causa: el diseño documentado en el README del backend es `https://cms.hakamo.com.do` detrás de Nginx, pero ese subdominio no existe en DNS y el frontend se compiló con la IP.
- Solución prevista: crear el registro DNS de `cms.hakamo.com.do`, publicar Strapi por Nginx con certificado HTTPS, definir en el backend `PUBLIC_URL=https://cms.hakamo.com.do`, `IS_PROXIED=true` y `CORS_ORIGINS` con el dominio del sitio, y recompilar el frontend con `NEXT_PUBLIC_STRAPI_URL=https://cms.hakamo.com.do`. Con eso también el panel `/admin` queda cifrado.

Estado: **sin corregir** (requiere DNS y acceso al servidor).

## 4. Pendiente (no verificable desde esta sesión)

1. **`IS_PROXIED=true` en el `.env` del servidor** (parte de la corrección de 3b). Comando: `grep -E "^(IS_PROXIED|CORS_ORIGINS|SITIO_URL)=" /var/www/hakamo/backend/.env`.
2. **Firefox.** El ejecutable de Playwright no arranca por falta del runtime de Visual C++ (`side-by-side configuration is incorrect`); instalar el redistribuible de Visual C++ 2015-2022 (x64). No se probó nada en Firefox.
3. **Teléfono real.** Solo se probó en móvil emulado.

## 5. Recomendaciones sin aplicar

- Actualizar Strapi (5.41.1 a 5.63): `npm audit` reporta 82 vulnerabilidades, 3 críticas en dependencias de la herramienta de línea de comandos.
- Servir el panel de administración por HTTPS (hoy se accede por `http://IP:1337/admin`) y cerrar el puerto 1337 al exterior.
- Definir `CORS_ORIGINS` en el servidor.
- Cambiar la contraseña del servidor que se pegó en un chat.
