# Botfacilito Brand Guide

Guía de marca oficial de Botfacilito. Identidad, logo, paleta de colores, tipografía, tono de voz y variables CSS/Tailwind.

🌐 **Live:** [brand.botfacilito.com](https://brand.botfacilito.com)

## Stack

- HTML + CSS + vanilla JS
- Zero build step
- Deploy: Cloudflare Pages

## Estructura

```
├── index.html          # Brand guide (single page)
├── assets/             # Logo y recursos de marca
│   ├── logo.png        # Logo completo (wordmark + isotipo + tagline)
│   └── logo-icon.png   # Solo isotipo (para favicon, avatares)
├── CNAME               # brand.botfacilito.com
└── README.md
```

## Desarrollo local

Abrí `index.html` en el navegador. No necesita servidor ni build.

```bash
# Opcional: servidor local con Python
python3 -m http.server 8000
# o con Node
npx serve .
```

## Deploy

Push a `main` → Cloudflare Pages auto-deploy a [brand.botfacilito.com](https://brand.botfacilito.com).

## Assets disponibles

Los assets de marca se sirven desde `/assets/`. Cualquier persona del equipo puede descargarlos directo desde la página, click en el botón de descarga sobre cada logo.
