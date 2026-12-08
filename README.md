# Alfred Bio

Landing page pública de Alfred — AI Chief of Staff de Leo Araya.

## Propósito

Sitio estático que muestra el estado actual de Alfred, sus agentes, métricas y actividad reciente. Desplegado en GitHub Pages.

## Estructura

```
alfred-bio/
├── index.html          # Página principal
├── data.json           # Datos del sitio (editorial, a mano)
├── status.json         # Uptime + últimos runs (workflow propio, hoy deshabilitado)
├── labs.html           # Página de experimentos
├── bin/generate-status.php  # Script que regenera status.json
├── hooks/pre-commit     # htmlhint + guardas de secretos/PII
├── .github/workflows/  # deploy / lint / status-cron / lighthouse-ci
├── lighthouse-budget.json # Performance/SEO budgets
└── README.md
```

## Ownership y actualización

- **Contenido**: Actualizado por Alfred (agente IA) y revisado por Clevers Devs
- **data.json**: Editorial; lo actualiza una persona (no hay cron que lo regenere)
- **Deploy**: Automático vía GitHub Pages al hacer push a `main`
- **Dominio**: GitHub Pages (alfred.clevers.dev o agenciaingenium.github.io/alfred-bio)

## Datos sensibles

`data.json` contiene solo métricas públicas (leads, crons, uso de IA). No incluye emails, teléfonos ni identificadores personales.

El hook de pre-commit (`hooks/pre-commit`) valida automáticamente que `data.json`:

- Sea JSON válido.
- Tenga las claves requeridas (`updatedAt`, `stats`, `ai`, `activity`).
- No contenga emails ni teléfonos (regex).

Si querés añadir un nuevo campo, mantené la convención de exponer solo métricas agregadas y nunca PII (correos, teléfonos, IDs de clientes).

## Status

`status.json` se genera con `php bin/generate-status.php`. El workflow `status-cron.yml` lo
regenera cada 6 horas **solo cuando está habilitado**: hoy está deshabilitado a mano porque el commit
necesita un fine-grained PAT (`STATUS_PUSH_TOKEN`, contents: write sobre este repo) que saltee la
protección de `main`, y ese secret no está configurado. Ojo: el PAT no basta por sí solo — el usuario
dueño del token tiene que ser admin del repo o estar en la lista de bypass de la protección. Para
reactivarlo: crear el token, guardarlo como secret y correr `gh workflow enable status-cron.yml`.

`data.json`, en cambio, es contenido editorial y se actualiza a mano.

## Lighthouse CI

El audit de Lighthouse corre al hacer push a `main` (o a mano con `workflow_dispatch`), no en cada PR, contra `https://alfred.clevers.dev` con los budgets de `lighthouse-budget.json` (performance >= 85, accessibility/SEO/best-practices >= 90).

## Deploy

El deploy es automático al hacer push a `main`. El workflow `.github/workflows/deploy.yml` sube los archivos a GitHub Pages.

## Issues conocidas

- El CNAME fue eliminado; el sitio se sirve desde GitHub Pages por defecto
- Las imágenes deben mantenerse ligeras para no inflar el repo
