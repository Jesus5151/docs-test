# Despliegue de StorePro en VPS Hostinger

Guía práctica para desplegar el proyecto actual en un VPS Ubuntu LTS, sin Docker, con PostgreSQL, Django + Gunicorn, Next.js, Nginx y HTTPS. Empieza por el backend y sigue el orden propuesto.

> Sustituye `app.ejemplo.com` y `api.ejemplo.com` por tus dominios. La topología de esta guía usa dos subdominios en el mismo VPS: Next.js se publica en el primero; Django, estáticos y archivos multimedia en el segundo.

## 1. Arquitectura y valores necesarios

| Parámetro | Ejemplo | Uso |
| --- | --- | --- |
| Frontend | `https://app.ejemplo.com` | Next.js servido por Node detrás de Nginx |
| API y archivos públicos | `https://api.ejemplo.com` | Django, `/api/`, `/admin/`, `/media/`, `/static/` |
| API interna desde Next | `http://127.0.0.1:8000` | Variable privada `API_URL` |
| Base de datos | PostgreSQL en `127.0.0.1:5432` | Solo accesible localmente desde el VPS |
| Directorio persistente de media | `/var/lib/storepro/media` | Archivos de imágenes subidas |
| Directorio de static | `/var/lib/storepro/staticfiles` | Archivos copiados por `collectstatic` |

No publiques los puertos 5432, 8000 o 3000 en Internet. El tráfico externo debe pasar por Nginx con HTTPS.

## 2. Preparar Ubuntu, DNS y firewall

1. Crea el VPS Ubuntu LTS y un usuario de despliegue no-root con acceso `sudo`. Configura SSH por clave y limita SSH a IPs de administración si es posible.
2. Actualiza Ubuntu y habilita actualizaciones de seguridad.
3. En DNS crea registros `A` para `app.ejemplo.com` y `api.ejemplo.com` apuntando a la IP del VPS. Añade registros `AAAA` solo si IPv6 está configurado correctamente.
4. Permite en el firewall del VPS y en el firewall de Hostinger solo SSH, HTTP (80) y HTTPS (443). PostgreSQL y los puertos de aplicación quedan locales.
5. Instala Nginx, PostgreSQL, Git, Python 3.12 con `venv`, compiladores/headers necesarios si tu distribución los requiere y Node.js LTS compatible con Next.js 16. Fija las versiones utilizadas.

## 3. Backend: dependencias y configuración

### 3.1 Dependencias de Python

El archivo `backend/requirements.txt` declara las dependencias directas de la aplicación:

- Django 5.2.17 y Django REST Framework 3.16.0.
- SimpleJWT 5.5.1, requerido por autenticación y refresh JWT.
- Pillow 11.3.0, usado para validar/procesar imágenes.
- Psycopg 3.2.9 con binarios, driver PostgreSQL.
- Gunicorn 23.0.0, servidor WSGI de producción.

Instálalas en un entorno virtual dedicado. Usa el archivo como lista de dependencias directas y regenera un lockfile de despliegue si quieres fijar también todas las dependencias transitivas para builds reproducibles.

### 3.2 Crear base de datos PostgreSQL

1. Instala PostgreSQL y crea una base, usuario y contraseña exclusivos de StorePro.
2. Concede al usuario solo los privilegios necesarios sobre esa base y esquema. No uses el usuario `postgres` para el servicio web.
3. Mantén PostgreSQL escuchando en localhost o una red privada; no abras el puerto 5432 en el firewall público.
4. Configura backups automáticos cifrados fuera del VPS y prueba una restauración antes del lanzamiento.

Django lee estas variables cuando `DB_ENGINE=django.db.backends.postgresql`:

- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `DB_HOST`
- `DB_PORT`
- `DB_CONN_MAX_AGE` (opcional; predeterminado 60 segundos)

En modo producción (`DJANGO_DEBUG=False`) se exige PostgreSQL y no se permite el fallback a SQLite.

### 3.3 Obtener el código y preparar el entorno

1. Clona el repositorio en `/srv/storepro` o una ruta estable equivalente.
2. Crea un usuario de servicio no privilegiado, por ejemplo `storepro`.
3. Crea el virtualenv del backend en `/srv/storepro/.venv` y ejecuta `pip install -r /srv/storepro/backend/requirements.txt`.
4. No subas ni copies al repositorio credenciales, `.env`, `.env.local`, `db.sqlite3`, `node_modules`, `.next` o las imágenes subidas.

### 3.4 Variables del backend

Crea `/etc/storepro/backend.env`, con permisos restrictivos (por ejemplo, propietario `root`, grupo `storepro`, modo `640`). No guardes este archivo en Git. Configuración de referencia:

