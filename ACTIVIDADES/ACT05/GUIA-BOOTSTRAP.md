# Guía Bootstrap para `reserves.html` (Act 5)

Esta guía explica qué clases de Bootstrap 5.3 van en cada parte del HTML y para qué sirve cada una.

## Cambios ya hechos en el HTML

- `[Nom Restaurant]` y `[Nom del Restaurant]` ahora son "Freddy Fazbear's Pizza" (tomado de la Act 2).
- Contacto del footer: dirección y teléfono de la Act 2. El email `info@fazbearentertainment.com` es inventado, cámbialo si quieres.
- Copyright: 2024 pasa a 2026.
- Typo corregido: `<ahref="#">` ahora es `<a href="#">`.
- No se ha tocado ningún comentario ni se han añadido clases de Bootstrap.

---

## Conceptos básicos

### Grid de 12 columnas

Bootstrap divide el ancho en 12 columnas. La estructura es siempre `container` > `row` > `col-*`.

| Clase | Ancho |
|-------|-------|
| `col-12` | 100% |
| `col-6` | 50% |
| `col-4` | 33.33% |
| `col-3` | 25% |

Ejemplo responsive: `col-12 col-md-6 col-lg-4` da 100% en móvil, 50% en tablet y 33.33% en escritorio.

### Breakpoints

| Prefijo | Desde |
|---------|-------|
| (ninguno) | todas las pantallas |
| `sm` | 576px |
| `md` | 768px |
| `lg` | 992px |
| `xl` | 1200px |
| `xxl` | 1400px |

### Espaciado (margin y padding)

Formato: `{propiedad}{lado}-{tamaño}`.

- Propiedad: `m` (margin) o `p` (padding).
- Lado: `t` (top), `b` (bottom), `s` (start, izquierda), `e` (end, derecha), `x` (izquierda y derecha), `y` (arriba y abajo). Sin lado, afecta a los 4.
- Tamaño: 0 = 0, 1 = 0.25rem, 2 = 0.5rem, 3 = 1rem, 4 = 1.5rem, 5 = 3rem.

Ejemplos: `mb-3` es margin-bottom 1rem. `py-5` es padding arriba y abajo de 3rem.

### Atributos `data-bs-*`

Son atributos que Bootstrap JS lee para dar comportamiento sin escribir JavaScript.

- `data-bs-toggle`: qué acción hace el elemento (`collapse`, `modal`).
- `data-bs-target`: a qué elemento afecta, indicado por su id (`#navbarNav`).
- `data-bs-dismiss`: cierra el componente (`modal`, `alert`).

---

## 1. Navbar

| Elemento | Clases | Para qué sirve |
|----------|--------|----------------|
| `<nav>` | `navbar navbar-expand-lg navbar-dark bg-dark` | `navbar` activa los estilos de barra. `navbar-expand-lg` la muestra desplegada desde 992px y colapsada por debajo. `navbar-dark` pone texto claro. `bg-dark` pone fondo negro. |
| `<div>` interior | `container` | Centra el contenido y limita el ancho. |
| `<a>` logo | `navbar-brand fw-bold` | Estilo de marca del sitio. `fw-bold` es negrita. |
| `<button>` | `navbar-toggler` + `data-bs-toggle="collapse"` + `data-bs-target="#navbarNav"` | Botón hamburguesa. Los atributos indican que muestra u oculta el elemento con id `navbarNav`. |
| `<span>` en el botón | `navbar-toggler-icon` | Dibuja las tres rayas. |
| `<div id="navbarNav">` | `collapse navbar-collapse` | Contenedor de enlaces que se oculta en móvil. |
| `<ul>` | `navbar-nav ms-auto` | Lista de navegación. `ms-auto` es margin-left automático y empuja los enlaces a la derecha. |
| `<li>` | `nav-item` | Cada elemento de la lista. |
| `<a>` | `nav-link` (y `active` en la página actual) | Estilo de enlace. `active` lo resalta. |

Nota: ahora mismo el `<nav>` tiene `navbar-nav`, y esa clase va en el `<ul>`, no en el `<nav>`.

