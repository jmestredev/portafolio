# Portafolio — Jeremias Mestre

Sitio de portafolio profesional: tres páginas estáticas, sin frameworks ni build, pensado para
GitHub Pages.

**En línea: https://anasheipanas.github.io/portafolio/**

- **Inicio** (`index.html`): presentación, proyectos, servicios, proceso, sobre mí y contacto.
- **Caso: Jm's Distribuciones** (`trabajo/jms-distribuciones.html`): catálogo online con panel.
- **Caso: JM Panel** (`trabajo/jm-panel.html`): app de escritorio en Electron y APK de Android.

## Ver el sitio en local

Cualquiera de estas dos opciones:

```powershell
# Con Python (recomendado: rutas y fuentes como en producción)
python -m http.server 8123
# y abrir http://127.0.0.1:8123
```

O abrir `index.html` con doble clic (funciona igual, salvo que el navegador puede bloquear
algunas fuentes).

## Publicarlo en GitHub Pages

El sitio ya está listo para publicarse tal cual: no hay que compilar nada.

**Opción A — primera vez, con GitHub CLI** (si ya estás logueado con `gh auth login`):

```powershell
cd portafolio
git init
git add .
git commit -m "Portafolio inicial"
gh repo create portafolio --public --source=. --remote=origin --push
gh api -X POST repos/AnasheiPanas/portafolio/pages -f "source[branch]=main" -f "source[path]=/"
```

Queda en **https://anasheipanas.github.io/portafolio/** (puede tardar un minuto la primera vez).

**Opción B — a mano, desde la web:**

1. Crear un repositorio público llamado `portafolio`.
2. Subir el contenido de esta carpeta a la rama `main`.
3. En el repo: **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.

## Qué tocar para actualizar el contenido

| Qué querés cambiar | Dónde |
| --- | --- |
| Nombre, rol, textos de presentación | `index.html` (secciones `.hero` y `#sobre-mi`) |
| Email, WhatsApp, GitHub, ubicación | `index.html` (sección `#contacto`) y el pie de las tres páginas |
| Servicios y proceso | `index.html` (secciones `#servicios` y `#proceso`) |
| Proyectos de la portada | `index.html` (sección `#proyectos`) |
| Casos de estudio | `trabajo/*.html` |
| Colores, tipografías y espaciados | `assets/css/styles.css`, bloque `:root` |
| Imágenes | `assets/img/` (WebP, ya optimizadas) |

El número de WhatsApp se repite en los enlaces `wa.me/5492644196315` (y el texto precargado
después de `?text=`). Si cambia, conviene buscarlo y reemplazarlo en las tres páginas.

## Imágenes y capturas

Las capturas se generaron con Edge en modo headless controlando el viewport por CDP. Las
herramientas y los originales están fuera del sitio, en `../portafolio-fuente/`:

```
portafolio-fuente/
  _capturas/shot.mjs       captura una URL a un ancho/alto dados (sin dependencias)
  _capturas/procesar.py    convierte las capturas a WebP optimizado en assets/img
  _og/og.html              plantilla de la imagen para compartir (1200×630)
```

Para rehacer una captura (por ejemplo, después de cambiar algo en la tienda):

```powershell
node ../portafolio-fuente/_capturas/shot.mjs "https://jms-distribuciones.vercel.app/" 1440 1100 ../portafolio-fuente/_capturas/home-desktop.png 1
python ../portafolio-fuente/_capturas/procesar.py
```

## Detalles técnicos

- HTML, CSS y JavaScript sin dependencias ni proceso de compilación.
- Tipografías: Fraunces (títulos) e Inter (texto), desde Google Fonts, con alternativas del
  sistema si no cargan.
- Diseño responsive con `clamp()`, CSS Grid y Flexbox; probado a 390, 768, 1024 y 1440 px.
- Accesibilidad: HTML semántico, `aria-*` en el menú, foco visible, enlace para saltar al
  contenido y respeto por `prefers-reduced-motion`.
- SEO: títulos y descripciones por página, Open Graph, `sitemap.xml`, `robots.txt` y datos
  estructurados `Person`.
- Peso total del sitio: menos de 1 MB, imágenes incluidas.

## Pendientes posibles

- Reemplazar la imagen de vista previa (`assets/img/og.png`) si cambia el diseño.
- Sumar un tercer caso de estudio (por ejemplo, el launcher de escritorio en Python).
- Agregar versión en inglés si se apunta a clientes de afuera.