```dotenv
DJANGO_DEBUG=False
DJANGO_SECRET_KEY=<secreto-largo-unico-y-persistente>
DJANGO_ALLOWED_HOSTS=api.ejemplo.com

DB_ENGINE=django.db.backends.postgresql
DB_NAME=storepro
DB_USER=storepro_app
DB_PASSWORD=<contraseña-postgresql>
DB_HOST=127.0.0.1
DB_PORT=5432
DB_CONN_MAX_AGE=60

DJANGO_MEDIA_URL=https://api.ejemplo.com/media/
DJANGO_STATIC_PUBLIC_URL=https://api.ejemplo.com
DJANGO_MEDIA_ROOT=/var/lib/storepro/media
DJANGO_STATIC_ROOT=/var/lib/storepro/staticfiles
FRONTEND_URL=https://app.ejemplo.com
```

La clave debe generarse de forma criptográficamente segura, mantenerse constante entre reinicios y no aparecer en Git, logs o documentación. Cambiarla invalida tokens existentes. El ejemplo de variables está también en `backend/.env.example`; contiene marcadores ilustrativos, no lo uses como archivo real.

`DJANGO_ALLOWED_HOSTS` contiene hosts sin esquema ni puerto. En este ejemplo Django recibe tráfico con `Host: api.ejemplo.com`.

### 3.5 Directorios persistentes para imágenes y estáticos

Crea `/var/lib/storepro/media` y `/var/lib/storepro/staticfiles`. Django necesita escribir imágenes en media. El proceso de despliegue debe poder escribir/limpiar static al ejecutar `collectstatic`; Nginx necesita solo lectura. Usa grupo compartido y permisos mínimos, nunca `chmod 777`.

Estos directorios deben sobrevivir a despliegues y reemplazos del código. Si las imágenes actuales de desarrollo deben conservarse, copia la carpeta de medios y verifica que sus nombres coincidan con los valores guardados en la base.

### 3.6 Migrar y comprobar Django

Desde `/srv/storepro/backend/storepro` y con el entorno virtual y variables cargados:

1. `python manage.py check --deploy` — revisa todas las advertencias de seguridad y corrígelas antes de publicar.
2. `python manage.py migrate` — aplica migraciones a PostgreSQL.
3. `python manage.py collectstatic --noinput` — copia static a `DJANGO_STATIC_ROOT`.
4. `python manage.py createsuperuser` — crea el acceso administrativo.
5. `python manage.py test` — ejecuta la batería de pruebas configurada.

Realiza primero estos pasos en un staging con PostgreSQL. Las pruebas sobre SQLite no sustituyen la comprobación de migraciones y comportamiento sobre PostgreSQL.

### 3.7 Servicio de Django con Gunicorn y systemd

Crea un servicio `systemd` que:

- Ejecute como usuario no-root `storepro`.
- Use `WorkingDirectory=/srv/storepro/backend/storepro`.
- Cargue `EnvironmentFile=/etc/storepro/backend.env`.
- Ejecute `/srv/storepro/.venv/bin/gunicorn storepro.wsgi:application --bind 127.0.0.1:8000`.
- Use reinicio automático ante fallo y permita revisar logs con `journalctl`.

No uses `python manage.py runserver` en producción. Verifica primero localmente en el VPS que Gunicorn responde en `127.0.0.1:8000`.

## 4. Nginx para Django, `/static/` y `/media/`

El archivo de referencia `backend/deploy/nginx-static-media.example.conf` contiene alias para `/static/` y `/media/`; sus rutas deben coincidir exactamente con `DJANGO_STATIC_ROOT` y `DJANGO_MEDIA_ROOT`.

En el bloque de `api.ejemplo.com` configura:

1. `/static/` con `alias /var/lib/storepro/staticfiles/`.
2. `/media/` con `alias /var/lib/storepro/media/`.
3. El resto de solicitudes hacia Gunicorn en `127.0.0.1:8000`.
4. Límites razonables de tamaño de subida; no permitas ejecución de scripts dentro del directorio de media.
5. Los encabezados proxy `Host`, `X-Forwarded-For` y `X-Forwarded-Proto`.

Comprueba que Nginx puede leer los directorios. Prueba `https://api.ejemplo.com/static/admin/css/base.css` y una URL de imagen existente. `404` suele indicar alias, archivo o permisos incorrectos; `502` apunta al servicio Gunicorn o al proxy.

Django devuelve las URLs de imágenes usando `DJANGO_MEDIA_URL`, no construyéndolas desde el `Host` de la solicitud. Por ello, la URL configurada debe corresponder al servicio público real. La guía asume que Nginx sirve `/media/` en el mismo dominio API.

