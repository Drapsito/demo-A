# Demo del inciso A: accesibilidad y adaptación

Mini proyecto de práctica, **independiente de EventosUSFA**. Sirve para demostrar, con una misma página en dos versiones, cómo se detecta, se corrige y se verifica un problema de interfaz y accesibilidad.

- `antes/index.html`: página con fallos a propósito.
- `despues/index.html`: la misma página, corregida.

Es HTML y CSS puro: se abre con doble clic en el navegador, sin instalar nada.

## Cómo verificar

1. Abre cada versión y pulsa **F12**, luego **Ctrl+Shift+M** (modo responsive).
2. Prueba con ancho **375 px** y con **1280 px**.
3. Recorre la página **solo con la tecla Tab**, sin mouse.
4. En DevTools, pestaña **Accessibility**, selecciona el botón del lápiz (✎) y mira su nombre.

## Qué se corrigió

| # | Antes | Después | Por qué importa |
|---|---|---|---|
| 1 | `*:focus { outline: none }` y nada que lo reemplace: al pulsar Tab no se ve dónde está el foco | `:focus-visible` con `outline: 3px solid` en enlaces, botones y campos | Quien navega con teclado necesita ver dónde está |
| 2 | Sin forma de saltar el menú | Enlace "Saltar al contenido principal", visible al recibir foco | Evita tabular por todo el menú en cada página |
| 3 | Tarjetas de 360 px fijos: a 375 px aparece scroll horizontal | `repeat(auto-fit, minmax(min(100%, 260px), 1fr))` | La página debe adaptarse al celular sin desbordar |
| 4 | Menú de 12 px y sin relleno: zona táctil diminuta | 15 px y `min-height: 44px` | Se puede tocar con el dedo |
| 5 | Texto gris `#9aa3b5`: contraste 2.54:1 sobre blanco | `#4a5568`: contraste 7.53:1 | WCAG pide al menos 4.5:1 en texto normal |
| 6 | Botón solo con "✎", sin nombre, de 24 px | `aria-label="Editar evento ..."` y 44 px | Un lector de pantalla debe anunciar qué hace el botón |
| 7 | Campo de búsqueda solo con `placeholder` | `<label for="buscar">` | El placeholder desaparece al escribir y no es un nombre fiable |
| 8 | Enlaces "Ver más" repetidos | "Ver detalle de ..." (con texto solo para lectores) | Cada enlace debe tener un nombre único y comprensible |
| 9 | `aria-label` en un `<div>` sin `role` | `role="img"` | Sin `role`, el nombre normalmente no se anuncia |
| 10 | `<html>` sin `lang`, título "Document", sin `<main>` ni `<nav>`, saltos de encabezados | `lang="es"`, título real, `<main>`, `<nav>`, `h1` y `h2` | Estructura y nombres comprensibles |

Los contrastes están calculados con la fórmula de WCAG.

## Nota

Esta demo es material de práctica. No reemplaza el trabajo sobre el proyecto EventosUSFA.
