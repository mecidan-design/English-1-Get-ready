# English 1: Get ready!

Práctica digital de inglés para 5to grado, hecha a partir de
*My English Booklet — 5th Grade*, de la Prof. Shirly.

**Sitio:** https://mecidan-design.github.io/English-1-Get-ready/

## Qué hay

| Página | Qué es |
|---|---|
| `index.html` | Portada y mapa de los siete niveles |
| `level-1-hello-who-am-i.html` | Level 1 — Hello! Who Am I? |
| `level-2-numbers-and-colors.html` | Level 2 — Numbers and Colors |
| `level-3-surviving-the-classroom.html` | Level 3 — Surviving the Classroom |
| `level-4-the-animal-world.html` | Level 4 — The Animal World |
| `level-5-what-we-can-do.html` | Level 5 — What We Can Do |
| `level-6-my-week-and-the-clock.html` | Level 6 — My Week and the Clock |
| `level-7-the-past-and-comparisons.html` | Level 7 — The Past and Comparisons |
| `arcade.html` | Los cinco juegos |

Cada nivel trae las tres partes del módulo, la lectura, el desafío y la
autoevaluación, con los siete módulos completos.

## Cómo está hecho

Un solo archivo HTML por página, sin dependencias: **abre sin internet**.
Vanilla JS, cero frameworks, sin fuentes externas y **sin sonido de ninguna
clase**. Las imágenes del booklet van incrustadas como `data:` URI.

Cada página tiene tres bloques `<script>` separados a propósito:

- `assets-block` — las imágenes
- `data-block` — **solo contenido**, cero referencias al DOM
- `engine-block` — **solo motor**, no sabe nada del contenido

Que el bloque de datos corra solo en Node es lo que hace posible auditar el
contenido sin navegador. Si se mezclan, se pierde toda la verificación.

## Reglas que no se negocian

1. Todas las páginas terminan con `Created by Prof. Dan Mecikovsky` → https://mecidan-design.github.io/.
2. El texto del booklet va **literal**, con sus erratas. Los defectos se
   avisan aparte, no se corrigen.
3. Todo lo que ve el alumno, en inglés.
4. Sin sonido.
5. Ningún vocabulario fuera del booklet.
6. **Las opciones se barajan en cada carga de página, sin excepción**, en
   todo choice, True/False, match y juego.
7. Los ejercicios sin una sola respuesta posible (*Your Turn*, *Challenge*,
   la autoevaluación) son escritura libre y **no se corrigen**: no se inventa
   un chequeo donde no lo hay.

## Verificadores

Viven fuera de este repo, en la carpeta de fuentes, y hay que correrlos los
tres antes de publicar:

- `comparar-docx-5to.py` — reabre el `.docx` original y compara celda por
  celda y palabra por palabra. Es el más fuerte: prueba que la transcripción
  es exacta.
- `verificar-5to.js` — que los bloques compilen solos, que no haya audio, que
  toda solución que la pantalla muestra la acepte su propio corrector, que el
  vocabulario no se salga del booklet y que el footer esté.
- `verificar-azar-5to.js` — sortea 5.000 cargas por página con la función real
  de la página y avisa si la respuesta correcta tiene un lugar preferido.