## 5. Frontend Next.js

1. Instala una versión LTS de Node compatible con Next.js 16 y fija esa versión para builds y producción.
2. Desde `frontend/`, ejecuta `npm ci` para instalar exactamente el lockfile.
3. Configura las variables del servicio, por ejemplo en `/etc/storepro/frontend.env`:

```dotenv
API_URL=http://127.0.0.1:8000
NEXT_PUBLIC_API_URL=https://api.ejemplo.com
```

`API_URL` solo la utiliza código de servidor Next para conectar a Django. `NEXT_PUBLIC_API_URL` es pública, se usa en el navegador cuando una URL de media viene como ruta relativa y no debe contener secretos. Los serializers en producción devuelven URL absoluta desde `DJANGO_MEDIA_URL`.

4. Asegúrate de que `NEXT_PUBLIC_API_URL` está presente durante el build: Next puede incorporar valores `NEXT_PUBLIC_*` al bundle. Si cambias el dominio público, vuelve a compilar.
5. Ejecuta `npm run build` y después `npm run start` como servicio `systemd` persistente, enlazado a `127.0.0.1:3000`.

No expongas directamente el puerto 3000; Nginx lo publicará con HTTPS.

## 6. Nginx para Next.js y TLS

Configura un bloque de Nginx para `app.ejemplo.com` que reenvíe al Next en `127.0.0.1:3000`, conservando los encabezados de host y protocolo. Configura otro para `api.ejemplo.com` según la sección anterior. HTTP debe redirigir a HTTPS.

Cuando DNS ya resuelva a la IP del VPS y 80/443 estén abiertos:

1. Obtén certificados TLS con Certbot o el mecanismo disponible en Hostinger.
2. Comprueba que ambos dominios cargan por HTTPS.
3. Activa y prueba la renovación automática de certificados.

Al tener frontend y API en distintos subdominios, las imágenes públicas se descargan desde `api.ejemplo.com`. La mayoría de las llamadas autenticadas pasan por rutas `/api/...` de Next. Si el navegador comienza a llamar a Django directamente, añade CORS restrictivo para el origen del frontend; no habilites `*` junto con credenciales.

## 7. Puesta en marcha

Antes de anunciar el sitio:

1. Comprueba `systemctl status` de ambos servicios y revisa logs con `journalctl`.
2. Ejecuta `manage.py check --deploy`, tests y verifica que no se filtran errores detallados.
3. Prueba registro/invitación, login, logout, catálogo, creación/edición, subida y visualización de imágenes, recuperación de contraseña y Django Admin.
4. Inspecciona URLs de imágenes en las respuestas API: no deben contener `localhost`, `127.0.0.1`, nombres privados de contenedor ni hosts internos.
5. Comprueba desde una conexión externa que los puertos 3000, 8000 y 5432 no son accesibles.
6. Verifica una restauración de backup, no solo que se generen backups.

## 8. Actualizaciones y mantenimiento

Para cada despliegue: crea backups de PostgreSQL y media, despliega una versión identificable, instala dependencias, corre tests y `check --deploy`, aplica migraciones compatibles, ejecuta `collectstatic`, compila Next con las variables de producción y reinicia servicios. Supervisa errores 5xx, espacio de disco, expiración TLS, disponibilidad de PostgreSQL y crecimiento de media.

Mantén backups cifrados fuera del VPS y un procedimiento de rollback que tenga en cuenta código, migraciones y archivos subidos.

## 9. Checklist final

- [ ] Dependencias instaladas desde `backend/requirements.txt` en un virtualenv de producción.
- [ ] PostgreSQL activo, no accesible públicamente, configurado en Django y probado en staging.
- [ ] `DJANGO_DEBUG=False`, clave fuerte persistente y `ALLOWED_HOSTS` ajustado al dominio real.
- [ ] `DJANGO_MEDIA_URL` y `DJANGO_STATIC_PUBLIC_URL` usan HTTPS público.
- [ ] `collectstatic` ejecutado y Nginx sirve static y media desde rutas persistentes.
- [ ] Gunicorn y Next corren como servicios no-root; no se usa `runserver`.
- [ ] `API_URL` es interna; `NEXT_PUBLIC_API_URL` es pública y estuvo disponible durante el build.
- [ ] Ambos dominios tienen TLS válido y renovación automática.
- [ ] Firewall bloquea puertos de base de datos y servicios internos.
- [ ] `check --deploy`, pruebas funcionales y tests pasan.
- [ ] Backups externos configurados y restauración probada.
