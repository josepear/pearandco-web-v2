# Pear&co — Versión B · Editorial

Alternativa de diseño para la web de **Pear&co**. La versión anterior (neón, oscura y más experimental) sigue disponible en `pearandco-web`; esta propuesta apuesta por una dirección editorial, luminosa y sobria.

- **Preview:** https://josepear.github.io/pearandco-web-v2/
- **Producción prevista:** https://pearandco.es/

## Concepto

Papel cálido, tinta, serifa con carácter y dos acentos: oliva y terracota. Menos efectos, más jerarquía, aire y fotografía de marca. La pera —símbolo de la casa— aparece como imagen editorial, no como recurso ornamental.

- Tipografía display: **Fraunces** (serifa variable, con cursivas).
- Texto: **Inter**.
- Etiquetas y datos: **IBM Plex Mono**.
- Lottie pequeño y recoloreado como sello del hero.
- Sin cursor personalizado, sin marquesinas infinitas y sin bloques de neón.
- Propuesta solo en modo claro; si se aprueba, se puede añadir una variante oscura.

## Estructura

```text
pearandco-web-v2/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── assets/
│   ├── lottie/
│   │   └── hero-animation.json
│   ├── svg/
│   │   ├── logo.svg
│   │   ├── favicon.svg
│   │   └── icons/
│   └── img/
│       ├── pear-detail.jpg / .webp
│       ├── pear-strip.jpg / .webp (+ variantes -mobile)
│       ├── og-image.png / .svg
│       └── apple-touch-icon.png
├── .htaccess
├── robots.txt
├── sitemap.xml
├── README.md
└── .gitignore
```

## Clonar y previsualizar

```bash
git clone https://github.com/josepear/pearandco-web-v2.git
cd pearandco-web-v2
python3 -m http.server 8080
```

Abre `http://localhost:8080`.

## Personalización

### Colores

Los tokens están al inicio de `css/styles.css`:

```css
:root {
  --paper: #f3efe6;
  --ink: #171713;
  --olive: #5b6b46;
  --terracotta: #b85c38;
  --teal: #3f6764;
  --sand: #d8c8ab;
  --dark: #1b2a22;
  --cream: #f7f2e8;
}
```

Cada pilar de servicios tiene su propio acento y lavado de fondo en `.pillar--com`, `.pillar--digital` y `.pillar--creative`.

### Tipografías

Se cargan desde Google Fonts en `index.html` (Fraunces, Inter, IBM Plex Mono). Para cambiarlas, actualiza el `<link>` y las variables `--font-display`, `--font-body` y `--font-mono`.

### Imágenes

- `pear-detail.*`: pera rosa del hero, recortada de la imagen de marca.
- `pear-strip.*`: banda de peras a ancho completo.
- Ambas usan `mix-blend-mode: multiply` sobre el papel cálido.

Si cambias las imágenes, mantén la proporción 4:5 del detalle y una banda muy horizontal para el strip.

### Logo

El logo oficial está inline mediante el símbolo `#i-logo-pearco` (definido en el sprite de `index.html`). Se usa en header y footer; `assets/svg/logo.svg` es la versión autónoma.

### Formulario

Preparado para Formspree. Sustituye `TU_ID` en el `action`:

```html
<form id="contact-form" action="https://formspree.io/f/xxxxxxxx" method="POST">
```

Mientras siga el placeholder, el formulario funciona en modo demostración y ofrece un enlace `mailto:` con el mensaje ya redactado a `info@pearandco.es`.

### Redes y políticas

- Telegram: `https://t.me/pearandco` es un placeholder; sustitúyelo por el enlace real.
- Los enlaces legales y «Manifiesto P&co» apuntan a `#`; sustitúyelos por las páginas definitivas.

## Despliegue

### GitHub Pages

Este repositorio publica la rama `main` en la raíz mediante GitHub Pages.

### Hosting compartido por FTP

Sube a `public_html/` (o equivalente):

- `index.html`
- `css/`
- `js/`
- `assets/`
- `.htaccess`
- `robots.txt` y `sitemap.xml`

No subas `.git/`, `README.md` ni `.gitignore`.

## Diferencias con la versión A

| Versión A | Versión B |
|---|---|
| Oscura y neón | Papel cálido y luminosa |
| Unbounded + Space Grotesk | Fraunces + Inter |
| Grandes bloques de color | Lavados suaves por pilar |
| Orbe Lottie grande | Sello Lottie pequeño |
| Marquesinas de clientes | Retícula editorial estática |
| Cursor personalizado | Puntero nativo |

## Checklist antes de publicar

- [ ] Conectar el endpoint real de Formspree.
- [ ] Sustituir el enlace de Telegram.
- [ ] Publicar políticas legales y manifiesto.
- [ ] Revisar el formulario en móvil y escritorio.
- [ ] Comprobar el sitio con `prefers-reduced-motion`.

## Créditos

Diseño y desarrollo: [DamnDog.tech](https://damndog.tech) para Pear&co.
