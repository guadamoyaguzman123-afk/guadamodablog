# GuadaModaBlog — App de moda

> Prototipo de interfaz diseñado con Google Stitch para una capacitación en Diseño mediante IA (2026).

**Prototipo publicado:** agregá aquí la URL que te dé GitHub Pages cuando lo publiques.

![Captura de la pantalla principal](docs/img/01-captura-final-principal.webp)

## 1. ¿De qué trata?

GuadaModaBlog es una app de moda para encontrar ideas de outfits y aprender a combinar ropa según diferentes estilos. La idea es que sea fácil de usar y que ayude cuando no sabés qué ponerte.

- **¿Para quién es?** Para jóvenes a quienes les gusta la moda y buscan inspiración.
- **¿Qué problema resuelve?** Ayuda a elegir qué ponerse y descubrir combinaciones para distintas ocasiones.
- **Pantallas:** inicio o catálogo de outfits y detalle de un outfit con precios y prendas.
- **Plataforma:** móvil.

## 2. Diseño y proceso

El diseño busca ser moderno, sencillo y elegante. Partimos de colores beige, negro, blanco y rosa viejo.

En la primera versión había un outfit principal. Después hicimos dos cambios: agregamos más looks y una barra inferior con Inicio, Favoritos y Perfil. Finalmente se diseñó la pantalla de detalle.

- [Prompt inicial completo](prompts/01-prompt-inicial.md)
- [Bloque de estilo utilizado](prompts/02-bloque-estilo.md)
- [Prompts, capturas y resultados de las iteraciones](prompts/03-iteraciones.md)
- [Sistema de diseño exportado de Stitch](design/DESIGN.md)

## 3. Cómo ver el prototipo

- **Online:** entrá al enlace de GitHub Pages indicado arriba (después de publicar).
- **En la computadora:** abrí `docs/index.html` en un navegador. Tocá «Ver outfit completo» para abrir `detalle-outfit.html` y después la flecha para volver.
- **Código:** los archivos para publicar están en `docs/`.

## 4. Cómo se organizan los archivos

```text
guadamodablog-github/
├── README.md
├── .gitignore
├── docs/
│   ├── index.html
│   ├── detalle-outfit.html
│   └── img/
├── design/
│   └── DESIGN.md
└── prompts/
    ├── 01-prompt-inicial.md
    ├── 02-bloque-estilo.md
    └── 03-iteraciones.md
```

## 5. Aclaración sobre la exportación

La pantalla **de detalle** (`docs/detalle-outfit.html`) y el sistema de diseño (`design/DESIGN.md`) se exportaron desde Google Stitch. Los dos archivos ZIP entregados contenían esa misma pantalla y no una exportación adicional de la principal. Por eso, `docs/index.html` es una **reconstrucción sencilla basada en las capturas** del Módulo 2, para poder navegar entre las dos pantallas en la demo publicada. Las capturas históricas se conservan en `docs/img/`.

Este trabajo es un **prototipo visual**, no una tienda real: no procesa compras, pagos ni cuentas de usuario. Algunas fotos y fuentes cargan desde servicios externos y requieren conexión a Internet. Antes de reutilizarlo públicamente fuera del ámbito de la capacitación, corresponde comprobar los derechos de uso de esas imágenes y fuentes o reemplazarlas por recursos con permiso.

## 6. Créditos

Proyecto GuadaModaBlog. Diseño elaborado con apoyo de [Google Stitch](https://stitch.withgoogle.com/), capacitación 2026. Se conservan los nombres de la aplicación y la documentación del trabajo original.
