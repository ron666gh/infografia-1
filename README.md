Infografía Interactiva — Retorno al Diseño Universal
Infografía web construida en un único archivo HTML sin dependencias externas. Presenta cinco reflexiones críticas sobre los límites del Diseño Universal para el Aprendizaje (DUA) en la educación superior, con micro-interacciones CSS puras en cada tarjeta.

HTML5CSS3Sin dependenciasLicencia

📋 Tabla de contenidos
Vista previa
Estructura del archivo
Arquitectura CSS
Sistema de animaciones
Paleta y variables de diseño
Responsive — breakpoints
Accesibilidad
Guía de personalización
Estructura semántica
Créditos
🖼️ Vista previa
Cada tarjeta de la infografía incluye, al pasar el cursor:

Elevación de la tarjeta con sombra ampliada.
Semicírculo rotativo dentro del contenedor de ícono (azul → verde).
Resaltado de título que se despliega de izquierda a derecha.
Onda SVG animada que aparece bajo el título.
Resaltado de descripción con retardo respecto al título.
Micro-escala del emoji (1.0× → 1.18×).
📁 Estructura del archivo
index.html
├── <head>
│ ├── Meta tags (charset, viewport)
│ ├── <title>
│ └── <style> ← Todo el CSS (12 secciones)
└── <body>
└── <main>
├── <header> ← Título + subtítulo
├── <ul.infografia>
│ ├── <li> ×5 ← Tarjetas interactivas
│ │ ├── .icono-contenedor > .emoji
│ │ └── .contenido > .titulo-envoltura > h2 + p
└── <footer> ← Fuente y autor

text


No se utilizan archivos externos: ni CSS, ni JavaScript, ni fuentes, ni imágenes. Todo es autocontenido.

---

## 🏗️ Arquitectura CSS

El archivo `<style>` está organizado en **12 secciones numeradas** con comentarios de separación:

| Sección | Contenido |
|---------|-----------|
| 1 | Reset (`box-sizing: border-box`) y declaración de variables `:root` |
| 2 | Base tipográfica y fondo del `body` (gradientes radiales sutiles) |
| 3 | Contenedor principal (`max-width: 820px`, centrado) |
| 4 | Encabezado: barra decorativa verde (`::before`), título, subtítulo |
| 5 | Lista semántica `<ul.infografia>` y estilos base de cada `<li>` |
| 6 | Contenedor del ícono: semicírculo `::before` con rotación |
| 7 | Contenido de texto: título con resaltado animado + descripción |
| 8 | Onda SVG en base64 (`::after` sobre `.titulo-envoltura`) |
| 9 | Pie de página: fuente y autor |
| 10 | Accesibilidad: `focus-within` con outline verde |
| 11 | Responsive tablet (`≥ 640px`) |
| 12 | Responsive escritorio (`≥ 1024px`) |

---

## ✨ Sistema de animaciones

Todas las animaciones usan **CSS puro** (transiciones y `@keyframes`). No hay JavaScript.

### 1. Semicírculo rotativo

Estado normal: mitad superior azul
Estado hover: rota 180° → pasa a mitad inferior verde

text


- Técnica: `transform-origin: center bottom` + `rotate(180deg)`.
- Curva por defecto: `cubic-bezier(0.4, 0, 0.2, 1)` (Material Design).
- Duración por defecto: `0.55s`.

### 2. Resaltado desplegable de título

background-size: 0% 100% → 100% 100%

text


- Técnica: degradado lineal verde semitransparente que se "despliega" horizontalmente.
- Duración por defecto: `0.5s`.

### 3. Resaltado desplegable de descripción

- Mismo principio que el título, pero con degradado azul más tenue.
- Duración: `0.6s` con **retardo de `0.12s`** para crear efecto cascada.

### 4. Onda SVG animada

@keyframes ondular {
from { background-position: 0 0; }
to { background-position: 200px 0; }
}

text


- El SVG es un trazo sinusoidal codificado en **base64** directamente en `background-image`.
- Se repite horizontalmente con `repeat-x`.
- Aparece con `opacity: 0 → 1` y se desplaza infinitamente.
- Duración del desplazamiento: `1s`.

### 5. Elevación de tarjeta

