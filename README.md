# Night City | Portal Oficial de Turismo

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5.3-7952B3?logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

Sitio web de turismo de **Night City**, una ciudad ficticia inspirada en el universo de *Cyberpunk*. Es el trabajo práctico de la materia **Lenguajes Informáticos 1** (UNAHUR, 2026), construido a lo largo de cuatro etapas: HTML, CSS, Bootstrap y JavaScript.

**Autor:** [@tomigtxt77](https://github.com/tomigtxt77)

## Índice

- [Objetivo](#objetivo)
- [Páginas del sitio](#páginas-del-sitio)
- [Diseño](#diseño)
- [Tecnologías](#tecnologías)
- [Requisitos cumplidos por etapa](#requisitos-cumplidos-por-etapa)
- [Funcionalidades con JavaScript](#funcionalidades-con-javascript)
- [Accesibilidad](#accesibilidad)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Cómo ejecutarlo](#cómo-ejecutarlo)
- [Limitaciones y mejoras futuras](#limitaciones-y-mejoras-futuras)
- [Créditos y derechos](#créditos-y-derechos)

## Objetivo

Crear un sitio multipágina completo que presente una ciudad ficticia a sus visitantes, aplicando HTML semántico, CSS propio, el framework Bootstrap y JavaScript para sumar interactividad.

## Páginas del sitio

| Página | Contenido |
|---|---|
| `index.html` | Presentación de la ciudad, tarjetas de zonas destacadas, eventos y avisos para el visitante. |
| `ciudad.html` | Historia e identidad, distritos, costumbres y datos clave (población, año de fundación, gentilicio). |
| `lugares.html` | Tres lugares de interés (Afterlife, Arasaka Tower y Pacific Park) con zona, actividades y motivo para visitarlos. |
| `contacto.html` | Datos de la oficina de turismo (dirección, teléfono y correo), red social y formulario de consulta. |

## Diseño

### Estilo visual

Estética *cyberpunk*: fondos oscuros, acentos de neón y un título con brillo animado que alterna entre amarillo y rosa. El sitio tiene además un **modo claro** que se activa desde la navbar.

### Paleta de colores

Definida con variables CSS en `:root`. El modo claro redefine las mismas variables.

| Variable | Modo oscuro | Modo claro | Uso |
|---|---|---|---|
| `--color-fondo` | `#0d0f12` | `#f4f6f9` | Fondo del sitio |
| `--color-superficie` | `#161a22` | `#ffffff` | Secciones y footer |
| `--color-texto` | `#f0f4f8` | `#1a202c` | Texto principal |
| `--color-texto-secundario` | `#a0aec0` | `#4a5568` | Texto de apoyo |
| `--color-acento-amarillo` | `#fcee0a` | `#8a6d00` | Títulos, destacados y botones |
| `--color-acento-cian` | `#00f0ff` | `#00798a` | Subtítulos y enlaces |
| `--color-acento-rosa` | `#ff2e97` | `#c4126b` | Títulos de nivel 3 |
| `--color-borde` | `#2d3748` | `#cbd5e0` | Bordes |

### Tipografías

Se cargan desde Google Fonts: **Rajdhani** para títulos y navegación, y **Roboto** para el texto general.

### Diseño adaptable

- La navbar de Bootstrap se colapsa en un menú hamburguesa por debajo de 992px.
- Las tarjetas usan la grilla `col-12 col-md-6 col-lg-4`: una por fila en celular, dos en pantallas medianas y tres en pantallas grandes.
- Los eventos usan Flexbox con `flex-wrap` y se reacomodan según el ancho.
- Hay media queries en 991.98px y 575.98px para ajustar el banner y el footer.

## Tecnologías

- **HTML5 semántico:** `header`, `nav`, `main`, `section`, `article`, `aside` y `footer`, con listas (`ul`, `ol`, `dl`), imágenes con `alt` y enlaces internos, externos, `tel:` y `mailto:`.
- **CSS3:** variables de color, Flexbox, posicionamiento (`relative` y `absolute` en el banner), animaciones con `@keyframes` y diseño adaptable.
- **Bootstrap 5.3.3** (por CDN): navbar responsiva con menú hamburguesa, grilla `container > row > col-*`, cards, badges, botones, alertas y formulario.
- **JavaScript:** un único archivo, `js/main.js`, sin librerías externas.
- **Google Fonts:** Rajdhani y Roboto.

## Requisitos cumplidos por etapa

### Etapa 1: HTML
- [x] Estructura semántica en las cuatro páginas, con un solo `h1` y jerarquía de títulos.
- [x] Listas ordenadas, desordenadas y de definición (`ol`, `ul`, `dl`).
- [x] Imágenes con atributos `src` y `alt` descriptivos.
- [x] Enlaces `tel:` y `mailto:`, un enlace interno (`#eventos`) y enlaces externos con `target="_blank"` y `rel="noopener noreferrer"`.
- [x] Formulario con `label`, `fieldset`, `select`, `radio`, `checkbox` y `textarea`.

### Etapa 2: CSS
- [x] Fuentes de Google Fonts vinculadas antes del CSS propio.
- [x] Paleta de colores con variables CSS.
- [x] `box-sizing: border-box`, espaciado coherente y contenido centrado con `max-width`.
- [x] Enlaces de la navegación con estilos y estado `:hover`.
- [x] Archivo organizado en secciones comentadas, sin estilos inline.

### Etapa 3: Bootstrap
- [x] Bootstrap vinculado por CDN antes del CSS propio, y su JS antes del `</body>`.
- [x] Navbar responsiva con `navbar-toggler` y `navbar-brand`.
- [x] Grilla de Bootstrap con columnas responsivas y `g-4`.
- [x] Componentes: Card (con `h-100`), Badge, Button y Alert.
- [x] Personalizaciones sobre Bootstrap con las variables de la paleta.
- [x] Flexbox con `gap` y `flex: 1 1 260px`, y posicionamiento `relative` y `absolute` en el banner.

### Etapa 4: JavaScript
- [x] `js/main.js` vinculado antes del `</body>`.
- [x] Tres funcionalidades funcionando (detalladas abajo).

## Funcionalidades con JavaScript

1. **Modo claro / oscuro:** un botón en la navbar cambia los colores de todo el sitio agregando o quitando la clase `claro` en el `body`. La elección se guarda con `localStorage`, así que se mantiene al cambiar de página.
2. **Ver más / Ver menos:** en `lugares.html`, cada tarjeta despliega u oculta los datos de zona, actividades y motivo de visita. Actualiza también el atributo `aria-expanded`.
3. **Validación del formulario:** en `contacto.html`, el formulario no se envía si hay campos vacíos o el correo es inválido. Muestra una alerta de error y marca los campos incompletos, y al completarlo bien muestra una alerta de éxito y limpia el formulario.

## Accesibilidad

- Atributo `lang="es"` y textos `alt` en todas las imágenes.
- Cada campo del formulario tiene su `label` asociado, y los grupos de opciones usan `fieldset` y `legend`.
- La navbar usa `aria-current="page"`, `aria-label` en el botón hamburguesa, y el botón "Ver más" actualiza `aria-expanded`.
- El mensaje del formulario usa `role="alert"`.
- Las animaciones se desactivan para quienes tienen activada la preferencia `prefers-reduced-motion`.
- Los colores del modo claro se ajustaron para mantener el contraste del texto.

## Estructura del proyecto

```
lenguajes-informaticos-/
├── index.html
├── ciudad.html
├── lugares.html
├── contacto.html
├── README.md
├── css/
│   └── estilos.css
├── js/
│   └── main.js
└── imagenes-lugares/
    └── ...
```

## Cómo ejecutarlo

No necesita instalación ni servidor.

1. Descargá o cloná el repositorio:
   ```bash
   git clone https://github.com/tomigtxt77/lenguajes-informaticos-.git
   ```
2. Abrí `index.html` en el navegador.

También podés usar la extensión **Live Server** de VS Code. Necesitás conexión a internet para cargar Bootstrap, las fuentes de Google y algunas imágenes externas.

## Limitaciones y mejoras futuras

- El formulario de contacto no tiene servidor: valida los datos pero no envía el mensaje a ningún lado.
- Algunas imágenes se cargan desde sitios externos, y podrían dejar de estar disponibles. Una mejora sería guardarlas en una carpeta local.
- Ideas para sumar: un buscador de distritos en `ciudad.html`, un carrusel de imágenes en el inicio y un mapa interactivo con los lugares de interés.

## Créditos y derechos

Proyecto académico sin fines de lucro. Night City y los lugares que aparecen (Afterlife, Arasaka Tower, Pacific Park) pertenecen al universo de *Cyberpunk 2077*, propiedad de **CD Projekt Red**. Las imágenes y los nombres se usan solo con fines educativos.
