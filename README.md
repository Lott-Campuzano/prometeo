<p align="center"><img src="public/favicon.svg" width="88" height="88" alt="Prometeo" /></p>

# Prometeo

[English](#english) · [Español](#español) · [Live Site](https://prometeo-aid.vercel.app/)

---

<a id="english"></a>

## English

> A place to let go of what weighs on you.

**Live site:** <https://prometeo-aid.vercel.app/>

Prometeo is an **anonymous, ephemeral** space to vent. You walk in, write down what's weighing on you, and when you close the tab it's gone. No accounts, no passwords, no emails, no database, and no history.

It is not therapy and does not replace professional care. It is a place to let things out. If there is immediate danger, the app encourages calling emergency services and provides a reviewed, sourced list of crisis helplines by country.

The project is rewritten in **Astro 6** with vanilla HTML, CSS, and JavaScript, built to deploy on **Vercel**: all pages are prerendered and only the chat proxy runs as a serverless function.

### Table of contents

1. [Principles](#principles)
2. [Tech stack](#tech-stack)
3. [Getting started](#getting-started)
4. [Environment variables](#environment-variables)
5. [Deploying to Vercel](#deploying-to-vercel)
6. [Privacy](#privacy)
7. [Security](#security)
8. [Crisis helplines](#crisis-helplines)
9. [Interface, themes, and typography](#interface-themes-and-typography)
10. [Project structure and code documentation](#project-structure-and-code-documentation)
11. [Routes and request flow](#routes-and-request-flow)
12. [Testing](#testing)
13. [Accessibility](#accessibility)
14. [Known limitations](#known-limitations)
15. [Leaked key history](#leaked-key-history)
16. [License](#license)

### Principles

| Principle | How it's upheld |
| --- | --- |
| **Anonymous** | No sign-up, login, email, or user identifiers. |
| **Ephemeral** | The conversation lives only in the tab's memory. |
| **Zero trace** | No `localStorage`, `sessionStorage`, IndexedDB, cookies, or analytics. |
| **Zero third parties** | Fonts, CSS, JS, and data are all served same-origin. No Google Fonts, CDNs, or tracking pixels. |
| **Protected key** | The provider API key lives strictly on the server. The browser talks only to `/api/chat`. |
| **No database** | The proxy is *stateless*: each request sends its own history and nothing is stored. |
| **Real resources** | Helplines were checked and cite their sources; no made-up numbers. |

### Tech stack

- **Astro 6.4** (`output: 'static'`): prerendered HTML and zero framework JavaScript.
- **Vanilla JavaScript** for the chat, theme toggle, and crisis dialog.
- **Modern CSS** with custom properties, green→blue gradients, and `prefers-color-scheme`.
- **`@astrojs/vercel` 10** to turn `src/pages/api/chat.js` into a serverless function.
- Self-hosted **Poppins** (OFL license) for body text and system **Courier** for headings.
- **Node.js ≥ 22.12** (Astro 6 requirement; Vercel runs Node 22).

> Astro 7 requires Node ≥ 22.23.4. So the project stays compatible with Node 22.12–22.22 environments, Astro is pinned to 6.4.8 and can be upgraded once local dev and Vercel move to a newer runtime.

No React, Vue, Svelte, Tailwind, or client-side dependencies.

### Getting started

Requirements: Node.js 22.12+ and an OpenAI-compatible API key.

```bash
git clone https://github.com/Lott-Campuzano/prometeo.git
cd prometeo
npm install

cp .env.example .env
# edit .env and set your OPENAI_API_KEY

npm run dev
```

Open <http://localhost:4321>. The proxy runs at `http://localhost:4321/api/chat`.

Available scripts:

| Command | What it does |
| --- | --- |
| `npm run dev` | Astro dev server with hot reload. |
| `npm run build` | Builds the static site and Vercel function into `.vercel/output`. |
| `npm run check` | Alias for `npm run build` to validate the project. |
| `npm start` | Alias for `npm run dev`. |

> The Vercel adapter does not implement `astro preview`. To inspect the built output locally, run `npx vercel dev` or push a branch and open a Vercel *Preview* deployment.
>
> In development, Astro skips CSP headers because Vite injects inline CSS. The CSP is generated at build time and verified on deployment.

### Environment variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `OPENAI_API_KEY` | Yes | — | Provider key. Read on the server only. |
| `OPENAI_MODEL` | No | `gpt-4o-mini` | Model to call. |
| `OPENAI_BASE_URL` | No | `https://api.openai.com/v1` | For OpenAI-compatible providers. |
| `RATE_LIMIT_PER_MINUTE` | No | `20` | Requests per IP per minute per serverless instance. |

Astro loads `.env` automatically in development. On Vercel, set them under **Project → Settings → Environment Variables** for Production, Preview, and Development.

Never commit `.env` to the repository—`.gitignore` already excludes it.

### Deploying to Vercel

#### From the dashboard (recommended)

1. Push the repository to GitHub.
2. In Vercel, choose **Add New → Project** and import the repo.
3. Vercel detects Astro automatically. Verify:
   - **Framework Preset:** Astro
   - **Build Command:** `npm run build`
   - **Output Directory:** managed by the adapter (leave untouched)
   - **Node.js Version:** 22.x
4. Add `OPENAI_API_KEY` under **Environment Variables**.
5. Click **Deploy**.

The adapter writes `.vercel/output`, prerenders `/`, `/ayuda`, and `/404`, and deploys `/api/chat` as a Node.js serverless function (`maxDuration: 60`).

#### From the CLI

```bash
npm i -g vercel
vercel login
vercel link
vercel env add OPENAI_API_KEY
npm run build
vercel deploy --prebuilt --prod
```

#### Post-deploy checks

- `/` loads with zero requests to external domains (check the Network tab).
- `/ayuda` works even with JavaScript disabled.
- `/api/chat` without a configured key responds `503` with a clear message.
- Responses include the `Content-Security-Policy` header generated by Astro.
- Phone numbers open the dialer (`tel:`) on mobile.

### Privacy

| Area | How it's handled |
| --- | --- |
| Accounts | Don't exist. No sign-up, login, or email verification. |
| Conversation | Lives only in the `history` array inside `src/scripts/chat.js` in memory. |
| Browser storage | Zero `localStorage`, `sessionStorage`, IndexedDB, or cookies. |
| Server | No sessions, no database, no conversation cache. |
| AI provider | Sends `store: false` and only the minimal history needed to reply. |
| On close | `pagehide` clears in-memory history; reloading starts completely fresh. |
| Inactivity | After 20 minutes of inactivity, the conversation wipes itself. |
| Theme | Theme preference also lives only in memory; reload returns to system preference. |
| Tracking | No analytics, external fonts, third-party CDNs, or remote images. |
| Logs | The server never logs message content or the API key. |
| Rate limiting | Keeps only a short in-memory hash of the IP for 60 seconds. |

**The «Empezar de nuevo» ("Start over") button** wipes everything immediately. No trash bin, no undo.

#### Why isn't the theme saved?

Saving it to `localStorage` or a cookie would leave a persistent trace on the device. To keep the "zero trace" promise honest, the theme follows the system on load and the toggle only changes the current tab.

#### External links

Links to helpline sources, Find A Helpline, and the repository only open when you click them—no resources are fetched from those domains. Every page declares `no-referrer`, the API sets `Referrer-Policy: no-referrer`, and outbound links use `rel="noopener noreferrer"`.

### Security

- The API key **never** reaches the browser. Everything goes through `POST /api/chat`.
- The *system prompt* is enforced server-side; clients cannot replace it or inject `system` messages.
- Strict history validation: only `user`/`assistant` roles, non-empty text, max 2,000 characters per message, 24 turns per request, and 32 KB max body size.
- In-memory per-IP-hash rate limiting to protect the key from abuse.
- Same-origin verification using `Sec-Fetch-Site` and `Origin`.
- Requires `Content-Type: application/json`; errors return uncached JSON.
- Astro-generated CSP with script/style hashes, plus `default-src 'self'`, `connect-src 'self'`, `font-src 'self'`, `frame-ancestors 'none'`, and `object-src 'none'`. The Vercel adapter emits the header on prerendered pages.
- `X-Content-Type-Options: nosniff` and `Referrer-Policy: no-referrer` on API responses.
- Never uses `innerHTML` to render messages—`textContent` only.

> **Rate-limiting caveat:** because serverless functions can spin up multiple instances on Vercel, each instance keeps its own counter. Treat it as a *best-effort* guard rather than a global quota. If you need strict global quotas, add Vercel KV or Upstash (storing counters only, never conversations, and document it).

#### If CSP breaks something

Astro computes hashes for its own scripts and styles. If you add a new inline script, configure `security.csp` or move it to a module. Always check the browser console on the deployed build rather than `npm run dev`.

### Crisis helplines

Data lives in `src/data/crisis-lines.json` and is rendered at build time—nothing is fetched in the browser.

- **Navbar button:** on `/` opens a native `<dialog>` with search and country detection via `navigator.language`.
- **Standalone page:** `/ayuda` works without JavaScript and shows sources, review date, and the emergency notice.
- **Coverage:** Americas, Europe, Asia, Africa, and Oceania, with emergency numbers and mental health support lines.
- **Last reviewed:** November 24, 2026.
- **Global sources:** Find A Helpline, Wikipedia's list of suicide crisis lines, and the WHO. Each country can also include an official `source` URL.

#### Updating a number

1. Edit `src/data/crisis-lines.json`.
2. Each country entry follows this shape:

```json
{
  "code": "MX",
  "name": "México",
  "region": "América",
  "source": "https://www.gob.mx/salud/conasama",
  "emergency": [{ "label": "Emergencias", "number": "911" }],
  "lines": [
    {
      "name": "Línea de la Vida",
      "number": "800 911 2000",
      "note": "24 h · CONASAMA"
    }
  ]
}
```

3. Optional fields:
   - `source`: official URL displayed with the source icon.
   - `mode: "sms"`: renders an `sms:` link instead of `tel:` (for example, Shout in the UK).
4. Update `reviewed` (ISO date) and `reviewedLabel` (display text).
5. Run `npm run build` and check `/ayuda`.

**Safety rules:** never invent numbers, never add unverified lines, and always keep an emergency number for each country. If a helpline doesn't answer, the UI advises calling emergency services or checking Find A Helpline. Numbers change—the review date and sources are part of the product, not decoration.

### Interface, themes, and typography

- **Wordmark:** plain "Prometeo" text in Courier—no flame icons or fire imagery.
- **Gradient:** emerald green → blue across the background, buttons, and accent text, with two soft green/blue background halos.
- **Themes:** light, dark, and automatic (`prefers-color-scheme`), cycled via the navbar toggle using `data-theme` + `color-scheme`.
- **Typography:** self-hosted Poppins (400/500/600) for body copy; system Courier for headings, wordmark, figures, and labels. Zero third-party font requests.
- **Reset button:** «Empezar de nuevo» (formerly «Nuevo fuego»).
- **Empty states:** the initial empty state is rendered by Astro and cloned on reset rather than rebuilding HTML by hand.
- **Dialog:** native `<dialog>`, closes with `Esc`, backdrop click, or button; accent- and case-insensitive search; shows a "Parece que estás en…" banner when the browser locale includes a region.

### Project structure and code documentation

```text
prometeo/
├── astro.config.mjs          # Astro + Vercel + CSP + static output
├── .nvmrc                    # Node 22 for nvm/fnm
├── package.json
├── .env.example
├── public/
│   ├── favicon.svg           # Monogram P with green→blue gradient
│   └── fonts/
│       ├── poppins-400.woff2
│       ├── poppins-500.woff2
│       ├── poppins-600.woff2
│       └── OFL.txt
└── src/
    ├── config.js             # Brand, chat limits, and starter prompts
    ├── data/
    │   └── crisis-lines.json # Reviewed crisis helpline data
    ├── layouts/
    │   └── BaseLayout.astro  # <html>, metadata, fonts, header, and footer
    ├── pages/
    │   ├── index.astro       # Landing + chat + crisis dialog
    │   ├── ayuda.astro       # Full crisis helplines page
    │   ├── 404.astro
    │   └── api/
    │       └── chat.js       # Serverless endpoint (prerender = false)
    ├── lib/
    │   ├── prometeo.js       # Prompt, validation, rate limit, and proxy
    │   ├── crisis.js         # Grouping, tel: links, and search helpers
    │   └── text.js           # Text normalization
    ├── components/
    │   ├── Header.astro
    │   ├── Footer.astro
    │   ├── ThemeToggle.astro
    │   ├── Icon.astro
    │   ├── Chat.astro
    │   ├── CrisisDialog.astro
    │   └── CrisisList.astro
    ├── scripts/
    │   ├── chat.js           # In-memory conversation + dialog logic
    │   └── theme.js          # In-memory auto/light/dark theme toggle
    └── styles/
        └── global.css        # Tokens, themes, components, and responsive rules
```

#### Key files and responsibilities

| File | Responsibility |
| --- | --- |
| `src/pages/api/chat.js` | Declares `prerender = false` and delegates to `handleChat`. |
| `src/lib/prometeo.js` | `SYSTEM_PROMPT`, `sanitizeHistory`, `isSameOrigin`, `checkRateLimit`, `handleChat`. |
| `src/lib/crisis.js` | `groupByRegion`, `telHref`, `countrySearchText`; imports JSON at build time. |
| `src/lib/text.js` | `normalize`: strips accents and case for search. |
| `src/scripts/chat.js` | `initChat` (sending, clearing, inactivity timeout) and `initCrisisDialog` (open, filter, locale detection). |
| `src/scripts/theme.js` | `auto → light → dark` cycle; never touches storage. |
| `src/components/CrisisList.astro` | Renders countries, emergency numbers, and `tel:`/`sms:` links. |
| `src/data/crisis-lines.json` | Single source of truth for crisis helplines. |

#### Conventions

- Source files include Spanish comments explaining *why*, not just *what*.
- Astro components output HTML; interactivity lives in `src/scripts`.
- Never pass user data to `innerHTML`.
- UI copy is in Spanish, keeping a warm, grounded tone free of clinical jargon.
- Chat limits are shared between client and server via `src/config.js`.

### Routes and request flow

| Route | Type | Description |
| --- | --- | --- |
| `/` | Static | Chat, landing, and crisis dialog. |
| `/ayuda` | Static | Full crisis helplines directory and sources. |
| `/api/chat` | Serverless `POST` | Stateless proxy to the LLM provider. |
| `/404` | Static | Not found page. |

Chat request flow:

1. The browser pushes the message into the in-memory `history` array.
2. `fetch('/api/chat', { credentials: 'omit', cache: 'no-store' })` sends only the last 24 turns.
3. The endpoint verifies origin, rate limit, content type, and payload size, then sanitizes history.
4. The server prepends the *system prompt* and calls the provider with `store: false`.
5. Returns `{ reply }`; the client inserts it with `textContent`.
6. Closing the tab, reloading, clicking «Empezar de nuevo», or 20 minutes of inactivity erases everything.

### Testing

#### Build and syntax check

```bash
npm run build
```

Should exit cleanly and emit `.vercel/output`.

#### Development checks

```bash
npm run dev
```

Verify:

- Sending a message with an API key configured.
- Clicking «Empezar de nuevo» restores the empty state.
- Reloading leaves nothing behind.
- Opening «Líneas de ayuda»: search, `tel:` links, closing with `Esc`.
- Cycling the theme three times and reloading resets to auto.
- Opening `/ayuda` with JavaScript disabled.
- Confirming zero requests to external domains.

#### Without an API key (expected response)

```bash
curl -i -X POST http://localhost:4321/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"hola"}]}'
```

Must return `503` with a clear message and no internal error details.

#### With a mock provider

Point `OPENAI_BASE_URL` at a local server implementing `POST /v1/chat/completions` returning:

```json
{ "choices": [{ "message": { "content": "Respuesta de prueba" } }] }
```

This lets you test the entire flow without spending tokens or using a live key.

### Accessibility

- Semantic HTML, one `<h1>` per page, consistent heading hierarchy.
- Skip-to-content link, `aria-live` on the chat log, and accessible labels on every control.
- Native `<dialog>` with focus trapping and `Esc` to close.
- `tel:` links carry descriptive `aria-label` values naming both the helpline and number.
- High contrast in both light and dark themes, visible focus rings, and `prefers-reduced-motion` support.
- `/ayuda` works completely without JavaScript.

### Known limitations

- Rate limiting is per serverless instance in memory, not a global quota.
- The AI provider receives the conversation in order to respond. Even though `store: false` is sent, retention depends on the provider's policy—pick one you trust.
- Detected country relies on browser language and may guess wrong; search and the full list are always accessible.
- Helpline numbers can change over time. Review dates and sources are shown prominently, but there is no automated verification.
- Theme preference intentionally does not persist across reloads for privacy.
- The prerendered homepage may be cached by Vercel's CDN (it holds no personal data). API responses always send `Cache-Control: no-store`.
- `npm audit` flags `sharp` advisories in Astro 6's dependency tree. This site doesn't process images (the favicon is SVG and the image service is disabled), so `sharp` isn't bundled in the deployed function (3 MB vs. 20 MB with the default service). Moving to Astro 7 requires Node ≥ 22.23.4.

### Leaked key history

An older version of this project hardcoded an API key directly inside `js/funciones.js` and committed it to Git history. **If that key was ever live, revoke it immediately** at <https://platform.openai.com/api-keys> and generate a new one—deleting it in a later commit does not remove it from Git history.

This version contains no keys in the repository. `.env` is gitignored and the key is read strictly server-side from `process.env`.

### Documentation & Technical Help

- **Full manual (Getting Started → Troubleshooting):** [`docs/DOCUMENTACION.md`](docs/DOCUMENTACION.md)
- **Technical Help page:** <https://prometeo-aid.vercel.app/soporte> *(mental-health crisis hotlines remain strictly at `/ayuda`)*
- **Technical Contact (only official channels):**
  - Open a GitHub Issue: <https://github.com/Lott-Campuzano/prometeo/issues/new>
  - Email: <mailto:lott-campuzano@proton.me> (`lott-campuzano@proton.me`)

### License

Code: **CC0 1.0 Universal**. See [`LICENSE`](LICENSE).

Poppins typeface: **SIL Open Font License 1.1**. See [`public/fonts/OFL.txt`](public/fonts/OFL.txt).

Crisis helpline data belongs to its original sources, cited both in the app and in [`src/data/crisis-lines.json`](src/data/crisis-lines.json).

---

<a id="español"></a>

## Español

> Un lugar para soltar lo que pesa.

**Sitio en vivo:** <https://prometeo-aid.vercel.app/>

Prometeo es un espacio **anónimo y efímero** para desahogarse. Entras, escribes lo que te pesa, y cuando cierras la pestaña se va. Sin cuentas, sin contraseñas, sin correos, sin base de datos y sin historial.

No es terapia ni sustituye la atención profesional. Es un lugar para soltar. Si hay peligro inmediato, la aplicación invita a llamar a emergencias y ofrece una lista de líneas de ayuda por país, revisada y con fuentes.

El proyecto está reescrito en **Astro 6** con HTML, CSS y JavaScript vainilla, y está preparado para desplegarse en **Vercel**: las páginas se prerenderizan y solo el proxy del chat se ejecuta como función serverless.

### Índice

1. [Principios](#principios)
2. [Stack](#stack)
3. [Puesta en marcha](#puesta-en-marcha)
4. [Variables de entorno](#variables-de-entorno)
5. [Despliegue en Vercel](#despliegue-en-vercel)
6. [Privacidad](#privacidad)
7. [Seguridad](#seguridad)
8. [Líneas de ayuda](#líneas-de-ayuda)
9. [Interfaz, temas y tipografía](#interfaz-temas-y-tipografía)
10. [Estructura y documentación del código](#estructura-y-documentación-del-código)
11. [Rutas y flujo de una petición](#rutas-y-flujo-de-una-petición)
12. [Pruebas](#pruebas)
13. [Accesibilidad](#accesibilidad)
14. [Limitaciones conocidas](#limitaciones-conocidas)
15. [Historial de la clave filtrada](#historial-de-la-clave-filtrada)
16. [Licencia](#licencia)

### Principios

| Principio | Cómo se cumple |
| --- | --- |
| **Anónimo** | No hay registro, login, correo ni identificadores de usuario. |
| **Efímero** | La conversación vive solo en la memoria de la pestaña. |
| **Sin rastro** | Cero `localStorage`, `sessionStorage`, IndexedDB, cookies o analítica. |
| **Sin terceros** | Fuentes, CSS, JS y datos se sirven desde el mismo origen. No hay Google Fonts, CDNs ni píxeles. |
| **Clave protegida** | La clave del proveedor vive solo en el servidor. El navegador habla con `/api/chat`. |
| **Sin base de datos** | El proxy es *stateless*: cada petición lleva su propio historial y no se guarda nada. |
| **Con recursos reales** | Las líneas de ayuda se revisaron y citan fuentes; no son números inventados. |

### Stack

- **Astro 6.4** (`output: 'static'`): HTML prerenderizado y cero JavaScript de framework.
- **JavaScript vainilla** para el chat, el tema y el diálogo de ayuda.
- **CSS moderno** con variables, gradientes verde→azul y `prefers-color-scheme`.
- **`@astrojs/vercel` 10** para convertir `src/pages/api/chat.js` en una función serverless.
- **Poppins** autoalojada (licencia OFL) para el texto y **Courier** del sistema para los títulos.
- **Node.js ≥ 22.12** (requisito de Astro 6; Vercel usa Node 22).

> Astro 7 pide Node ≥ 22.23.4. Para que el proyecto funcione también en entornos con Node 22.12–22.22, se fija Astro 6.4.8. Actualizar es posible cuando el entorno de desarrollo y Vercel usen una versión más reciente.

No hay React, Vue, Svelte, Tailwind ni dependencias de cliente.

### Puesta en marcha

Requisitos: Node.js 22.12 o superior y una clave de API compatible con OpenAI.

```bash
git clone https://github.com/Lott-Campuzano/prometeo.git
cd prometeo
npm install

cp .env.example .env
# edita .env y escribe tu OPENAI_API_KEY

npm run dev
```

Abre <http://localhost:4321>. El proxy funciona en `http://localhost:4321/api/chat`.

Comandos disponibles:

| Comando | Qué hace |
| --- | --- |
| `npm run dev` | Servidor de desarrollo de Astro con recarga en caliente. |
| `npm run build` | Genera el sitio estático y la función de Vercel en `.vercel/output`. |
| `npm run check` | Alias de `npm run build` para validar el proyecto. |
| `npm start` | Alias de `npm run dev`. |

> El adaptador de Vercel no implementa `astro preview`. Para revisar el resultado en local usa `npx vercel dev`, o sube una rama y abre el despliegue de *Preview* de Vercel.
>
> En desarrollo, Astro no aplica la CSP porque Vite inyecta el CSS en línea. La CSP se genera en el build y se comprueba en el despliegue.

### Variables de entorno

| Variable | Obligatoria | Por defecto | Descripción |
| --- | --- | --- | --- |
| `OPENAI_API_KEY` | Sí | — | Clave del proveedor. Solo se lee en el servidor. |
| `OPENAI_MODEL` | No | `gpt-4o-mini` | Modelo a usar. |
| `OPENAI_BASE_URL` | No | `https://api.openai.com/v1` | Para proveedores compatibles. |
| `RATE_LIMIT_PER_MINUTE` | No | `20` | Peticiones por IP y minuto y por instancia. |

Astro carga `.env` automáticamente en desarrollo. En Vercel se configuran en **Project → Settings → Environment Variables** para Production, Preview y Development.

Nunca subas `.env` al repositorio. `.gitignore` ya lo excluye.

### Despliegue en Vercel

#### Desde el panel (recomendado)

1. Sube el repositorio a GitHub.
2. En Vercel, **Add New → Project** e importa el repositorio.
3. Vercel detecta Astro. Comprueba:
   - **Framework Preset:** Astro
   - **Build Command:** `npm run build`
   - **Output Directory:** se gestiona con el adaptador (no lo cambies)
   - **Node.js Version:** 22.x
4. Añade `OPENAI_API_KEY` en **Environment Variables**.
5. Pulsa **Deploy**.

El adaptador genera `.vercel/output`, prerenderiza `/`, `/ayuda` y `/404`, y publica `/api/chat` como función Node.js. La configuración incluye `maxDuration: 60`.

#### Desde la CLI

```bash
npm i -g vercel
vercel login
vercel link
vercel env add OPENAI_API_KEY
npm run build
vercel deploy --prebuilt --prod
```

#### Comprobaciones después del despliegue

- `/` debe cargar sin peticiones a dominios externos (revisa la pestaña Network).
- `/ayuda` debe funcionar incluso con JavaScript desactivado.
- `/api/chat` sin clave debe responder `503` con un mensaje claro.
- La respuesta debe incluir la cabecera `Content-Security-Policy` generada por Astro.
- Los números de teléfono deben abrir el marcador (`tel:`) en el móvil.

### Privacidad

| Qué | Cómo |
| --- | --- |
| Cuentas | No existen. No hay registro, login ni verificación por correo. |
| Conversación | Vive solo en el array `history` de `src/scripts/chat.js`, en memoria. |
| Almacenamiento del navegador | Cero `localStorage`, `sessionStorage`, IndexedDB o cookies. |
| Servidor | Sin sesiones, sin base de datos, sin caché de conversaciones. |
| Proveedor de IA | Se envía `store: false` y solo el historial mínimo para responder. |
| Al cerrar | `pagehide` borra el historial en memoria; al recargar todo empieza de cero. |
| Inactividad | A los 20 minutos sin actividad la conversación se borra sola. |
| Tema | La preferencia de tema también vive solo en memoria: al recargar vuelve al sistema. |
| Rastreo | Sin analítica, sin fuentes externas, sin CDNs de terceros, sin imágenes remotas. |
| Logs | El servidor no registra el contenido de los mensajes ni la clave. |
| Límite de peticiones | Solo se guarda en memoria un hash corto de la IP durante 60 segundos. |

**El botón «Empezar de nuevo»** borra todo al instante. No hay papelera ni forma de recuperarlo.

#### ¿Por qué el tema no se guarda?

Guardarlo en `localStorage` o en una cookie dejaría un rastro persistente en el dispositivo. Para mantener la promesa de «sin rastro», el tema es automático al cargar y el interruptor solo cambia el estado de la pestaña actual.

#### Enlaces externos

Los enlaces a fuentes, a Find A Helpline y al repositorio solo se abren cuando la persona hace clic. No se cargan recursos de esos dominios. Todas las páginas declaran `no-referrer`, la API responde con `Referrer-Policy: no-referrer` y los enlaces externos usan `rel="noopener noreferrer"`.

### Seguridad

- La clave **nunca** llega al navegador. Todo pasa por `POST /api/chat`.
- El *system prompt* se impone en el servidor; el cliente no puede sustituirlo ni inyectar mensajes con rol `system`.
- Validación estricta del historial: solo roles `user`/`assistant`, texto no vacío, 2.000 caracteres por mensaje, 24 turnos por petición y 32 KB de cuerpo máximo.
- Límite de peticiones en memoria por IP hasheada para proteger la clave del abuso.
- Comprobación de mismo origen con `Sec-Fetch-Site` y `Origin`.
- `Content-Type: application/json` obligatorio; respuestas de error en JSON y sin caché.
- CSP generada por Astro con hashes de scripts y estilos, más `default-src 'self'`, `connect-src 'self'`, `font-src 'self'`, `frame-ancestors 'none'` y `object-src 'none'`. El adaptador de Vercel escribe la cabecera para las páginas prerenderizadas.
- `X-Content-Type-Options: nosniff` y `Referrer-Policy: no-referrer` en las respuestas del API.
- No se usa `innerHTML` para pintar mensajes: solo `textContent`.

> **Límite del rate limiting:** al ser funciones serverless, Vercel puede tener varias instancias y cada una lleva su propio contador. Es una barrera *best-effort*, no una cuota global. Si necesitas una cuota estricta, añade Vercel KV o Upstash; eso implicaría almacenar contadores (no conversaciones) y debe documentarse.

#### Si algo falla en la CSP

Astro calcula los hashes de sus propios scripts y estilos. Si añades un script inline nuevo, usa la configuración de `security.csp` o muévelo a un módulo. Revisa la consola del navegador en el despliegue, no en `npm run dev`.

### Líneas de ayuda

Los datos están en `src/data/crisis-lines.json` y se renderizan en el build. No se descargan en el navegador.

- **Botón del navbar:** en `/` abre un `<dialog>` nativo con búsqueda y detección del país según `navigator.language`.
- **Página completa:** `/ayuda` funciona sin JavaScript y muestra fuentes, fecha de revisión y el aviso de emergencia.
- **Cobertura:** América, Europa, Asia, África y Oceanía, con números de emergencia y líneas de apoyo psicológico.
- **Fecha de revisión:** 24 de noviembre de 2026.
- **Fuentes globales:** Find A Helpline, la lista de líneas de crisis de Wikipedia y la OMS. Cada país puede incluir un enlace oficial en el campo `source`.

#### Cómo actualizar un número

1. Edita `src/data/crisis-lines.json`.
2. Cada país tiene esta forma:

```json
{
  "code": "MX",
  "name": "México",
  "region": "América",
  "source": "https://www.gob.mx/salud/conasama",
  "emergency": [{ "label": "Emergencias", "number": "911" }],
  "lines": [
    {
      "name": "Línea de la Vida",
      "number": "800 911 2000",
      "note": "24 h · CONASAMA"
    }
  ]
}
```

3. Campos opcionales:
   - `source`: enlace oficial que se muestra con el icono de fuente.
   - `mode: "sms"`: el número se enlaza con `sms:` en lugar de `tel:` (por ejemplo, Shout en Reino Unido).
4. Actualiza `reviewed` (ISO) y `reviewedLabel` (texto visible).
5. Ejecuta `npm run build` y revisa `/ayuda`.

**Reglas de seguridad:** no inventes números, no pongas líneas sin verificar y mantén siempre un número de emergencias por país. Si una línea no responde, la interfaz recomienda llamar a emergencias o consultar Find A Helpline. Los números pueden cambiar: la fecha de revisión y las fuentes son parte del producto, no un adorno.

### Interfaz, temas y tipografía

- **Marca:** solo el texto «Prometeo» en Courier. No hay icono de llama ni imágenes de fuego.
- **Degradado:** verde esmeralda → azul, tanto en el fondo como en los botones y el texto destacado. El fondo tiene dos halos suaves, uno verde y otro azul.
- **Temas:** claro, oscuro y automático. El automático sigue `prefers-color-scheme`; el interruptor del navbar cicla entre los tres estados y se apoya en `data-theme` + `color-scheme`.
- **Tipografía:** Poppins (400/500/600) para el texto; Courier del sistema para títulos, marca, cifras y etiquetas. No se descarga ninguna fuente de terceros.
- **Botón de reinicio:** «Empezar de nuevo» (antes «Nuevo fuego»).
- **Estados vacíos:** el bloque inicial se renderiza en Astro y el cliente lo clona al borrar, sin reconstruir HTML a mano.
- **Diálogo:** `<dialog>` nativo, cierre con `Esc`, clic en el fondo o botón; búsqueda sin acentos y sin mayúsculas; banner «Parece que estás en…» si el idioma del navegador incluye región.

### Estructura y documentación del código

```text
prometeo/
├── astro.config.mjs          # Astro + Vercel + CSP + salida estática
├── .nvmrc                     # Node 22 para nvm/fnm
├── package.json
├── .env.example
├── public/
│   ├── favicon.svg           # Monograma P con degradado verde→azul
│   └── fonts/
│       ├── poppins-400.woff2
│       ├── poppins-500.woff2
│       ├── poppins-600.woff2
│       └── OFL.txt
└── src/
    ├── config.js             # Marca, límites del chat e ideas iniciales
    ├── data/
    │   └── crisis-lines.json # Datos revisados de líneas de ayuda
    ├── layouts/
    │   └── BaseLayout.astro  # <html>, metadatos, fuentes, cabecera y pie
    ├── pages/
    │   ├── index.astro       # Portada + chat + diálogo
    │   ├── ayuda.astro       # Página completa de líneas de ayuda
    │   ├── 404.astro
    │   └── api/
    │       └── chat.js       # Endpoint serverless (prerender = false)
    ├── lib/
    │   ├── prometeo.js       # Prompt, validación, rate limit y proxy
    │   ├── crisis.js         # Agrupación, enlaces tel: y búsqueda
    │   └── text.js           # Normalización de texto
    ├── components/
    │   ├── Header.astro
    │   ├── Footer.astro
    │   ├── ThemeToggle.astro
    │   ├── Icon.astro
    │   ├── Chat.astro
    │   ├── CrisisDialog.astro
    │   └── CrisisList.astro
    ├── scripts/
    │   ├── chat.js           # Conversación en memoria + diálogo
    │   └── theme.js          # Tema automático/claro/oscuro en memoria
    └── styles/
        └── global.css        # Tokens, temas, componentes y responsive
```

#### Archivos clave y responsabilidades

| Archivo | Responsabilidad |
| --- | --- |
| `src/pages/api/chat.js` | Declara `prerender = false` y delega en `handleChat`. |
| `src/lib/prometeo.js` | `SYSTEM_PROMPT`, `sanitizeHistory`, `isSameOrigin`, `checkRateLimit`, `handleChat`. |
| `src/lib/crisis.js` | `groupByRegion`, `telHref`, `countrySearchText`; importa el JSON en build. |
| `src/lib/text.js` | `normalize`: quita acentos y mayúsculas para la búsqueda. |
| `src/scripts/chat.js` | `initChat` (envío, borrado, inactividad) e `initCrisisDialog` (apertura, filtro, país detectado). |
| `src/scripts/theme.js` | Ciclo `auto → light → dark`; nunca escribe en almacenamiento. |
| `src/components/CrisisList.astro` | Renderiza países, emergencias y líneas con enlaces `tel:`/`sms:`. |
| `src/data/crisis-lines.json` | Fuente única de verdad de las líneas de ayuda. |

#### Convenciones

- Todos los archivos llevan comentarios en español explicando el porqué, no solo el qué.
- Los componentes de Astro renderizan HTML; la interactividad está en `src/scripts`.
- No se usa `innerHTML` con datos del usuario.
- Los textos visibles están en español; el tono es cercano y sin jerga clínica.
- Los límites del chat se comparten entre cliente y servidor desde `src/config.js`.

### Rutas y flujo de una petición

| Ruta | Tipo | Descripción |
| --- | --- | --- |
| `/` | Estática | Chat, portada y diálogo de ayuda. |
| `/ayuda` | Estática | Líneas de ayuda completas y fuentes. |
| `/api/chat` | Serverless `POST` | Proxy al proveedor. Sin estado. |
| `/404` | Estática | Página no encontrada. |

Flujo del chat:

1. El navegador guarda el mensaje en el array `history` (memoria).
2. `fetch('/api/chat', { credentials: 'omit', cache: 'no-store' })` envía solo los últimos 24 turnos.
3. El endpoint comprueba origen, límite, tipo y tamaño; valida el historial.
4. El servidor añade el *system prompt* y llama al proveedor con `store: false`.
5. Devuelve `{ reply }`; el cliente lo pinta con `textContent`.
6. Al cerrar, recargar, pulsar «Empezar de nuevo» o pasar 20 minutos sin actividad, se borra.

### Pruebas

#### Build y comprobación de sintaxis

```bash
npm run build
```

Debe terminar sin errores y generar `.vercel/output`.

#### Desarrollo

```bash
npm run dev
```

Prueba:

- Enviar un mensaje con la clave configurada.
- Pulsar «Empezar de nuevo» y comprobar que el estado vacío vuelve.
- Recargar: no debe quedar nada.
- Abrir «Líneas de ayuda»: búsqueda, enlace `tel:`, cierre con `Esc`.
- Cambiar el tema tres veces y recargar: vuelve al automático.
- Abrir `/ayuda` con JavaScript desactivado.
- Revisar que no hay peticiones a dominios externos.

#### Sin clave (respuesta esperada)

```bash
curl -i -X POST http://localhost:4321/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"hola"}]}'
```

Debe devolver `503` con un mensaje claro y sin exponer detalles internos.

#### Con un proveedor simulado

Puedes apuntar `OPENAI_BASE_URL` a un servidor local que implemente `POST /v1/chat/completions` y devuelva:

```json
{ "choices": [{ "message": { "content": "Respuesta de prueba" } }] }
```

Así se prueba el flujo completo sin gastar tokens ni usar la clave real.

### Accesibilidad

- HTML semántico, un solo `<h1>` por página y jerarquía de encabezados coherente.
- Enlace «Saltar al contenido», `aria-live` en el registro del chat y etiquetas en todos los controles.
- Diálogo nativo con trampa de foco y cierre con `Esc`.
- Enlaces `tel:` con `aria-label` que incluyen el nombre de la línea y el número.
- Contraste alto en ambos temas, foco visible y soporte de `prefers-reduced-motion`.
- La página `/ayuda` no depende de JavaScript.

### Limitaciones conocidas

- El límite de peticiones es por instancia y en memoria; no es una cuota global.
- El proveedor recibe la conversación para responder. Aunque se envía `store: false`, la política de retención del proveedor depende de él; usa uno de confianza.
- El país detectado depende del idioma del navegador y puede fallar. La búsqueda y la lista completa siempre están disponibles.
- Los números de ayuda cambian. La fecha de revisión y las fuentes están visibles, pero no hay verificación automática.
- El tema no persiste entre recargas por decisión de privacidad.
- La página principal prerenderizada puede ser cacheada por la CDN de Vercel; no contiene datos personales. Las respuestas del API sí llevan `Cache-Control: no-store`.
- `npm audit` marca avisos de `sharp` en la cadena de Astro 6. Este sitio no procesa imágenes: el favicon es un SVG y el servicio de imágenes está desactivado, así que `sharp` no se incluye en la función desplegada (3 MB frente a 20 MB con el servicio por defecto). Actualizar a Astro 7 requiere Node ≥ 22.23.4.

### Historial de la clave filtrada

La versión anterior de este proyecto tenía una clave de API escrita directamente en `js/funciones.js` y en el historial de Git. **Si esa clave fue real, revócala ahora** en <https://platform.openai.com/api-keys> y genera una nueva. Borrarla del código no basta: cualquiera puede leerla en el historial.

Esta versión no contiene claves en el repositorio. `.env` está ignorado y la clave solo se lee en el servidor desde `process.env`.

### Documentación y Ayuda técnica

- **Manual completo (Getting Started → Problemas y soluciones):** [`docs/DOCUMENTACION.md`](docs/DOCUMENTACION.md)
- **Página de ayuda técnica:** <https://prometeo-aid.vercel.app/soporte> *(las líneas de ayuda emocional siguen exclusivamente en `/ayuda`)*
- **Contacto técnico (únicos medios oficiales):**
  - Abrir un Issue en GitHub: <https://github.com/Lott-Campuzano/prometeo/issues/new>
  - Correo electrónico: <mailto:lott-campuzano@proton.me> (`lott-campuzano@proton.me`)

### Licencia

Código: **CC0 1.0 Universal**. Ver [`LICENSE`](LICENSE).

Tipografía Poppins: **SIL Open Font License 1.1**. Ver [`public/fonts/OFL.txt`](public/fonts/OFL.txt).

Los datos de líneas de ayuda pertenecen a sus fuentes originales; se citan en la aplicación y en [`src/data/crisis-lines.json`](src/data/crisis-lines.json).
