# Lumiere — Museo de Arte

**Un museo de arte para recorrer. Sube la gran escalera, cruza la Galería y adéntrate en la Sala de Antigüedades mientras las luces se apagan.**

![Portada de Lumiere](cover.jpg)

**Versión:** v50 · Diciembre 2026  
**Autor:** Ivan Requena Puig  
**Demo en vivo:** [https://madebysourasith-sudo.github.io/musee-lumiere/](https://madebysourasith-sudo.github.io/musee-lumiere/)  
**Licencia:** Uso educativo / portfolio (assets propios o con derechos de uso)

---

## Descripción del proyecto

**Lumiere** es una landing page inmersiva y scroll-driven que simula la visita a un museo de arte ficticio. El usuario no “mira” el museo: **lo recorre**. Mediante un sistema de escenas 3D controladas por el scroll, se entra por la fachada, se sube la Gran Escalera, se atraviesa la Galería de pinturas y se llega a la Sala de Antigüedades, donde las luces se van apagando alrededor de una diosa de mármol.

La experiencia combina:

- Narrativa espacial (arquitectura + recorrido)
- Tres salas 3D interactivas (Three.js)
- Animaciones de scroll (sticky stages + parallax)
- Toiles que se desgarran al avanzar
- Billettería demo (sin pago real)
- Diseño editorial elegante (tipografías Spectral + Hanken Grotesk)

Es un proyecto de **portfolio / experiencia web experimental** pensado para destacar habilidades de front-end avanzado, 3D en el navegador y storytelling digital.

---

## Capturas de pantalla / Momentos clave

> *Nota: las imágenes siguientes son assets del propio proyecto (posters y cover). Al abrir la demo se ven las salas 3D en vivo.*

| Momento | Descripción | Imagen |
|---------|-------------|--------|
| **Portada / Cover** | Imagen de compartición y carga inicial | `cover.jpg` |
| **Fachada y Gran Escalera** | Entrada al museo al atardecer, dos tramos de mármol bajo lucernario | `assets/landing/poster-entree-d.jpg` |
| **La Galería** | Damasco rojo, marcos dorados, exposición *Horas Doradas* | `assets/landing/poster-galerie-d.jpg` |
| **Sala de Antigüedades** | Rotonda con diosa de mármol y seis pinturas | `assets/landing/poster-sculpture-d.jpg` |
| **Poster de lanzamiento** | Variante promocional v50 | `poster-50.jpg` |

Coloca estas imágenes en la carpeta `screenshots/` o úsalas directamente desde `assets/` y la raíz para documentar el proyecto.

---

## Funcionalidades principales

### 1. Experiencia scroll-driven inmersiva
- La página tiene una altura virtual muy larga (`--len` en vh).
- Tres “habitaciones” se cargan en iframes y se activan según el progreso del scroll.
- Sticky stages mantienen la vista fija mientras el usuario avanza.

### 2. Tres salas 3D interactivas (Three.js)
| Sala | Archivo | Interacción |
|------|---------|-------------|
| **Entrada / Gran Escalera** | `entree3d.html` | Scroll + drag para mirar; puerta que se abre |
| **La Galería** | `galerie-dev.html` | Scroll para avanzar, drag para mirar (hasta el lucernario) |
| **Sala de Antigüedades** | `sculpture.html` | Orbit alrededor de la estatua; las luces se apagan |

### 3. Efecto “toiles que se desgarran”
- `landing-toile.js` gestiona las pinturas/paisajes que se abren o desgarran al avanzar hacia la sala siguiente.

### 4. Navegación y UI editorial
- Barra de navegación fija que cambia de estilo (ink / wine) según la zona.
- Menú “hang” con títulos que suben línea a línea.
- Secciones: Colección, Agenda, Exposición *Horas Doradas*, Billettería.

### 5. Billettería demo
- Selección de tipo de entrada, cantidad y cálculo de total.
- Genera un código de confirmación ficticio (sin backend ni pago).

### 6. Responsive y rendimiento
- Posters diferentes para móvil/desktop.
- Imágenes optimizadas y lazy/async.
- Carga diferida de los iframes 3D.

### 7. Accesibilidad básica
- Títulos ARIA en iframes y secciones.
- Textos alternativos y estructura semántica.

---

## Stack tecnológico

| Capa | Tecnología |
|------|------------|
| **Estructura** | HTML5 semántico |
| **Estilos** | CSS moderno (custom properties, clamp, sticky, backdrop-filter, media queries) |
| **Lógica** | JavaScript vanilla (ES modules, IntersectionObserver-like scroll logic) |
| **3D** | Three.js (vía CDN jsDelivr) |
| **Tipografías** | Google Fonts — Spectral (serif) + Hanken Grotesk (sans) |
| **Assets** | Texturas PBR (albedo + normal), fotografías de salas y obras |
| **Despliegue** | Estático (GitHub Pages / Netlify / Vercel) |
| **Herramientas** | Python HTTP server para desarrollo local |

No hay frameworks pesados (React, Vue, etc.): todo es **vanilla + Three.js** para máximo control y rendimiento.

---

## Estructura del proyecto (archivos separados)

```
lumiere-museo/
├── index.html              # Landing principal (textos en español)
├── entree3d.html           # Sala 3D: fachada + gran escalera
├── galerie-dev.html        # Sala 3D: la Galería
├── sculpture.html          # Sala 3D: Sala de Antigüedades + diosa
├── landing-toile.js        # Lógica de las toiles / desgarros
├── css/
│   └── main.css            # Estilos principales extraídos
├── js/                     # (espacio para scripts adicionales)
├── assets/
│   ├── entree3d/           # Texturas de la entrada (mármol, roble, damasco…)
│   ├── galerie/            # Obras y texturas de la Galería
│   ├── landing/            # Posters y fotos de las salas
│   └── sculpture/          # Obras de la Sala de Antigüedades
├── cover.jpg               # Imagen OG / portada
├── poster-50.jpg           # Poster promocional v50
├── screenshots/            # Carpeta para capturas adicionales
├── README.md               # Este archivo
└── LISEZMOI.md             # Notas originales del proyecto (francés)
```

Los archivos HTML de las salas 3D y el JS de toiles se mantienen separados para facilitar la lectura y el mantenimiento. El CSS principal de la landing se ha extraído a `css/main.css`.

---

## Cómo lanzar en local

Las salas 3D se cargan en iframes y usan módulos ES, por lo que **hace falta un servidor HTTP** (no basta con abrir `index.html` con doble clic).

```bash
cd lumiere-museo
python3 -m http.server 8080
```

Abre en el navegador: [http://localhost:8080](http://localhost:8080)

Se necesita conexión a internet para Three.js (CDN) y las fuentes de Google Fonts.

---

## Despliegue

El proyecto es 100 % estático. Puedes subirlo tal cual a:

- **GitHub Pages**
- **Netlify**
- **Vercel**
- Cualquier hosting estático

Solo asegúrate de servir los archivos con las rutas relativas intactas.

---

## Exposición destacada: *Horas Doradas*

- **Título:** Horas Doradas  
- **Temática:** Paisajes de los siglos XVII–XIX  
- **Fechas:** 12 de noviembre de 2026 – 1 de marzo de 2027  
- **Comisaria:** Hélène Marchetti, Conservadora de Pinturas  
- **Obras destacadas (ejemplos):**
  - *El Caminante en la Cresta* — Johan Ekdahl, 1838
  - *Atardecer en el Vado* — Pieter Ostrander, 1851
  - *La Última Carga* — Émile Dorvaux, 1868
  - *Deshielo al Anochecer* — Ingrid Saelen, 1894
  - *Puerto al Atardecer* — Hendrik Solvaag, 1845

---

## Autor

**Ivan Requena Puig**

Proyecto de portfolio front-end experimental centrado en experiencias inmersivas, 3D en el navegador y narrativa espacial.  
Inspirado en la idea de un “museo que se camina” más que se contempla.

---

## Notas técnicas / Changelog (v50)

- Nuevo héros con gran título y vitrina de exposición.
- Nuevo logo (frontón radiante).
- Recorrido: fachada → gran escalera → puerta → Galería → gran paisaje que se desgarra → Sala de Antigüedades → apagado de luces.
- Imágenes recomprimidas y código aligerado para producción.
- Textos de la interfaz principal traducidos al español.
- CSS separado para facilitar la lectura y el mantenimiento.

---

## Créditos y agradecimientos

- Three.js (Ricardo Cabello / mrdoob y colaboradores)
- Tipografías: Spectral y Hanken Grotesk (Google Fonts)
- Texturas y obras: assets del proyecto (uso de portfolio)

---

**¿Listo para entrar?**  
Abre `index.html` con un servidor local y **desplázate hacia abajo** para empezar el recorrido.

*Lumiere — un museo de luz y sombra.*
