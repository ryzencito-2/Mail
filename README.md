# README — Maquetador de mailings Prima

Proyecto para reconstruir mailings de **Prima AFP** (Credicorp) en HTML + CSS de correo a partir de una imagen de referencia, siguiendo reglas fijas de estructura, tipografía y entrega.

Todo el material de reglas vive en esta carpeta. No se buscan reglas en otro sitio.

---

## 1. Estructura del proyecto

```
maquetador-mailings/
├── AGENTS.md                 # Instrucciones del agente: proceso obligatorio
├── REGLAS.md                 # Reglas vigentes de maquetación (MANDA sobre todo lo demás)
├── MAQUETACION.md            # Módulos HTML copiables (esqueleto, saludo, párrafo, botón…)
├── README.md                 # Este archivo
├── plantillas/
│   └── Prima_exclusivo.html  # Cierre canónico (Credicorp, redes, nota legal)
├── entrada/                  # Imagen de referencia solo en casos extremos
└── salida/
    └── <nombre-mailing>/
        ├── <nombre-mailing>.html         # Archivo de trabajo
        └── <nombre-mailing>_clean.html   # Versión limpia para enviar
```

| Carpeta | Uso |
|---|---|
| `entrada/` | Imagen de referencia. Lo habitual es recibirla **por chat**; solo en casos extremos el usuario la deja aquí. Nunca se modifica el original. |
| `salida/<nombre>/` | HTML de trabajo + versión limpia de cada mailing. |
| `plantillas/` | Cierre canónico que se copia tal cual. |

---

## 2. Archivos de reglas y jerarquía

| Archivo | Qué controla |
|---|---|
| `AGENTS.md` | Quién soy yo en esta carpeta y el **proceso obligatorio** paso a paso. |
| `REGLAS.md` | **Manda.** Permitido/prohibido, texto, imágenes, espaciado, cierre, legal y versión limpia. Si hay choque con otro archivo, gana `REGLAS.md`. |
| `MAQUETACION.md` | Los **módulos HTML** que se copian: esqueleto, hero, imagen de contenido, saludo, párrafo, titular centrado, botón, cierre fijo, nota legal, medición rápida y orden de armado. |
| `plantillas/Prima_exclusivo.html` | Fuente del **cierre fijo** (imagen Credicorp, `<hr>`, `prima.com.pe`, iconos sociales). Se copia sin rediseñar. |

Antes de un mailing nuevo, leer solo: `AGENTS.md`, `REGLAS.md`, `MAQUETACION.md` y el cierre de la plantilla.

---

## 3. Flujo de trabajo (paso a paso)

1. **Recibir la imagen** por chat (o en `entrada/` en casos extremos). No se genera código al recibirla.
2. **Analizar la pieza completa**: bloques, textos, colores, imágenes y aires.
3. **Presentar la tabla de bloques** con ID, contenido visible y modalidad propuesta (imagen / texto / mixto).
4. **Preguntar la modalidad** de cada bloque. Si el usuario corrige («esto no es texto, es imagen»), la corrección es **firme**: no se vuelve a preguntar.
5. **Esperar la confirmación** de la estructura.
6. **Generar el HTML de trabajo** en `salida/<nombre>/<nombre>.html` con placeholders `URL_IMAGEN…`. **No se espera a las URLs**: el usuario las entrega después.
7. **Insertar las URLs** cuando lleguen: validar cada una (HTTP 200, tipo de imagen, ancho y alto reales) y colocarla con sus medidas. Si el ancho no es 500, va a **tamaño nativo centrado**. Nunca se inventan recursos.
8. **Textos**: se copian tal cual (palabras, negritas, colores, cortes), con los separadores de `REGLAS.md`.
9. **Legal**: se pide **al final, en texto plano**. No se transcribe desde la captura.
10. **Render**: si hay herramienta, renderizar a 600 px y comparar con la referencia; corregir **solo** lo que el usuario pida.
11. **Confirmación del usuario** → recién ahí se genera `_clean.html`.

---

## 4. Reglas clave resumidas

### 4.1 Tipografía

| Elemento | Tamaño |
|---|---|
| Saludo `Hola, [Nombre del cliente]:` | **24 px** fijo en todos los mailings |
| Párrafo que le sigue directamente al saludo | **18 px** fijo en todos los mailings |
| Resto de textos | Los indica el usuario pieza por pieza |
| Nota legal | Empieza en **16 px / 20 px**; si la línea más larga pasa de 500 px baja 16 → 14 → 12 → 10. **Mínimo 10 px / 16 px** |

- Fuente: `Arial, Helvetica, sans-serif`.
- Medir con Arial real, tolerancia ±2,5 %. Nunca estimar a ojo.
- Negrita: `<strong>`. Acento naranja: `<font color="FF4F00">` (sin `#`) dentro del `<strong>`.
- Cada párrafo va en su propio módulo; los saltos internos son `<br/>` en la misma celda.

### 4.2 Imágenes

