# Arquitectura y estructura de StorePro

## 1. Propósito del documento

Este documento explica qué aplicaciones forman StorePro, qué responsabilidad tiene cada una y cómo se comunican. Describe el **código actual** y distingue la configuración local de la topología prevista para producción. No implica que el VPS u otros servicios externos ya estén instalados.

La aplicación es una plataforma de comercio para negocios: administra negocios, miembros, productos, catálogo público, imágenes, pedidos pendientes, direcciones de entrega, tipos de cambio y reseñas.

## 2. Vista general

StorePro está separado en dos aplicaciones principales:

- **Frontend:** Next.js App Router, React y TypeScript. Presenta páginas públicas y paneles, y define rutas API de Next que actúan como intermediario hacia Django.
- **Backend:** Django y Django REST Framework. Es responsable de autenticación, permisos, reglas de negocio, persistencia, endpoints REST y generación de URLs de medios.
- **Base de datos:** SQLite por defecto en desarrollo; PostgreSQL se exige cuando Django corre con `DJANGO_DEBUG=False`.
- **Archivos:** Django gestiona archivos cargados mediante `MEDIA_ROOT` y `MEDIA_URL`. Para producción se configuran rutas persistentes y URLs públicas para medios y estáticos.

Diagrama lógico:

```mermaid
flowchart LR
    Browser[ Navegador ] -->|páginas y llamadas same-origin /api| Next[Next.js frontend]
    Next -->|API_URL, HTTP interno o proxy| Django[Django + DRF]
    Django --> DB[(SQLite local o PostgreSQL en producción)]
    Django --> Media[(MEDIA_ROOT persistente)]
    Browser -->|URLs públicas de medios| WebFiles[Nginx / storage / CDN]
    Django -->|rutas de API y serializers| Next
    Nginx[Nginx + HTTPS, topología prevista] --> Next
    Nginx --> Django
    Nginx -->|/static/ y /media/| Media
```

En producción, un proxy como Nginx termina HTTPS y deriva solicitudes al frontend o backend. Nginx, PostgreSQL, DNS, certificados TLS y servicios `systemd` son infraestructura a provisionar; no vienen instalados por el código de la aplicación.

## 3. Estructura del repositorio

```text
storepro project/
├── backend/
│   ├── requirements.txt
│   ├── .env.example
│   ├── deploy/
│   │   └── nginx-static-media.example.conf
│   └── storepro/
│       ├── manage.py
│       ├── storepro/       # settings, URLs raíz, WSGI y ASGI
│       ├── users/          # usuarios, perfiles y autenticación
│       ├── businesses/     # negocios, miembros, planes e invitaciones
│       ├── products/       # productos, categorías, imágenes y reseñas
│       ├── commerce/       # carrito/ventas, entrega y tipos de cambio
│       ├── media/          # entidad y endpoints de imágenes
│       └── api/            # endpoints generales
├── frontend/
│   ├── package.json
│   ├── .env.example
│   └── src/
│       ├── app/            # páginas y rutas API de Next.js
│       ├── components/     # UI y gestores reutilizables
│       ├── lib/            # configuración y utilidades compartidas
│       └── types/          # tipos TypeScript
├── docs/
│   ├── ARQUITECTURA.md
│   └── GUIA_DESPLIEGUE_HOSTINGER.md
└── scripts/                # utilidades del repositorio
```

## 4. Backend Django

El proyecto Django está en `backend/storepro/`; su paquete de configuración es `storepro`. La lista real de apps instaladas está en `storepro/settings.py`.

### 4.1 Apps y responsabilidades

| App | Responsabilidad principal | Prefijo raíz |
| --- | --- | --- |
| `users` | Usuario personalizado, roles, login, perfil, invitaciones de registro y restablecimiento de contraseña | `/api/users/` |
| `businesses` | Negocios, membresías, propietarios, planes de suscripción e invitaciones | `/api/businesses/` |
| `products` | Productos, categorías, asociación ordenada de imágenes, reseñas y vistas | `/api/products/` |
| `commerce` | Carrito/ventas pendientes e ítems, direcciones de entrega y tipos de cambio | `/api/commerce/` |
| `media` | Modelo de imagen y endpoints para gestionar archivos de imagen | `/api/media/` |
| `api` | Endpoint general de estado/conectividad | `/api/` |

Django Admin está disponible bajo `/admin/`.

Los prefijos se montan desde `backend/storepro/storepro/urls.py`; cada app declara sus rutas en su propio `urls.py`. Para el detalle de operaciones, consulta esos archivos de rutas y las vistas correspondientes.

### 4.2 Modelos y relaciones principales

