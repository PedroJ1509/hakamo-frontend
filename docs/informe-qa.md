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
- Causa: el sitio se compiló con `NEXT_PUBLIC_STRAPI_URL=http://2.24.220.152:1337` y el CMS no estaba publicado por HTTPS.
- Corrección aplicada (28-nov-2026), usando el subdominio que ya existía en DNS y en Nginx (`api.hakamo.com.do`):
  1. Nginx: límite de subida de 8 MB (antes 1 MB, que rechazaba los CV pesados) y certificado HTTPS con certbot.
  2. Frontend: `NEXT_PUBLIC_STRAPI_URL=https://api.hakamo.com.do` y redespliegue.
  3. Backend: `PUBLIC_URL=https://api.hakamo.com.do`, `IS_PROXIED=true`, `CORS_ORIGINS=https://hakamo.com.do,https://www.hakamo.com.do` y `HOST=127.0.0.1` (el puerto 1337 ya no es accesible desde fuera; el panel se usa por `https://api.hakamo.com.do/admin`).
- Verificado en producción: el JavaScript publicado apunta a `https://api.hakamo.com.do`; el navegador (escritorio e iPhone emulado) envía el formulario por HTTPS sin contenido mixto; el servidor responde 400 a un envío vacío con `Access-Control-Allow-Origin` solo para el dominio del sitio (un origen ajeno no recibe la cabecera); el registro de usuarios sigue cerrado (403); `http://2.24.220.152:1337` no responde. Recorrido de producción tras el cambio: 349 clics sin problemas, 0 avisos de hidratación, menú móvil 4 de 4.
- No se hizo un envío completo real con un CV válido en producción (dejaría una postulación de prueba).

Estado: **corregido**. Se probó antes una alternativa (reenviar `/cms` desde Next) que no se aplicó; queda en la rama `alternativa-proxy-cms` de ambos repositorios.

## 4. Pendiente (no verificable desde esta sesión)

1. ~~`IS_PROXIED=true` en el servidor~~ Resuelto en 3b.
2. **Firefox.** El ejecutable de Playwright no arranca por falta del runtime de Visual C++ (`side-by-side configuration is incorrect`); instalar el redistribuible de Visual C++ 2015-2022 (x64). No se probó nada en Firefox.
3. **Teléfono real.** Solo se probó en móvil emulado.

## 5. Recomendaciones sin aplicar

- Actualizar Strapi (5.41.1 a 5.63): `npm audit` reporta 82 vulnerabilidades, 3 críticas en dependencias de la herramienta de línea de comandos.
- Cambiar la contraseña del servidor que se pegó en un chat.