## 2. Hero

| Elemento | Clases | Para qué sirve |
|----------|--------|----------------|
| `<section>` | `bg-primary text-white text-center py-5` | Fondo azul, texto blanco, centrado y padding vertical de 3rem. |
| `<div>` | `container` | Centra y limita el ancho. |
| `<h1>` | `display-3 fw-bold mb-3` | `display-3` es un título muy grande. Negrita y margen inferior. |
| `<p>` | `lead mb-4` | Párrafo destacado, algo más grande. |
| `<button>` | `btn btn-light btn-lg` + `data-bs-toggle="modal"` + `data-bs-target="#reservaModal"` | `btn` es la base de botón, `btn-light` el color claro, `btn-lg` el tamaño grande. Los `data-bs-*` abren el modal. |

## 3. Cards de disponibilidad

| Elemento | Clases | Para qué sirve |
|----------|--------|----------------|
| `<section>` | `py-5` | Padding vertical. |
| `<div>` | `container` | Centra el contenido. |
| `<h2>` | `text-center mb-5` | Título centrado con margen inferior. |
| `<div>` del grid | `row g-4` | Fila del grid. `g-4` es el espacio entre columnas y filas. |
| `<div>` de cada card | `col-12 col-md-6 col-lg-4` | 1, 2 o 3 cards por fila según el ancho de pantalla. |
| `<div>` card | `card h-100 shadow` | `card` es la tarjeta. `h-100` iguala la altura de todas. `shadow` añade sombra. |
| `<div>` interior | `card-body` | Padding interno de la card. |
| `<div>` cabecera | `d-flex justify-content-between align-items-center mb-3` | Flexbox: título a la izquierda, badge a la derecha, alineados en vertical. |
| `<h5>` | `card-title mb-0` | Título de la card sin margen inferior. |
| `<span>` badge | `badge bg-success` (o `bg-warning`, `bg-danger`) | Etiqueta de color en forma de píldora. Verde disponible, amarillo pocas plazas, rojo completo. |
| `<p>` descripción | `card-text text-muted` | Texto en gris. |
| `<span>` taules | `fw-bold text-success` (o `text-warning`, `text-danger`) | Número destacado en negrita y color. |
| `<button>` | `btn btn-primary w-100` | Botón de ancho completo. En la card "Complet" usa `btn btn-secondary w-100` (ya tiene `disabled`). |

Para que los botones "Reservar" abran el modal, añade `data-bs-toggle="modal" data-bs-target="#reservaModal"`.

## 4. Formulario de contacto

| Elemento | Clases | Para qué sirve |
|----------|--------|----------------|
| `<section>` | `bg-light py-5` | Fondo gris claro y padding vertical. |
| `<div>` | `container` | Centra el contenido. |
| `<h2>` | `text-center mb-4` | Título centrado. |
| `<p>` | `text-center text-muted mb-5` | Subtítulo gris centrado. |
| `<div>` | `row justify-content-center` | Fila que centra su columna en horizontal. |
| `<div>` | `col-md-8 col-lg-6` | Formulario más estrecho que la pantalla. |
| `<div>` | `card shadow` | Tarjeta con sombra. |
| `<div>` | `card-body p-4` | Cuerpo de la card con padding. |
| `<form>` | `needs-validation` (mantén `novalidate`) | El script del final busca esta clase para validar. |
| `<div>` de cada campo | `mb-3` | Separación entre campos. |
| `<label>` | `form-label` | Estilo de etiqueta. |
| `<input>` y `<textarea>` | `form-control` | Ancho completo con estilo Bootstrap y foco azul. |
| `<select>` | `form-select` | Desplegable con flecha propia. |
| `<span>*</span>` | `text-danger` | Asterisco rojo. |
| `<div>` de error | `invalid-feedback` | Mensaje oculto que solo aparece si el campo falla la validación. |
| `<div>` del checkbox | `form-check mb-3` | Contenedor del checkbox. |
| `<input type="checkbox">` | `form-check-input` | Estilo del checkbox. |
| `<label>` del checkbox | `form-check-label` | Etiqueta del checkbox. |
| `<button type="submit">` | `btn btn-primary w-100 btn-lg` | Botón grande de ancho completo. |