- **User:** usuario personalizado basado en `AbstractUser`, con email, datos de perfil, rol y relación opcional con un negocio. Los roles del sistema incluyen propietario, administrador, empleado, cliente y usuario sin asignar.
- **Business:** negocio con datos públicos, propietario, miembros, estado/vigencia, código de invitación y, opcionalmente, imagen.
- **SubscriptionPlan:** plan de suscripción asociado a la administración de negocios.
- **Category y Product:** categorías y productos pertenecen a un negocio. Un producto puede ser público o privado, disponible o no, y puede tener reseñas e imágenes.
- **ProductImage:** entidad intermedia entre producto e imagen; permite conservar orden de presentación.
- **Image:** metadatos y archivo cargado. Se reutiliza para imágenes de producto y de negocio.
- **Review:** reseña de un producto creada por un usuario.
- **PendingSale y PendingSaleItem:** pedido/carrito con negocio, cliente, estado e ítems; el ítem conserva precio unitario y nombre histórico.
- **DeliveryAddress y ExchangeRate:** configuraciones de entrega y tipos de cambio asociados a un negocio.

Hay dos conceptos de relación de usuario con negocio: `User.business` identifica la membresía/asignación del usuario y `Business.owner`/`owned_businesses` representa propiedad. No conviene asumir que son intercambiables.

### 4.3 Configuración y persistencia del backend

- En desarrollo, `DB_ENGINE` se deja sin configurar y Django utiliza SQLite en `backend/storepro/db.sqlite3`.
- En producción (`DJANGO_DEBUG=False`), el backend exige `DB_ENGINE=django.db.backends.postgresql` y los parámetros `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST` y `DB_PORT`. `DB_CONN_MAX_AGE` es opcional.
- `DJANGO_SECRET_KEY` y `DJANGO_ALLOWED_HOSTS` son requeridos en producción; el wildcard `*` no está permitido.
- `DJANGO_MEDIA_ROOT` y `DJANGO_STATIC_ROOT` controlan las rutas del sistema de archivos. `DJANGO_MEDIA_URL` y `DJANGO_STATIC_PUBLIC_URL` definen URLs públicas HTTPS en producción.
- Django expone WSGI y ASGI. En la topología de despliegue documentada se usa Gunicorn/WSGI tras un proxy inverso.

Las variables de muestra están en `backend/.env.example`. No contiene secretos utilizables.

## 5. Frontend Next.js

El frontend usa Next.js App Router, React y TypeScript. Dependencias y comandos se definen en `frontend/package.json`; el lockfile es `frontend/package-lock.json`.

### 5.1 Páginas

Las páginas están bajo `frontend/src/app/`. A grandes rasgos:

- `/`: escaparate y productos destacados.
- `/login`, `/recuperar-contrasena`, `/restablecer-contrasena`: autenticación y recuperación de contraseña.
- `/invitacion/[code]`: flujo de registro por invitación.
- `/productos/...`: catálogo, producto individual, edición y listado.
- `/negocios/[id]` y `/planes`: páginas públicas de negocio y planes.
- `/dashboard`: administración para superusuarios.
- `/productos-negocio/...`: administración de productos y tareas del negocio, como categorías, pedidos, direcciones y tasas.

### 5.2 Componentes y utilidades

`frontend/src/components/` contiene UI compartida, por ejemplo gestores de productos, negocio y membresías, componentes de carrito, pedidos, imágenes, reseñas, direcciones y tipos de cambio. El layout global se encuentra en `frontend/src/app/layout.tsx`.

`frontend/src/lib/` contiene utilidades compartidas. En particular:

- `api-url.ts` expone `getApiUrl()` solo en servidor y exige `API_URL`.
- `public-api-url.ts` resuelve URLs relativas de medios usando `NEXT_PUBLIC_API_URL`; respeta URLs absolutas, como un CDN.

## 6. Cómo se comunican las partes

### 6.1 Solicitudes del navegador

La mayoría de las operaciones autenticadas del navegador llama a rutas same-origin bajo `/api/...` en Next.js. Ejemplos: login, catálogo, carrito y gestión de negocio. Estas rutas están en `frontend/src/app/api/` y funcionan como **BFF/proxy**:

1. El navegador hace una solicitud a su propio dominio Next.
2. La ruta handler de Next lee cookies cuando la operación requiere autenticación.
3. Next llama a Django usando `API_URL` y, en rutas protegidas, adjunta `Authorization: Bearer <access token>`.
4. Next devuelve al navegador la respuesta de Django.

Este patrón evita que el navegador maneje los JWT directamente en JavaScript y reduce la necesidad de CORS para estas llamadas.

### 6.2 Solicitudes servidor a servidor

Algunas páginas de servidor de Next consultan Django directamente con `API_URL` durante el renderizado. `API_URL` debe ser alcanzable **desde el proceso de Next**, no desde el navegador. En un único VPS puede apuntar a loopback; en Docker Compose normalmente apuntaría al nombre interno del servicio Django.

### 6.3 URLs de imágenes

