# CopyCoin — Landing

Sitio estático y multiidioma para un protocolo de swaps OTC trustless con Telegram Mini
App: landing de conversión + whitepaper técnico publicado en `/whitepaper/`.

## Stack

- **Astro 5** en modo `static` (SSG) — se sirve como HTML plano.
- **Tailwind CSS 4** vía `@tailwindcss/vite`, con tokens definidos en CSS (`@theme`).
- **SVGs nativos** (paths de Lucide) en vez de `lucide-react`, para no arrastrar React.
- **i18n nativo de Astro**: EN (raíz), ES, RU y ZH bajo prefijo.

## Comandos

| Comando           | Acción                                       |
| ----------------- | -------------------------------------------- |
| `npm install`     | Instala dependencias                         |
| `npm run dev`     | Servidor local en `localhost:4321`           |
| `npm run build`   | Build de producción en `./dist`              |
| `npm run preview` | Sirve el build para revisarlo antes de subir |

## Idiomas

| Idioma   | Ruta    | `lang` |
| -------- | ------- | ------ |
| English  | `/`     | `en`   |
| Español  | `/es/`  | `es`   |
| Русский  | `/ru/`  | `ru`   |
| 中文     | `/zh/`  | `zh-Hans` |

Todo el copy traducible vive en un único archivo, [`src/i18n/ui.ts`](src/i18n/ui.ts),
tipado con la interfaz `Dict`: si se añade una clave, TypeScript exige rellenarla en los
cuatro idiomas. Añadir un idioma nuevo son dos pasos: una entrada en `LOCALES` + su
diccionario, y sumarlo a `locales` en `astro.config.mjs`.

El H1 se modela como `parts` en lugar de un string con placeholder porque el acento de
color recae en una palabra distinta según el idioma y el orden sintáctico no coincide
(ES/RU anteponen el sustantivo, ZH lo pospone).

Cada página emite `hreflang` para las cuatro variantes más `x-default`; sin eso Google
las trata como contenido duplicado.

## Estructura

```
.
├── astro.config.mjs          # SSG, i18n, sitemap, Shiki, CSS inlineado
├── tsconfig.json             # strict + alias @/*
├── public/
│   ├── favicon.svg
│   ├── robots.txt
│   └── og-{en,es,ru,zh}.png  # ⚠️ pendientes: 1200x630 por idioma
└── src/
    ├── consts.ts             # datos no traducibles (marca, links externos)
    ├── content.config.ts     # colección `whitepaper`, un .md por idioma
    ├── content/whitepaper/
    │   └── es.md             # documento técnico (fuente original)
    ├── plugins/
    │   └── rehype-doc.mjs    # anclas, nº de sección y scroll en tablas
    ├── i18n/
    │   ├── ui.ts             # LOCALES + diccionarios de los 4 idiomas
    │   └── utils.ts          # t(), localePath(), langFromUrl()
    ├── styles/
    │   ├── global.css        # design tokens (@theme), base y utilidades
    │   └── prose.css         # tipografía de lectura larga + estilos de impresión
    ├── layouts/
    │   └── Layout.astro      # <head>, hreflang, OG/Twitter, skip-link
    ├── components/
    │   ├── Landing.astro     # composición de la landing
    │   ├── DocPage.astro     # composición del whitepaper
    │   ├── DocToc.astro      # índice: plegado en mobile, fijo en desktop
    │   ├── Icon.astro        # SVGs inline, 0 KB de JS
    │   ├── LangSwitcher.astro
    │   ├── TelegramButton.astro
    │   ├── Nav.astro
    │   ├── Hero.astro
    │   ├── TelegramMock.astro  # simulación del chat con el link de swap
    │   ├── HowItWorks.astro
    │   ├── Benefits.astro
    │   ├── FinalCTA.astro
    │   └── Footer.astro
    └── pages/
        ├── index.astro                 # landing EN en la raíz
        ├── whitepaper/index.astro      # whitepaper EN
        └── [lang]/
            ├── index.astro             # landing ES / RU / ZH
            └── whitepaper/index.astro  # whitepaper ES / RU / ZH
```

## El whitepaper

Vive en la colección `whitepaper`, con **un archivo markdown por idioma** cuyo `id` es el
código de idioma. Añadir una traducción es soltar `en.md` junto a `es.md`: la ruta ya
existe y el aviso de "solo disponible en español" desaparece solo.

Ahora mismo solo existe `es.md`. Las rutas `/whitepaper/`, `/ru/whitepaper/` y
`/zh/whitepaper/` sirven ese documento con la interfaz traducida y un aviso explícito.
Se optó por eso en lugar de traducir a toda prisa: es un documento de seguridad, y
traducir mal una frase como «esto **no** proporciona anonimato on-chain» perjudica
directamente a quien lo lea.

Detalles de la página:

- **Índice** generado desde los `headings` de la colección, no escrito a mano.
- **Barra de progreso** de lectura con `animation-timeline: scroll()` — CSS puro, 0 JS,
  y donde no está soportada simplemente no aparece.
- **Resaltado de sintaxis** con Shiki en build. Nada de resaltadores en cliente.
- **Diagramas en ASCII** con estilo propio en vez de Mermaid, que habría costado ~500 KB
  de JS y habría roto el 0-JS de todo el sitio.
- **Estilos de impresión**: `⌘P` produce un PDF legible en blanco y negro con las URLs
  de los enlaces externos expandidas.

## Tipografía y cobertura de glifos

Space Grotesk solo trae latin/latin-ext e Inter no cubre CJK, así que una sola pila con
fallback por glifo cubre los cuatro idiomas sin descargar fuentes extra:

- **Latin** → Space Grotesk (titulares) / Inter (texto).
- **Cirílico** → Inter. En ruso los titulares se fuerzan enteros a Inter vía
  `:lang(ru)`, porque si no un H1 como «OTC-свопы» mezclaba dos tipografías dentro de la
  misma palabra.
- **CJK** → fuente del sistema (PingFang SC, Microsoft YaHei…). Meter Noto Sans SC
  costaría megabytes y las nativas de cada SO se ven mejor en chino.

## Antes de publicar

1. **`src/consts.ts`** — sustituir los placeholders de `LINKS` (Telegram, X, GitHub,
   Docs) y `SITE.url` por los reales.
2. **`astro.config.mjs`** — actualizar `site` con el dominio de producción (afecta a
   canonical, hreflang y sitemap).
3. **`public/robots.txt`** — cambiar la URL del sitemap.
4. **`public/og-{lang}.png`** — faltan los cuatro archivos. Sin ellos las previews en X
   y Telegram salen sin imagen, que es justo de donde viene el tráfico de ads.

## Rendimiento

Build actual, con el CSS inlineado y **0 archivos JS** enviados al cliente:

| Página     | Peso            |
| ---------- | --------------- |
| Landing    | 15–16 KB gzip   |
| Whitepaper | 34–35 KB gzip   |

El whitepaper pesa más porque son 6.000 palabras con resaltado de sintaxis ya
renderizado; sigue siendo un único documento sin JS ni peticiones adicionales. El
selector de idioma y el índice plegable usan `<details>` nativo. Las fuentes son
variable woff2 self-hosted con `unicode-range`, así que el navegador solo descarga el
subset que necesita.

Si más adelante hace falta interactividad, añadir islands con `client:visible` para no
romper esta línea base.
# CopyCoin
# CopyCoin
# CopyCoin
