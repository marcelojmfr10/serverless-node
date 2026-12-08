# AGENTS.md — 10-serverless

Funciones serverless de Netlify, incluida notificación GitHub → Discord.

## Stack

- TypeScript 5.8.3
- Netlify Functions 3.1.3

## Comandos

Gestor de paquetes: `npm`.

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `tsnd --respawn --clear src/app.ts` |
| `npm run build` | `rimraf ./dist && tsc` |
| `npm start` | `npm run build && node dist/app.js` |
| `npm run netlify:dev` | `netlify functions:serve` |

## Estructura

| Ruta | Contenido |
|---|---|
| `netlify/functions/` | hello, variables, github-discord (`.mts`) |
| `src/app.ts` | Placeholder |

## Arquitectura

- Una función por carpeta; configuración por variables de entorno.

## Convenciones

- Función nueva en `netlify/functions/<nombre>/<nombre>.mts`.

## Precauciones

- `netlify:dev` requiere Netlify CLI instalado.
- Variables de entorno: `MY_IMPORTANT_VARIABLE`, `DISCORD_WEBHOOK_URL`. No versionar valores reales.

Más detalle en [README.md](./README.md).