Django devuelve el valor URL del campo de archivo. En producción `DJANGO_MEDIA_URL` debe ser una URL pública HTTPS —por ejemplo `https://api.ejemplo.com/media/`—, no una dirección interna. Nginx u otro storage debe servir esa misma ruta desde el directorio persistente de media.

Si la respuesta contiene una ruta relativa, los componentes de navegador pueden prefijarla con `NEXT_PUBLIC_API_URL`. Si contiene una URL absoluta de storage/CDN, el frontend la conserva.

### 6.4 CORS

CORS no es automáticamente necesario para el flujo same-origin navegador → Next → Django. Se necesita configurar si el navegador empieza a llamar directamente a Django desde otro origen. En ese caso debe permitirse el origen real del frontend de forma explícita, sin wildcard cuando hay credenciales.

## 7. Autenticación y permisos

1. El navegador envía las credenciales al handler `/api/auth/login` de Next.
2. Next reenvía el login a Django.
3. Django valida usuario/estado del negocio y devuelve access y refresh JWT.
4. Next almacena los tokens en cookies `httpOnly`, `SameSite=Lax`; en producción activa `Secure`.
5. En solicitudes protegidas, los handlers de Next leen el access token y envían un Bearer token a Django.
6. Django autentica con `StoreProJWTAuthentication` basada en SimpleJWT y puede rechazar usuarios vinculados a negocios inactivos o vencidos.

Django REST Framework tiene `AllowAny` como permiso predeterminado; por eso cada endpoint que requiera autenticación debe definir sus permisos. La ruta de refresh existe en Django y el token refresh se almacena en cookie, pero actualmente no se verificó un flujo automático del frontend que lo use para renovar el access token. No asumir renovación automática.

## 8. Archivos estáticos y medios

- **Static**: recursos estáticos, incluidos los de Django Admin. Se recopilan en `STATIC_ROOT` mediante `python manage.py collectstatic --noinput` y deben servirse desde `/static/` por Nginx/CDN.
- **Media**: archivos subidos por usuarios. Se guardan en `MEDIA_ROOT`; se sirven desde `/media/` por Nginx o almacenamiento de objetos.
- En desarrollo Django agrega una ruta para servir media cuando `DEBUG=True`; esto no sustituye un servidor de archivos de producción.
- Las rutas de media deben persistir entre reemplazos/recreaciones de backend y respaldarse junto con la base de datos.

La muestra Nginx está en `backend/deploy/nginx-static-media.example.conf`; es solo un fragmento de configuración y no es una configuración completa de dominio/TLS.

## 9. Qué se instala para producción

Para la instalación Hostinger sin Docker que describe `GUIA_DESPLIEGUE_HOSTINGER.md`, se aprovisiona:

1. **PostgreSQL**: persiste usuarios, negocios, productos, ventas y demás modelos.
2. **Backend Django + Gunicorn**: corre en loopback o socket privado y expone la API al proxy.
3. **Frontend Next.js + Node.js**: corre como servidor persistente, normalmente en loopback.
4. **Nginx**: termina HTTPS, dirige el dominio del frontend a Next, el dominio API a Django y sirve static/media.
5. **Certificados TLS y DNS**: hacen accesibles los dominios públicos con HTTPS.
6. **Directorios/volúmenes persistentes y backups**: conservan base y archivos subidos.

Estos procesos son servicios separados; no se comunica el navegador directamente con PostgreSQL. El VPS, DNS, Nginx, TLS, backups y configuración SMTP son servicios/operación externa, no dependencias que se instalen automáticamente desde el repositorio.

No se encontró configuración Docker en el repositorio al redactar este documento. La infraestructura descrita es la topología objetivo documentada, no evidencia de un despliegue en producción ya activo.

## 10. Pendientes operativos conocidos

- **Correo:** el backend aún usa `console.EmailBackend` y remitente local; para recuperación real hay que configurar SMTP y remitente válido.
- **Renovación JWT:** el cliente guarda refresh token, pero no se identificó su uso automático.
- **Producción:** antes de publicar, probar el backend contra PostgreSQL, ejecutar migraciones y `check --deploy`, validar URLs/permissions de media/static, HTTPS, logs, backups y restauración.
- **CORS:** solo añadir configuración si hay llamadas directas navegador → API cross-origin.

## 11. Referencias del repositorio

- Configuración y montaje de rutas backend: `backend/storepro/storepro/settings.py`, `backend/storepro/storepro/urls.py`.
- Modelos: `backend/storepro/users/models.py`, `businesses/models.py`, `products/models.py`, `commerce/models.py`, `media/models.py`.
- Rutas de API: `backend/storepro/<app>/urls.py`.
- Frontend: `frontend/src/app/`, `frontend/src/components/`, `frontend/src/lib/`.
- Dependencias: `backend/requirements.txt`, `frontend/package.json`.
- Procedimiento Hostinger: `docs/GUIA_DESPLIEGUE_HOSTINGER.md`.
