# 10-serverless

Funciones serverless de Netlify, incluida notificación GitHub → Discord.

## Stack

- TypeScript 5.8.3
- Netlify Functions 3.1.3

## Arquitectura

- Una función por carpeta; configuración por variables de entorno.

### Estructura

| Ruta | Contenido |
|---|---|
| `netlify/functions/` | hello, variables, github-discord (`.mts`) |
| `src/app.ts` | Placeholder |

## Puesta en marcha

```bash
npm install
cp .env.template .env   # completar valores
npm run dev
```

### Variables de entorno

Definidas a partir de `.env.template`:

- `MY_IMPORTANT_VARIABLE`
- `DISCORD_WEBHOOK_URL`

## Scripts

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `tsnd --respawn --clear src/app.ts` |
| `npm run build` | `rimraf ./dist && tsc` |
| `npm start` | `npm run build && node dist/app.js` |
| `npm run netlify:dev` | `netlify functions:serve` |

## Notas

- `netlify:dev` requiere Netlify CLI instalado.
