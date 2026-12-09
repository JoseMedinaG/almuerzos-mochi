# Lunch Order Hub

Aplicación web para pedir el almuerzo del día, con panel de administración para cargar el menú, gestionar pedidos y pagos, y realizar los sorteos diarios.

- **Frontend**: React + Vite + TypeScript + Tailwind CSS + shadcn/ui + PWA.
- **Backend (BaaS self-hosted)**: Supabase (PostgreSQL, GoTrue Auth, PostgREST) + Deno Edge Functions + Caddy (HTTPS/CORS), desplegado con Docker.

---

## Tabla de contenido

1. [Estructura del proyecto](#estructura-del-proyecto)
2. [Requisitos](#requisitos)
3. [Desarrollo local](#desarrollo-local)
4. [Variables de entorno](#variables-de-entorno)
5. [Frontend: build y despliegue](#frontend-build-y-despliegue)
6. [Backend con Docker (self-hosted)](#backend-con-docker-self-hosted)
7. [Edge Functions](#edge-functions)
8. [Sorteos](#sorteos)
9. [Solución de problemas](#solución-de-problemas)
10. [Contribución](#contribución)

---

## Estructura del proyecto

| Ruta | Descripción |
| --- | --- |
| `src/` | Código del frontend (páginas, componentes, hooks, integración con Supabase). |
| `supabase/functions/` | Copia de trabajo de las Edge Functions. |
| `public/` | Archivos estáticos (`_redirects`, iconos PWA, `robots.txt`). |
| `dist/` | Resultado del build del frontend (generado, no versionado). |
| `../server/` | Infraestructura del backend self-hosted (Docker, Caddy, SQL, scripts). |

> El backend vive en un directorio hermano `../server` (fuera de este repositorio). Aquí solo se versiona el frontend y una copia de las Edge Functions.

---

## Requisitos

**Para el frontend**
- Node.js 18+ y npm.

**Para el backend**
- Servidor Linux con Docker y Docker Compose.
- Dominio (o subdominio) apuntando al servidor para HTTPS.
- Caddy para terminar TLS y enrutar los servicios.

Ejemplo de dominio usado en producción: `lunchppy.134-209-44-216.sslip.io`.

---

## Desarrollo local

```sh
git clone https://github.com/JoseMedinaG/almuerzos-mochi.git
cd almuerzos-mochi
cp .env.example .env   # completa las variables de Supabase
npm install
npm run dev
```

Scripts disponibles:

| Script | Descripción |
| --- | --- |
| `npm run dev` | Servidor de desarrollo de Vite. |
| `npm run build` | Build de producción en `dist/`. |
| `npm run preview` | Sirve localmente el build de `dist/`. |
| `npm run lint` | Ejecuta ESLint. |
| `npm test` | Ejecuta las pruebas (Vitest). |

---

## Variables de entorno

Los archivos `.env` y `.env.*` están **ignorados por Git**. Solo se versiona `.env.example`.

**Frontend** (`.env` en local, `.env.production` para el build):

| Variable | Descripción |
| --- | --- |
| `VITE_SUPABASE_URL` | URL del backend self-hosted (ej. `https://lunchppy.134-209-44-216.sslip.io`). |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Clave pública (anon key) del proyecto. |
| `VITE_SUPABASE_PROJECT_ID` | Identificador del proyecto (ej. `lunchppy`). |

**Backend** (`server/supabase/.env`, solo nombres):

- `POSTGRES_PASSWORD`, `JWT_SECRET`
- `ANON_KEY`, `SERVICE_ROLE_KEY`
- `SERVER_IP`, `SITE_URL`

Las Edge Functions reciben además, desde los contenedores:

- `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_ANON_KEY`
- `PUSH_NOTIFICATIONS_URL` (opcional; por defecto `http://lunchppy-fn-push-notifications:8000`)

> Nunca subas los `.env` reales al repositorio ni compartas `SERVICE_ROLE_KEY`.

---

## Frontend: build y despliegue

El frontend es una SPA con PWA. Se compila a archivos estáticos y se publica en cualquier hosting estático (Netlify, Vercel, Nginx/Caddy, etc.).

### 1. Compilar

```sh
npm run build
```

Esto genera `dist/` con el HTML, los assets y el service worker (`dist/sw.js`).

Asegúrate de que `.env.production` apunte al backend correcto antes de compilar:

```env
VITE_SUPABASE_URL=https://lunchppy.134-209-44-216.sslip.io
VITE_SUPABASE_PUBLISHABLE_KEY=<anon_key>
VITE_SUPABASE_PROJECT_ID=lunchppy
```

### 2. Publicar

Sube **el contenido** de `dist/` al hosting estático. Ejemplos:

```sh
# Netlify (si usas la CLI)
netlify deploy --prod --dir=dist

# O copiar a un servidor con Nginx/Caddy
scp -r dist/* root@<servidor>:/var/www/lunchppy/
```

Requisitos del hosting:

- Servir `index.html` como fallback para las rutas del SPA (history API). El archivo `public/_redirects` (`/*  /index.html  200`) cubre este caso en Netlify; en Nginx/Caddy configura el fallback equivalente.
- Servir por HTTPS (la PWA y el auth lo requieren).

### 3. Verificar

- Abre el sitio y comprueba que carga el menú y el login.
- Confirma en DevTools que `index.html` referencia el `assets/index-*.js` nuevo.
- Si usas PWA, tras desplegar puede quedar el service worker anterior en caché (ver [Solución de problemas](#solución-de-problemas)).

---

## Backend con Docker (self-hosted)

El backend corre en un servidor Linux con Docker. La infraestructura de referencia está en `../server` y en producción se monta bajo `/shareppy/lunchppy`.

### Contenedores

| Contenedor | Imagen / función |
| --- | --- |
| `lunchppy-db` | PostgreSQL 15 (datos de Supabase). |
| `lunchppy-auth` | GoTrue (autenticación). |
| `lunchppy-rest` | PostgREST (API REST sobre PostgreSQL). |
| `lunchppy-fn-push-notifications` | Edge Function de notificaciones push. |
| `lunchppy-fn-late-order-raffle` | Edge Function del re-sorteo por pedido tardío. |
| `pausas-caddy` | Caddy: HTTPS, CORS y proxy inverso hacia los servicios y funciones. |

### Rutas en el servidor

```
/shareppy/lunchppy/
├── docker-compose.yml
├── .env                      # variables del backend (no versionado)
├── init-db/                  # scripts de inicialización de la base
└── functions/
    ├── push-notifications/index.ts
    └── late-order-raffle/index.ts
```

### Endpoints públicos

Con el dominio de ejemplo `https://lunchppy.134-209-44-216.sslip.io`:

| Servicio | Ruta |
| --- | --- |
| REST (PostgREST) | `/rest/v1/` |
| Auth (GoTrue) | `/auth/v1/` |
| Edge Functions | `/functions/v1/<nombre>` |

Caddy enruta `/functions/v1/push-notifications` y `/functions/v1/late-order-raffle` a sus contenedores correspondientes y el resto a PostgREST. La configuración está en `server/Caddyfile`, incluyendo las cabeceras CORS permitidas (`accept`, `authorization`, `apikey`, `content-type`, `x-supabase-*`, `prefer`, `range`, etc.).

### Despliegue inicial

Desde tu máquina (WSL o Git Bash):

```bash
bash server/deploy-to-server.sh
```

O directamente en el servidor:

```bash
bash /tmp/lunchppy-deploy/setup.sh
```

El script crea la estructura de volúmenes, copia la configuración de Supabase, las Edge Functions y las migraciones.

### Migraciones SQL

Ejecutar en el servidor (con la base ya arriba):

```bash
docker exec -i lunchppy-db psql -U postgres -d postgres < server/migrate_admins.sql
docker exec -i lunchppy-db psql -U postgres -d postgres < server/migrate_nequi_winners.sql
docker exec -i lunchppy-db psql -U postgres -d postgres < server/fix_auth_nulls.sql
```

### Operación

```bash
# Estado de los servicios
docker ps --format '{{.Names}} | {{.Status}}'

# Reiniciar servicios
docker restart lunchppy-auth lunchppy-rest \
  lunchppy-fn-push-notifications lunchppy-fn-late-order-raffle

# Logs de una función
docker logs lunchppy-fn-late-order-raffle --tail 30
```

### Backup y restauración

```bash
# Backup de la base
docker exec lunchppy-db pg_dump -U postgres -Fc postgres > backup.dump

# Restaurar (script incluido)
bash server/restore-backup.sh /ruta/al/backup.dump
```

---

## Edge Functions

Las funciones corren en Deno y se montan dentro de sus contenedores. La copia versionada está en `supabase/functions/` y el espejo de despliegue en `server/lunchppy/functions/`.

Funciones disponibles:

- `push-notifications`: envía notificaciones push (acción `notify`).
- `late-order-raffle`: si un pedido entra después de que ya se sorteó el día, recalcula el sorteo incluyendo al nuevo pedido.

### Actualizar una función

1. Copia el `index.ts` actualizado al espejo `server/lunchppy/functions/<funcion>/`.
2. Súbelo al servidor y reinicia el contenedor:

```bash
scp server/lunchppy/functions/late-order-raffle/index.ts \
  root@<servidor>:/shareppy/lunchppy/functions/late-order-raffle/index.ts

ssh root@<servidor> "docker restart lunchppy-fn-late-order-raffle"
ssh root@<servidor> "docker logs lunchppy-fn-late-order-raffle --tail 30"
```

> No uses `supabase functions deploy` con este backend; es self-hosted y se actualiza por archivo + reinicio del contenedor.

### Probar una función

```bash
curl -X POST "https://lunchppy.134-209-44-216.sslip.io/functions/v1/late-order-raffle" \
  -H "Content-Type: application/json" \
  -H "apikey: <ANON_KEY>" \
  -d '{"orderId":"00000000-0000-0000-0000-000000000000"}'
```

Un `orderId` inexistente debe responder `404 {"error":"order not found"}`, lo que confirma que la función está viva y consultando la base.

---

## Sorteos

### Sorteo de recoger almuerzos

- Elige **1 persona** si hay 5 pedidos o menos, y **2 personas** si hay más de 5.
- Usa selección **ponderada** según el historial `app_config.pickup_raffle_history`:
  - nunca ha ganado → peso máximo (14),
  - ganó ayer → excluido (peso 0),
  - ganó esta misma semana → peso 1,
  - en otro caso → días desde su última victoria (1–14).
- Guarda los ganadores en `app_config.pickup_winners`.

### Sorteo Nequi

- Elige entre los clientes que pagan con Nequi ese día, usando selección **ponderada** (escala **1–7**) con el historial de la tabla `nequi_raffle_winners`:
  - nunca ha ganado → 7,
  - ganó ayer → excluido (0),
  - ganó esta misma semana → 1,
  - en otro caso → días desde su última victoria (1–7).
- Si todos quedan excluidos, se usa peso 1 como respaldo.
- Guarda el responsable actual en `app_config.nequi_raffle_winner` y el histórico en `nequi_raffle_winners` (máximo 14 registros, usado también en "Ver histórico").
- Si entra un **pedido tardío** pagando con Nequi, la función `late-order-raffle` vuelve a sortear con la misma ponderación.

### Tablas y claves usadas

| Recurso | Uso |
| --- | --- |
| `app_config` → `nequi_raffle_winner` | Ganador Nequi del día. |
| `app_config` → `pickup_winners` | Encargados de recoger del día. |
| `app_config` → `pickup_raffle_history` | Historial de recogidas (memoria temporal). |
| `nequi_raffle_winners` | Historial diario de responsables Nequi. |

---

## Solución de problemas

**El push a GitHub fue rechazado ("fetch first")**
El remoto tiene commits nuevos. Integra antes de subir:

```bash
git pull --rebase origin main
git push origin main
```

**Una Edge Function no responde o da error 500**
Revisa los logs y reinicia el contenedor:

```bash
docker logs lunchppy-fn-late-order-raffle --tail 50
docker restart lunchppy-fn-late-order-raffle
```

**Los cambios del frontend no se ven después de desplegar**
La PWA puede servir el bundle anterior desde el service worker:

- recarga forzada (Ctrl+F5), o
- DevTools → Application → Service Workers → *Update* / *Unregister*, o
- cierra todas las pestañas y vuelve a abrir.

**Errores de autenticación o datos vacíos en el frontend**
Verifica que `.env`/`.env.production` tengan la `VITE_SUPABASE_URL` y la `VITE_SUPABASE_PUBLISHABLE_KEY` correctas, y que el backend esté arriba (`docker ps`).

**Puerto/HTTPS**
Caddy es el único que expone 443; el resto de servicios no deben publicarse directamente.

---

## Contribución

1. Desarrolla localmente (`npm run dev`).
2. Antes de subir: `npm run build` y, si aplica, `npm test`.
3. Haz commit y push a `main`:

```bash
git add -A
git commit -m "Descripción del cambio"
git push origin main
```

Si tocas el backend, recuerda actualizar también `server/` y redesplegar la función o el servicio afectado.
