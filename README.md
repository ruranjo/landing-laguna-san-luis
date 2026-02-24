# 🌿 Ecosistema Vivo — Landing Page Ambiental

Landing page completa construida con **Astro 4** + **Tailwind CSS 3**.

## 🚀 Inicio rápido

```bash
# Instalar dependencias
npm install

# Servidor de desarrollo
npm run dev

# Compilar para producción
npm run build

# Vista previa del build
npm run preview
```

Abre http://localhost:4321 en tu navegador.

## 📁 Estructura del proyecto

```
landing-ambiental/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Navbar.astro        # Navegación fija con scroll effect
│   │   ├── Hero.astro          # Portada principal con animaciones
│   │   ├── Problema.astro      # Sección del problema ambiental
│   │   ├── Comunidad.astro     # Cultura, tradiciones y testimonios
│   │   ├── Galeria.astro       # Galería con filtros por categoría
│   │   ├── Historia.astro      # Timeline interactiva
│   │   ├── Biodiversidad.astro # Fichas de especies (aves + fauna)
│   │   ├── Impacto.astro       # Estadísticas y metas 2030
│   │   ├── Participar.astro    # Formas de participación + contacto
│   │   ├── Footer.astro        # Footer completo
│   │   └── FAB.astro           # Botón flotante de contacto
│   ├── layouts/
│   │   └── Layout.astro        # Layout base con SEO
│   ├── pages/
│   │   └── index.astro         # Página principal
│   └── styles/
│       └── global.css          # Estilos globales + fuentes
├── astro.config.mjs
├── tailwind.config.mjs
├── tsconfig.json
└── package.json
```

## 🎨 Secciones implementadas

1. **Hero** — Portada con fondo orgánico, estadísticas y CTAs
2. **Problema Ambiental** — Cards de problemas + comparativa Antes/Después
3. **Comunidad** — Tradiciones ecológicas + testimonios
4. **Galería** — Grid con filtros por categoría (naturaleza, fauna, comunidad, historia)
5. **Historia** — Timeline vertical interactiva (1850–2024)
6. **Biodiversidad** — Fichas de 6 especies con estado de conservación
7. **Impacto** — Stats en grande + barras de progreso hacia metas 2030
8. **Participar** — Opciones (donar, voluntariado, informe, suscripción) + formulario de contacto
9. **Footer** — Completo con links, redes sociales, ubicación
10. **FAB** — Botón flotante de contacto

## ⚙️ Personalización

- **Colores**: Edita `tailwind.config.mjs` → colores `forest` y `stone`
- **Fuentes**: Cargadas desde Google Fonts en `global.css`
- **Contenido**: Cada sección tiene sus datos en el frontmatter `---` de cada `.astro`
- **Imágenes**: Actualmente usa Unsplash. Reemplaza las URLs en `Galeria.astro`

## 🔧 Dependencias

- `astro@^4.5.0`
- `@astrojs/tailwind@^5.1.0`  
- `tailwindcss@^3.4.0`
