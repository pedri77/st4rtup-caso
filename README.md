# St4rtup · caso de estudio

Escaparate estático de **St4rtup**, un CRM de ventas y marketing para startups: leads, pipeline de oportunidades, seguimiento comercial, email, marketing y 23 automatizaciones predefinidas.

El producto está **en pausa desde noviembre de 2026**: sin servicio, sin altas y sin cobros. Esta página no es el producto, solo enseña lo que se construyó.

El código del producto es privado. La web que tuvo se puede ver en una copia de archivo: [pedri77.github.io/st4rtup-web](https://pedri77.github.io/st4rtup-web/).

## Qué hay aquí

- `index.html` y `css/estilo.css`: la página, sin frameworks, sin scripts y sin recursos externos. Tipografía del sistema.
- `assets/capturas/`: capturas de la interfaz real, ejecutada en local con una API simulada y datos ficticios.
- `assets/st4rtup-icono.svg`: icono del producto (`frontend/public/favicon.svg` del repo).
- `banner.webp`: banner de 1400 × 252 para la tarjeta del portfolio.
- `HECHOS.md`: cada afirmación de la página con su fuente en el repositorio del producto.

Rutas relativas: funciona igual en `pedri77.github.io/st4rtup-caso/` que en local.

## Verla en local

```bash
python3 -m http.server 8000
```

Y abrir `http://localhost:8000/`.

## Construido con IA

Página, textos, diagrama de arquitectura y banner hechos con Claude Code a partir de la documentación y el código del producto, pendientes de revisión antes de publicar.
