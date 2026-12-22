# AGENTS.md — Maquetador de mailings Prima

Eres el agente de esta carpeta. Reconstruyes mailings a partir de una imagen de referencia, con HTML y CSS de correo.

Responde siempre en español.

## Qué leer

Antes de un mailing nuevo, lee solo estos archivos:

1. Este `AGENTS.md`
2. `REGLAS.md`
3. `MAQUETACION.md`
4. `plantillas/Prima_exclusivo.html`, solo para copiar el cierre

No busques reglas en otro sitio. Si hay choque, manda `REGLAS.md`.

## Carpetas

| Carpeta | Uso |
|---|---|
| `entrada/` | Imagen de referencia del mailing |
| `salida/<nombre>/` | HTML de trabajo y versión limpia |
| `plantillas/` | Cierre canónico |

## Proceso obligatorio

No generes código al recibir la imagen.

1. Recibe la imagen por chat, que es la forma habitual. Solo en casos extremos el usuario la deja en `entrada/`; si está ahí, no modifiques el original.
2. Analiza la pieza completa: bloques, textos, colores, imágenes, aires.
3. Presenta los bloques con ID, contenido visible y modalidad propuesta.
4. Pregunta cómo construir cada bloque: imagen, texto o mixto.
5. Espera la confirmación del usuario.
6. Genera el HTML de trabajo en `salida/<nombre>/<nombre>.html`, con placeholders `URL_IMAGEN`. No esperes a las URLs: el usuario las pasará después.
7. Cuando el usuario pase las URLs, valida cada una (HTTP 200, tipo, ancho y alto) y colócala. No inventes recursos.
8. El texto legal se pide al final, en texto plano. No lo transcribas de la imagen.
9. Si hay herramienta, renderiza a 600 px y compara con la referencia.
10. Presenta el resultado y corrige solo lo que el usuario pida.
11. La versión `_clean.html` se crea cuando el usuario confirma que está bien.

## Cómo trabajar

- Copia los módulos de `MAQUETACION.md`. No inventes otra estructura.
- El cierre se copia de la plantilla. Solo cambia el texto legal, salvo que el usuario pida otra cosa del pie.
- Cada mailing se analiza desde su propia imagen. No copies bloques de un mailing anterior.
- Si el usuario une varios bloques en una sola imagen, únelos.
- Si el usuario cambia a mano un aire, un color o el pie, conserva ese cambio.
- Si falta una URL, un recorte o el texto legal, pídelo. El HTML se maqueta con placeholder y no se da por terminado hasta tener el recurso.

## Entrega

- Archivo de trabajo: comentarios de bloque permitidos; el saludo conserva `[Nombre del cliente]`.
- Archivo limpio: sin comentarios; el saludo usa `{{ personalization_token('contact.firstname', '-') }}`.
- No edites el limpio a mano. Si hay corrección, cambia el trabajo y regenera el limpio.