```css
transform: translateY(-3px);
box-shadow: 0 10px 36px rgba(42,75,124,0.13), ...;
6. Micro-escala del emoji
css

transform: scale(1.18);
Diagrama de secuenciamiento al hover
text

0.00s ─── Elevación de tarjeta
0.00s ─── Cambio de borde (azul → verde)
0.00s ─── Inicio rotación del semicírculo (dura 0.55s)
0.00s ─── Inicio resaltado del título (dura 0.5s)
0.00s ─── Aparición de la onda SVG (dura 0.35s)
0.00s ─── Inicio micro-escala del emoji (dura 0.35s)
0.12s ─── Inicio resaltado de la descripción (dura 0.6s)
🎨 Paleta y variables de diseño
css

:root {
    --azul:      #2A4B7C;   /* Primario: títulos, bordes, semicírculos */
    --verde:     #37B34A;   /* Acento: onda, hover, resaltados */
    --gris:      #F4F4F9;   /* Fondo general */
    --blanco:    #ffffff;   /* Fondo de tarjetas */
    --texto:     #1a1a2e;   /* Texto base */
    --texto-sec: #4a4a6a;   /* Texto secundario */
}
El fondo del body incluye dos gradientes radiales superpuestos para dar profundidad sutil sin usar imágenes:

css

background-image:
    radial-gradient(circle at 15% 20%, rgba(42,75,124,0.04) 0%, transparent 50%),
    radial-gradient(circle at 85% 75%, rgba(55,179,74,0.04) 0%, transparent 50%);
📱 Responsive — breakpoints
Diseño Mobile First. Los estilos base son para móvil; los media queries escalan hacia arriba.

Breakpoint
Elementos que escalan
Base (< 640px)	Título 1.6rem, ícono 66px, padding 1.35rem
≥ 640px (tablet)	Título 2.1rem, ícono 74px, padding 1.75rem
≥ 1024px (escritorio)	Título 2.6rem, ícono 82px, padding 2rem, border-radius 18px

Elementos que cambian entre breakpoints:

body → padding
header::before → ancho de barra decorativa
header h1 → font-size
ul.infografia → gap entre tarjetas
.icono-contenedor → tamaño, grosor de borde, border-radius del semicírculo
.emoji → font-size
.titulo-envoltura h2 → font-size
.contenido p → font-size, line-height
.titulo-envoltura::after → altura de la onda SVG
♿ Accesibilidad
Técnica
Implementación
HTML semántico	<main>, <header>, <ul>, <li>, <footer>
Navegación por teclado	tabindex="0" en cada <li>
Focus visible	:focus-within con outline verde de 3px y offset de 3px
Contenido decorativo oculto	aria-hidden="true" en contenedores de íconos
Contraste	Texto #1a1a2e sobre fondo #F4F4F9 (contraste > 12:1)
Sin dependencia de JS	Todas las interacciones funcionan sin JavaScript
Sin dependencia de color único	Las interacciones combinan color + movimiento + sombra

🔧 Guía de personalización
Todos los puntos de ajuste están señalados con ⏱️ en los comentarios del CSS.

Cambiar colores
Modifica las variables en :root:

css

:root {
    --azul:  #tu-primario;
    --verde: #tu-acento;
}
Esto actualiza automáticamente: bordes, semicírculos, onda SVG (si regeneras el base64), resaltados y focus.

Nota: La onda SVG está codificada en base64 con el color #37B34A hardcodeado. Para cambiarla, genera un nuevo SVG con el color deseado y conviértelo a base64.

Ajustar velocidad de las animaciones
Efecto
Propiedad
Valor por defecto
Rápido
Lento
Elevación de tarjeta	transition en li	0.4s / 0.35s	0.2s	0.6s
Rotación del semicírculo	transition en ::before	0.55s	0.3s	0.9s
Resaltado del título	background-size transition	0.5s	0.25s	0.8s
Resaltado de la descripción	background-size transition	0.6s	0.3s	1s
Aparición de la onda	opacity transition	0.35s	0.15s	0.6s
Desplazamiento de la onda	animation duration	1s	0.5s	2s
Micro-escala del emoji	transition en .emoji	0.35s	0.15s	0.6s

Cambiar la curva de aceleración del semicírculo
css

/* Suave (por defecto — Material Design) */
transition: transform 0.55s cubic-bezier(0.4, 0, 0.2, 1);

/* Lineal */
transition: transform 0.55s ease-in-out;

/* Con rebote */
transition: transform 0.55s cubic-bezier(0.68, -0.55, 0.27, 1.55);
Cambiar dirección de la onda
css

/* Normal (izquierda → derecha) */
animation: ondular 1s linear infinite normal;

/* Reversa (derecha → izquierda) */
animation: ondular 1s linear infinite reverse;
Cambiar el retardo cascada entre título y descripción
css

/* Simultáneos */
background-size 0.6s ease 0s;

/* Por defecto (descripción 0.12s después) */
background-size 0.6s ease 0.12s;

/* Más separado */
background-size 0.6s ease 0.25s;
Agregar o eliminar tarjetas
Copia o elimina bloques <li> dentro de <ul class="infografia">. No hay límite técnico. Cada tarjeta es independiente:

Cambiar el ancho máximo
css

main {
    max-width: 820px; /* Valor actual */
    /* Prueba: 680px para más compacto, 960px para más espaciado */
}
🏛️ Estructura semántica
text

<body>
  <main>                          ← Landmark principal
    <header>                      ← Encabezado del contenido
      <h1>                        ← Único H1 de la página
      <p>                         ← Subtítulo / descripción
    <ul class="infografia">       ← Lista semántica (no divs genéricos)
      <li tabindex="0"> ×5        ← Cada ítem es enfocable
        <div aria-hidden="true">  ← Ícono decorativo, oculto a lectores
        <div>                     ← Contenido textual
          <h2>                    ← Subtítulos de igual jerarquía
          <p>                     ← Descripción
    <footer>                      ← Pie: metadatos y atribución
Decisiones semánticas:

Se usa <ul> en lugar de <div> porque los ítems representan una lista de reflexiones, no un layout genérico.
aria-hidden="true" en los íconos evita que los lectores de pantalla anuncien emojis sin contexto.
tabindex="0" en los <li> permite navegación por teclado sin necesidad de JavaScript.
📄 Créditos
Contenido: Basado en el artículo Considering the sensory and social needs of disabled students in higher education (DOI: 10.1177/14782103241240808)
Diseño y desarrollo: Ronald Aguirre
Técnologías: HTML5 puro + CSS3 puro — cero dependencias
📝 Licencia
MIT — Puedes usar, modificar y distribuir este archivo libremente con atribución.