- Validar cada URL: **HTTP 200, tipo de imagen, ancho y alto reales**.
- `width` y `height` iguales al archivo; `alt=""`; sin `style` en imágenes de contenido.
- Si el ancho no es 500 → tamaño nativo centrado.
- Un imagen lleva enlace **solo si el usuario da la URL** (nada de `#`, `google.com` ni `<a>` vacío):
  `<a href="..." target="_blank" style="text-decoration:none;">`.
- Si el usuario dice que algo es imagen, es imagen: no se vuelve a preguntar.

### 4.3 Espaciado

- Fila de separación: `<tr>  <td height="20">&nbsp;</td></tr>`
- Va **solo** entre dos imágenes o entre una imagen y un texto.
- **No** va entre dos textos seguidos (ese aire lo da el `padding-top`).
- Saludo: `padding-top: 30` y sin fila encima. El texto siguiente: `padding-top: 20`.
- Si el usuario cambia a mano una altura, **se conserva esa altura**.

### 4.4 Cierre y legal

- El cierre se copia de `MAQUETACION.md` / la plantilla. No se rediseña; solo cambia el texto legal (salvo pedido expreso del usuario).
- El legal se recibe en texto plano y se copia **byte a byte**: cifras, tildes, asteriscos y saltos. Cada salto entregado es un `<br/>`.
- URL del legal: enlace del **mismo color del párrafo**, subrayado, nunca naranja. Si viene partida después de `https://`, ese corte queda **dentro** del mismo enlace.
- Si no hay legal, no se crea el bloque (el mailing cierra con el pie fijo).

### 4.5 Prohibido

JavaScript, frameworks, `<div>`, clases, ids, `<style>` en el `<head>`, `margin`, media queries, botones HTML, `alt` con texto, `<b>`, `font-weight`, `&nbsp;` para trabar renglones. Solo HTML/CSS de correo: tablas, estilos inline, Arial.

---

## 5. Cómo se arma el HTML

- **Lienzo 600 px**, texto útil 500 px (50 px a cada lado).
- Cada bloque es una fila con tres tablas (exterior, intermedia e interna), todas con `border="0" cellpadding="0" cellspacing="0"`; la intermedia lleva `align="center"`.
- Los módulos se copian de `MAQUETACION.md` cambiando solo contenido, URLs y medidas reales.
- Orden de armado: esqueleto → bloques de arriba abajo → separadores → cierre fijo → legal (si lo hay) → fila final de 20.

Ejemplo de fila separadora:

```html
<tr>  <td height="20">&nbsp;</td></tr>
```

---

## 6. Entrega: trabajo vs. limpio

| | Archivo de trabajo | Archivo limpio |
|---|---|---|
| Nombre | `<nombre>.html` | `<nombre>_clean.html` |
| Comentarios de bloque | Permitidos (`<!-- B01: … -->`) | Ninguno |
| Saludo | `Hola, [Nombre del cliente]:` | `Hola, {{ personalization_token('contact.firstname', '-') }}:` |
| Cuándo se crea | Al confirmar la estructura | Solo cuando el usuario confirma que está bien |

- El limpio **nunca se edita a mano**: cualquier corrección se hace en el trabajo y se regenera el limpio.
- Se verifica que ambos archivos sean idénticos salvo comentarios y token.

---

## 7. Mailings entregados

| Carpeta | Tema | Legal |
|---|---|---|
| `salida/prima-noviembre/` | Resumen de noviembre, Fondo 1 (4.29%) | Sí, 10 px / 16 px |
| `salida/prima-qore-bcp/` | Alianza Prima–BCP, beneficios Qore | Sí, 14 px / 18 px |
| `salida/prima-cuenta-sueldo/` | Cuenta Sueldo BCP (3 cajas) | En blanco |
| `salida/prima-millas-latam/` | Millas LATAM Pass o efectivo | Sí, 14 px / 18 px |

---

## 8. Checklist para un mailing nuevo

1. Leer `AGENTS.md`, `REGLAS.md`, `MAQUETACION.md` y el cierre de la plantilla.
2. Recibir la imagen y analizarla.
3. Presentar la tabla de bloques y esperar correcciones de modalidad.
4. Confirmada la estructura → crear `salida/<nombre>/<nombre>.html` con placeholders.
5. Recibir URLs → validar (200, tipo, medidas) → insertar.
6. Recibir el legal en texto plano → medir tamaños (16 → 14 → 12 → 10).
7. Renderizar y comparar si hay herramienta; corregir solo lo pedido.
8. Confirmación del usuario → generar `_clean.html` y verificar la diff.

---

## 9. Errores frecuentes

- Generar HTML antes de que el usuario confirme la estructura.
- Heredar bloques o marcado de un mailing anterior (cada pieza se analiza desde su propia imagen).
- Inventar URLs, textos, colores o enlaces.
- Transcribir el legal desde la captura en vez de pedirlo en texto plano.
- Medir el texto a ojo en vez de con Arial real.
- Meter fila separadora entre dos textos seguidos.
- Editar el `_clean.html` a mano.
