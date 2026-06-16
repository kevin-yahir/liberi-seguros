# Liberi Seguros — Sitio web

Sitio web institucional para **Liberi Seguros**, una aseguradora de autos local que busca darse a conocer en su ciudad. Diseño cercano y amigable, 100% responsive, con enfoque en generar confianza y contacto directo por WhatsApp.

## ✨ Características

- **Diseño responsive** — se adapta a celular, tablet y escritorio.
- **Identidad de marca** — paleta y logo derivados del logo original (azul, rojo vino, blanco).
- **Elemento visual distintivo** — motivo de "camino sinuoso" del logo, presente en el hero y la sección de nosotros.
- **Botón flotante de WhatsApp** — contacto inmediato desde cualquier punto.
- **Secciones:** Hero, Quiénes somos, Servicios (Básico / Amplio), ¿Por qué elegirnos?, Preguntas frecuentes, Contacto y ubicación.
- **FAQ interactivo** — acordeón desplegable.
- **Animaciones al hacer scroll** (respeta `prefers-reduced-motion`).
- **SEO local + Open Graph** — listo para compartir en redes y aparecer en búsquedas.
- **Sin dependencias de build** — HTML, CSS y JS puro. Se despliega en segundos.

## 📁 Estructura

```
liberi-seguros/
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos
├── js/
│   └── main.js         # Menú móvil, FAQ, animaciones
├── assets/
│   └── logo.svg        # Logo (recreación vectorial)
└── README.md
```

## 🚀 Cómo verlo localmente

Abre `index.html` directamente en tu navegador, o levanta un servidor local:

```bash
# Opción 1: Python
python3 -m http.server 8000

# Opción 2: Node
npx serve
```

Luego visita `http://localhost:8000`.

## 🔧 Antes de publicar — personaliza estos datos

Busca y reemplaza los siguientes marcadores en `index.html`:

| Marcador | Reemplázalo por |
|----------|-----------------|
| `520000000000` | Tu número de WhatsApp/teléfono real (lada + número, sin espacios) |
| `contacto@liberiseguros.mx` | Tu correo real |
| `Calle Principal #000, Centro` | Tu dirección real |
| Coordenadas del mapa (`Guamúchil...`) | La ubicación real de tus oficinas |
| Enlaces de Facebook / Instagram (`#`) | Tus redes sociales |

> 💡 El logo en `assets/logo.svg` es una recreación digital basada en tu logo físico. Si tienes el archivo vectorial original (AI, SVG o PNG de alta calidad), reemplázalo para máxima fidelidad.

## 🌐 Despliegue gratuito

Este sitio es estático, así que puedes publicarlo gratis en:

- **GitHub Pages** — Settings → Pages → Deploy from branch `main`.
- **Vercel** — importa el repo y listo.
- **Netlify** — arrastra la carpeta o conecta el repo.

---

Hecho con cariño en Sinaloa 🚗
