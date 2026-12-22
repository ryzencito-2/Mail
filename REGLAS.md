# REGLAS.md — Reglas vigentes

Estas reglas mandan al maquetar. El HTML de cada módulo está en `MAQUETACION.md`.

## Permitido y prohibido

Permitido: HTML y CSS de correo. Tablas, estilos inline, Arial.

Prohibido: JavaScript, React, Vue, Angular, Tailwind, Bootstrap, frameworks, `<div>`, clases, ids, `<style>` en el `<head>`, `margin`, media queries, botones HTML, `alt` con texto, `<b>`, `font-weight`.

No generes, edites ni recrees imágenes. Usa solo URLs o archivos que entregue el usuario.

## Texto

- Copia el texto tal cual: palabras, saltos, negritas, colores y cortes.
- Tamaño fijo en todos los mailings: el saludo `Hola, [Nombre del cliente]:` es **24 px** y el párrafo que le sigue directamente es **18 px**. Los demás tamaños los indica el usuario pieza por pieza.
- Si el usuario entrega un recorte, ese recorte manda sobre la imagen completa.
- No parafrasees, no completes y no inventes saltos.
- Cada párrafo va en su propio módulo.
- El salto dentro de un bloque se hace con `<br/>` en la misma celda.
- No uses `&nbsp;` para trabar un renglón.
- Negrita: `<strong>`.
- Acento naranja: `<font color="FF4F00">` dentro del `<strong>`, sin `#`.
- Acento dorado, si el usuario lo pide: `<font color="816807">`.
- Si el usuario dice «justificado», el bloque llena el ancho del módulo sin cambiar el texto ni los cortes: `text-align: justify; text-align-last: justify`.
- Mide el tamaño con Arial real. No lo estimes a ojo. Tolerancia: ±2.5 %.
- Declara `line-height` solo si el interlineado de la captura no es el nativo.

## Imágenes

- Modalidad corregida: si el usuario dice «esto no es texto, es imagen» (o al revés), el bloque se queda como él diga y no se vuelve a preguntar. La URL de esa imagen la entrega él cuando toque. El flujo de trabajo no cambia.
- Valida cada URL: HTTP 200, tipo de imagen, ancho y alto reales.
- `width` y `height` iguales al archivo. `alt=""`. Sin `style` en imágenes de contenido.
- Si el ancho no es 500, deja el tamaño nativo y centra.
- Una imagen lleva enlace solo si el usuario da la URL. Nada de `google.com`, `#` ni `<a>` vacío.
- Si el enlace envuelve la imagen: `<a href="..." target="_blank" style="text-decoration:none;">`.
- Si falta el recurso, pídelo. No lo sustituyas ni lo inventes: el HTML se maqueta con placeholder y se cierra cuando llegue.

## Espaciado

- La fila de separación es siempre `<tr>  <td height="20">&nbsp;</td></tr>`.
- Va solo entre dos imágenes, o entre una imagen y un texto.
- No va entre dos textos seguidos. Ese aire lo da el `padding-top` del módulo.
- El saludo usa `padding-top: 30` y no lleva fila encima.
- El texto siguiente usa `padding-top: 20`.
- Debajo de la nota legal va otra fila de 20, antes de cerrar la tabla de 600.
- Si el usuario cambia a mano una altura, conserva esa altura.

## Cierre y legal

- El cierre se copia. No se rediseña.
- Lo único que cambia es el texto legal.
- Si el usuario pide cambiar color, iconos o URLs del pie, hazlo solo en ese mailing.
- El legal se recibe al final, en texto plano.
- Copia byte a byte: cifras, tildes, asteriscos y saltos.
- Cada salto entregado es un `<br/>`. Ni más ni menos renglones.
- Empieza en 16 px / 20 px. Si la línea más larga pasa de 500 px, baja de 2 en 2 px: 16 → 14 / 18 → 12 → 10. Mínimo 10 px / 16 px.
- Si a 10 px no cabe, detente y avisa.
- Una URL del legal es enlace del mismo color del párrafo, subrayada. No uses naranja.
- Si la URL viene partida después de `https://`, deja ese corte dentro del mismo enlace.

## Versión limpia

- Créala solo cuando el usuario confirme que el mailing está bien.
- Quita comentarios. No reformatees nada más.
- Sustituye `[Nombre del cliente]` por `{{ personalization_token('contact.firstname', '-') }}` solo en el limpio.
- El archivo de trabajo conserva `[Nombre del cliente]`.
- Si piden una versión 2 o 3, cambia solo lo que el usuario indique: imágenes, legal u otra pieza.

## No hacer

- No generar HTML antes de que el usuario confirme los bloques.
- No heredar la lista de bloques ni el marcado de un mailing parecido.
- No unir, partir ni quitar bloques sin que el usuario lo pida o sin una razón visual clara.
- No inventar textos, enlaces, colores ni imágenes.
- No transcribir el legal desde la captura.
- No «limpiar» rarezas del cierre: la barra de 603 px, el `<hr>` y los iconos se copian igual.
- No afirmar que comparaste el render si no lo renderizaste.
