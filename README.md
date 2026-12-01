# Night City | Portal Oficial de Turismo

Sitio web de turismo de **Night City**, una ciudad ficticia inspirada en el universo de *Cyberpunk*. Trabajo práctico de la materia **Lenguajes Informáticos 1** (UNAHUR, 2026), construido a lo largo de cuatro etapas: HTML, CSS, Bootstrap y JavaScript.

**Autor:** _[completar con tu nombre]_

---

## Páginas del sitio

| Página | Contenido |
|---|---|
| `index.html` | Presentación de la ciudad, tarjetas de zonas destacadas, eventos y avisos para el visitante. |
| `ciudad.html` | Historia e identidad, distritos, costumbres y datos clave (población, año de fundación, gentilicio). |
| `lugares.html` | Tres lugares de interés (Afterlife, Arasaka Tower y Pacific Park) con zona, actividades y motivo para visitarlos. |
| `contacto.html` | Datos de la oficina de turismo (dirección, teléfono y correo), red social y formulario de consulta. |

## Tecnologías

- **HTML5 semántico:** `header`, `nav`, `main`, `section`, `article`, `aside` y `footer`, con listas (`ul`, `ol`, `dl`), imágenes con `alt` y enlaces internos, externos, `tel:` y `mailto:`.
- **CSS3:** variables de color, Flexbox, posicionamiento (`relative` y `absolute` en el banner), animaciones con `@keyframes` y diseño adaptable.
- **Bootstrap 5.3.3** (por CDN): navbar responsiva con menú hamburguesa, grilla `container > row > col-*`, cards, badges, botones, alertas y formulario.
- **JavaScript:** un único archivo, `js/main.js`, sin librerías externas.
- **Google Fonts:** Rajdhani para títulos y Roboto para el texto.

## Funcionalidades con JavaScript

1. **Modo claro / oscuro:** un botón en la navbar cambia los colores de todo el sitio. La elección se guarda con `localStorage`, así que se mantiene al cambiar de página.
2. **Ver más / Ver menos:** en `lugares.html`, cada tarjeta despliega u oculta los datos de zona, actividades y motivo de visita.
3. **Validación del formulario:** en `contacto.html`, el formulario no se envía si hay campos vacíos o el correo es inválido, y muestra un mensaje de error o de éxito.

## Estructura del proyecto

```
Lenguajes-informaticos-/
├── index.html
├── ciudad.html
├── lugares.html
├── contacto.html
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
   git clone https://github.com/TU-USUARIO/Lenguajes-informaticos-.git
   ```
2. Abrí `index.html` en el navegador.

También podés usar la extensión **Live Server** de VS Code. Necesitás conexión a internet para cargar Bootstrap, las fuentes de Google y algunas imágenes externas.

## Créditos y derechos

Proyecto académico sin fines de lucro. Night City y los lugares que aparecen (Afterlife, Arasaka Tower, Pacific Park) pertenecen al universo de *Cyberpunk 2077*, propiedad de **CD Projekt Red**. Las imágenes y los nombres se usan solo con fines educativos.
