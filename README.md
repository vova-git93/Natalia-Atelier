# Natalia Atelier

Sitio web de una sola página para **Natalia Atelier**, taller de costura y arreglos en Jaén.
Incluye servicios, galería del taller, información sobre el negocio y datos de contacto
(WhatsApp, teléfono, correo y mapa). Diseño adaptable a móvil, tableta y ordenador.

Hecho con HTML y CSS puros, sin JavaScript ni dependencias externas.

## Estructura

```
index.html      página única (SEO, Open Graph y datos estructurados incluidos)
style.css       estilos
img/            fotos optimizadas en WebP, logotipo transparente e imagen para compartir
favicon.*       iconos del sitio
```

## Antes de publicar con dominio propio

- En `index.html`, cambiar `og:image` por la URL absoluta de `img/og-image.jpg` y añadir `og:url`.
- Si hay horario de apertura, añadirlo al bloque JSON-LD (`openingHours`) y a la sección de contacto.
