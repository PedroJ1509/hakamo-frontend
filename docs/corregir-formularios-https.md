# Corregir los formularios de producción (Strapi por HTTPS)

**Problema:** el sitio va por HTTPS pero los formularios envían a `http://2.24.220.152:1337` (sin cifrar), y los navegadores lo bloquean. Hay que publicar Strapi por HTTPS en `cms.hakamo.com.do`.

Cada bloque es **un solo comando**. Pégalos de uno en uno en la terminal del servidor (SSH) y revisa que no den error antes de pasar al siguiente. Si un paso falla, detente y avísame con lo que salió.

---

## Paso 0 — DNS (se hace fuera del servidor)

Donde administras el dominio `hakamo.com.do`, crea este registro:

| Tipo | Nombre | Valor |
|---|---|---|
| A | `cms` | `2.24.220.152` |

Tarda desde unos minutos hasta unas horas en propagarse. Desde tu PC puedes comprobarlo:

```powershell
nslookup cms.hakamo.com.do
```

Debe responder con `2.24.220.152`. **No sigas hasta que lo haga.**

---

## Paso 1 — Nginx para Strapi (en el servidor)

Comprueba que Nginx y certbot están instalados:

```bash
which nginx certbot
```

Crea el archivo de configuración (todo el bloque es un solo comando; pégalo completo):

```bash
cat > /etc/nginx/sites-available/cms.hakamo.com.do <<'EOF'
server {
    listen 80;
    server_name cms.hakamo.com.do;

    # CV de hasta 5 MB + el resto del formulario
    client_max_body_size 8m;

    location / {
        proxy_pass http://127.0.0.1:1337;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }
}
EOF
```

Actívalo:

```bash
ln -s /etc/nginx/sites-available/cms.hakamo.com.do /etc/nginx/sites-enabled/cms.hakamo.com.do
```

Comprueba que la configuración es válida (debe decir `syntax is ok`):

```bash
nginx -t
```

Recarga Nginx:

```bash
systemctl reload nginx
```

---

## Paso 2 — Certificado HTTPS

```bash
certbot --nginx -d cms.hakamo.com.do
```

Responde lo que pida (correo, aceptar términos). Cuando termine, comprueba desde el servidor:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://cms.hakamo.com.do/_health
```

Debe imprimir `204`.

---

## Paso 3 — Variables del backend

Mira qué hay hoy (solo imprime valores no secretos):

```bash
grep -E "^(PUBLIC_URL|IS_PROXIED|CORS_ORIGINS|SITIO_URL)=" /var/www/hakamo/backend/.env
```

Edita el archivo con `nano`:

```bash
nano /var/www/hakamo/backend/.env
```

Deja estas tres líneas (si ya existen, cámbialas; si no, agrégalas al final):

```
PUBLIC_URL=https://cms.hakamo.com.do
IS_PROXIED=true
CORS_ORIGINS=https://hakamo.com.do,https://www.hakamo.com.do
```

No toques `APP_KEYS`, `JWT_SECRET` ni las demás. Guarda con `Ctrl+O`, `Enter`, y sal con `Ctrl+X`. Reinicia el backend:

```bash
pm2 restart hakamo-backend --update-env
```

Comprueba que sigue vivo:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:1337/_health
```

Debe imprimir `204`.

---

## Paso 4 — Variable del frontend y despliegue

Averigua en qué archivo está la dirección de Strapi (solo imprime la dirección, no secretos):

```bash
grep -n "NEXT_PUBLIC_STRAPI_URL" /var/www/hakamo/frontend/.env*
```

Edita **ese** archivo (normalmente `.env.local`; cambia el nombre si salió otro):

```bash
nano /var/www/hakamo/frontend/.env.local
```

Deja esta línea con la dirección nueva:

```
NEXT_PUBLIC_STRAPI_URL=https://cms.hakamo.com.do
```

No toques `REVALIDAR_SECRETO`. Guarda y sal. Después despliega (compila de nuevo con la dirección nueva):

```bash
bash /var/www/hakamo/frontend/scripts/desplegar.sh
```

El script termina con `LISTO: web desplegada`.

---

## Paso 5 — Comprobación (la hago yo desde mi PC)

Avísame cuando termines el paso 4. Yo compruebo, sin enviar datos reales, que:

- el navegador ya no bloquea la petición al CMS,
- el formulario llega a Strapi (con una petición vacía que debe responder 400, sin crear nada),
- las páginas de vacantes y proyectos siguen cargando.

---

## Paso 6 — Cerrar el puerto 1337 (solo después de que el paso 5 salga bien)

Con HTTPS funcionando ya no hace falta que el puerto 1337 esté abierto desde fuera. Primero mira el estado del cortafuegos:

```bash
ufw status
```

**Si dice `inactive`, no lo actives sin avisarme** (podrías quedarte sin acceso por SSH). Si está activo y permite SSH, cierra el puerto:

```bash
ufw deny 1337/tcp
```

Después, el panel de administración se usa por `https://cms.hakamo.com.do/admin`.

---

## Si algo sale mal

- **Nginx no recarga (`nginx -t` da error):** no continúes; mándame el mensaje.
- **El certificado falla:** casi siempre es que el DNS aún no propagó. Repite `nslookup` y espera.
- **Para deshacer Nginx:** `rm /etc/nginx/sites-enabled/cms.hakamo.com.do` y `systemctl reload nginx`. El sitio principal no se toca en ningún momento.
- **Para volver al frontend anterior:** deja `NEXT_PUBLIC_STRAPI_URL` como estaba y vuelve a correr el script de despliegue.