## 5. Footer

| Elemento | Clases | Para qué sirve |
|----------|--------|----------------|
| `<footer>` | `bg-dark text-white py-5 mt-5` | Fondo oscuro, texto blanco, padding y margen superior. |
| `<div>` | `container` | Centra el contenido. |
| `<div>` | `row g-4` | Fila con espacio entre columnas. |
| `<div>` de cada columna | `col-md-4` | 3 columnas en tablet o más, apiladas en móvil. |
| `<h5>` | `mb-3` | Margen inferior. |
| `<p>` | `text-white-50` | Blanco semitransparente. |
| `<ul>` | `list-unstyled` | Quita viñetas y padding. |
| `<li>` | `mb-2` | Separación entre elementos. |
| `<a>` de redes | `text-white me-3 fs-4` | Blanco, margen derecho y fuente grande. Ahora están vacíos, necesitan texto o icono. |
| `<hr>` | `my-4 bg-white opacity-25` | Separador con margen vertical y poca opacidad. |
| `<div>` copyright | `text-center` | Centra el texto. |
| `<p>` copyright | `text-white-50 mb-0` | Texto tenue sin margen inferior. |

## 6. Modal

| Elemento | Clases / atributos | Para qué sirve |
|----------|--------------------|----------------|
| `<div id="reservaModal">` | `modal fade` | `modal` lo oculta hasta que se abre. `fade` añade animación. El id debe coincidir con `data-bs-target`. Sin `modal` se vería siempre en pantalla. |
| `<div>` | `modal-dialog modal-dialog-centered` | La caja del modal, centrada en vertical. |
| `<div>` | `modal-content` | Fondo blanco y borde. |
| `<div>` cabecera | `modal-header bg-primary text-white` | Cabecera azul con texto blanco. |
| `<h5>` | `modal-title` | Título del modal. |
| `<button>` cerrar | `btn-close btn-close-white` + `data-bs-dismiss="modal"` | Dibuja la X blanca y cierra el modal. |
| `<div>` cuerpo | `modal-body p-4` | Contenido con padding. |
| Grupos de campo | `mb-3` | Separación. |
| Labels | `form-label` | Etiquetas. |
| Inputs y textarea | `form-control` | Campos con estilo. |
| Select | `form-select` | Desplegable con estilo. |
| Contenedor de fecha y hora | `row mb-3` | Fila para poner dos campos lado a lado. |
| Campos de fecha y hora | `col-md-6` | Cada uno ocupa la mitad en tablet o más. |
| `<div role="alert">` | `alert alert-info mb-0` | Caja azul informativa sin margen inferior. |
| `<div>` footer | `modal-footer` | Zona de botones alineados a la derecha. |
| Botón cancelar | `btn btn-secondary` + `data-bs-dismiss="modal"` | Gris, cierra el modal. |
| Botón confirmar | `btn btn-primary` | Azul. Ya llama a `confirmarReserva()`. |

---

## Scripts ya proporcionados (no tocar)

- Bootstrap JS (bundle) al final del `body`: hace funcionar navbar, modal y alerts.
- Script de validación: añade `was-validated` al formulario con `needs-validation` si falla `checkValidity()`, y así se muestran los `invalid-feedback`.
- `confirmarReserva()`: cierra el modal y crea un alert de éxito que desaparece a los 5 segundos.

## Errores comunes

- La navbar no se despliega en móvil: comprueba que el id `navbarNav` coincide con `data-bs-target`, y que Bootstrap JS está antes de `</body>`.
- El modal no se abre: comprueba `data-bs-toggle="modal"` y que `data-bs-target="#reservaModal"` coincide con el id.
- La validación no funciona: el formulario necesita `needs-validation`, los inputs `required` y el script del final.
- Las cards no son responsive: falta `row` en el contenedor o las clases `col-12 col-md-6 col-lg-4`.
- Los colores no cambian: `reserves.css` debe ir después de bootstrap.css.
