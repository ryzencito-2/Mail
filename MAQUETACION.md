# MAQUETACION.md — Cómo se arma el mailing

Copia estos módulos. Cambia solo contenido, URLs y medidas reales.

## Esqueleto

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
<title>AFP Prima</title>
</head>
<body style="margin:0; padding:0;">
<table width="600" border="0" bgcolor="#FFF" align="center" cellpadding="0" cellspacing="0" style="box-sizing:border-box;background-color:rgb(255,255,255)">

</table>
</body>
</html>
```

Lienzo 600 px. Texto útil 500 px, con 50 px a cada lado. Cada bloque es una fila con tres tablas: exterior, intermedia e interna. Todas llevan `border="0" cellpadding="0" cellspacing="0"`. La intermedia lleva `align="center"`.

## Colores por defecto

| Uso | Valor |
|---|---|
| Naranja | `#FF4F00` |
| Texto | `#45494E` |
| Fondo | `#FFFFFF` |
| Línea del pie | `#8a6a3e` |
| Fuente | `Arial, Helvetica, sans-serif` |

Si el usuario pide otros colores, usa esos en ese mailing.

## Separador

```html
<tr>  <td height="20">&nbsp;</td></tr>
```

## Hero 600

```html
<tr>
<td width="600" colspan="2" valign="top">
<table width="600" border="0" align="center" cellpadding="0" cellspacing="0">
<tr>
<td>
<table width="600" border="0" cellspacing="0" cellpadding="0">
<tr>
<td><img src="URL_IMAGEN" width="600" height="ALTO" alt=""/></td>
</tr>
</table>
</td>
</tr>
</table>
</td>
</tr>
```

Si el usuario da enlace, envuelve la imagen en `<a>`.

## Imagen de contenido

Usa el ancho real. 500 es el caso habitual. Si mide otra cosa, centra esa medida.

```html
<tr>
<td width="600" colspan="2" valign="top">
<table width="500" border="0" align="center" cellpadding="0" cellspacing="0">
<tr>
<td>
<table width="500" align="center" border="0" cellspacing="0" cellpadding="0">
<tr>
<td><img src="URL_IMAGEN" width="500" height="ALTO" alt=""/></td>
</tr>
</table>
</td>
</tr>
</table>
</td>
</tr>
```

Imagen 400 de ancho: la tabla interna pasa a 400 y, si el módulo lo pide, lleva `<br/>` delante de la imagen.

## Saludo

```html
<tr>
<td width="600" colspan="2" valign="top">
<table width="600" border="0" align="center" cellpadding="0" cellspacing="0">
<tr>
<td>
<table width="600" border="0" cellspacing="0" cellpadding="0">
<tr>
<td style="text-align: left; font-size: 24px; font-family: Arial, Helvetica, sans-serif; color: #FF4F00; vertical-align: top; padding-top: 30px; padding-left: 50px; padding-right: 50px"><strong>Hola, [Nombre del cliente]:</strong></td>
</tr>
</table>
</td>
</tr>
</table>
</td>
</tr>
```

Si la referencia no es naranja, usa el color medido o el que pida el usuario.

## Párrafo

```html
<tr>
<td width="600" colspan="2" valign="top">
<table width="600" border="0" align="center" cellpadding="0" cellspacing="0">
<tr>
<td>
<table width="600" border="0" cellspacing="0" cellpadding="0">
<tr>
<td style="text-align: left; font-size: 18px; font-family: Arial, Helvetica, sans-serif; color: #45494E; vertical-align: top; padding-top: 20px; padding-left: 50px; padding-right: 50px">Texto de bajada. La parte a destacar va en <strong>negrita</strong>.</td>
</tr>
</table>
</td>
</tr>
</table>
</td>
</tr>
```

Ajusta tamaño, color, alineación e interlineado a lo medido en esa pieza.

## Titular centrado

```html
<tr>
<td width="600" colspan="2" valign="top">
<table width="600" border="0" align="center" cellpadding="0" cellspacing="0">
<tr>
<td>
<table width="600" border="0" cellspacing="0" cellpadding="0">
<tr>
<td style="text-align: center; font-size: 24px; font-family: Arial, Helvetica, sans-serif; color: #45494E; vertical-align: top; padding-top: 20px; padding-left: 50px; padding-right: 50px; padding-bottom: 30px"><strong>Primera línea<br/><font color="FF4F00">segunda línea</font></strong></td>
</tr>
</table>
</td>
</tr>
</table>
</td>
</tr>
```

## Botón 200×50

```html
<tr>
<td width="200" colspan="2" valign="top">
<table width="200" border="0" align="center" cellpadding="0" cellspacing="0">
<tr>
<td>
<table width="200" align="center" border="0" cellspacing="0" cellpadding="0">
<tr>
<td><a href="URL" target="_blank" style="text-decoration:none;"><img src="URL_IMAGEN" width="200" height="50" alt=""/></a></td>
</tr>
</table>
</td>
</tr>
</table>
</td>
</tr>
```

El botón lleva enlace solo si el usuario da la URL.

## Cierre fijo

Copia este bloque desde `plantillas/Prima_exclusivo.html`, desde la imagen Credicorp hasta la nota legal. No cambies medidas, iconos ni URLs, salvo pedido expreso del usuario.

```html
<tr>
<td width="500" colspan="2" valign="top">
<table width="500" border="0" align="center" bgcolor="#FFFFFF" cellpadding="0" cellspacing="0">
<tr>
<td>
<table width="500" border="0" cellspacing="0" cellpadding="0">
<tr>
<td><img src="https://mcusercontent.com/952d91307a72a094de66a80c3/images/220eab9a-0419-e1dc-065d-e5587990b31d.jpg" width="500" height="75" alt=""/></td>
</tr>
</table>
</td>
</tr>
</table>
</td>
</tr>

	<tr>  <td height="20">&nbsp;</td></tr>
<tr>
<td width="600" colspan="2">
<hr size="1" width="500" color="#8a6a3e">
</td>
</tr>

<tr>
<td width="600" colspan="2" valign="top" style="border-top:0px solid #CCC; background:#fff;">
<table width="600" height="40px" border="0" align="center" cellpadding="0" cellspacing="0">
<tr>
<td width="50px">&nbsp;</td>
<td width="350px">
<table width="100%" border="0" cellspacing="0" cellpadding="0">
<tr>
<td align="left"><a href="http://www.prima.com.pe" target="_blank" style="text-decoration:none;"><span style="font-family:sans-serif; margin:0px; padding:0px; color:#FF4F00; font-size:16px;"><strong>prima.com.pe</strong></span></a></td>
</tr>
</table>
</td>
<td width="160px">
<table width="100%" border="0" cellspacing="0" cellpadding="0">
<tr>
<td width="160">
<table width="150" border="0" cellspacing="0" cellpadding="0">
<tr>
<td width="35px"><a href="https://www.facebook.com/PrimaAFP" target="_blank" style="text-decoration:none;"><img src="https://mcusercontent.com/27fd78d17d5cf84a3a161bbdf/images/e50e2369-1c5d-ab75-2c05-d9436075b404.png" width="35" height="36" style="border:none;" /></a></td>
<td width="35px"><a href="https://www.instagram.com/primaafp/" target="_blank" style="text-decoration:none;"><img src="https://mcusercontent.com/27fd78d17d5cf84a3a161bbdf/images/aabde433-604f-7784-a0fe-0c52f07f06c0.png" width="35" height="36" style="border:none;" /></a></td>
<td width="35px"><a href="https://pe.linkedin.com/company/prima-afp" target="_blank"><img src="https://mcusercontent.com/27fd78d17d5cf84a3a161bbdf/images/75a9b422-38f7-cf69-dc7f-5db61bd6600f.png" width="35" height="36" style="border:none;" /></a></td>
<td width="35px"><a href="https://www.youtube.com/user/AFPPrima" target="_blank" style="text-decoration:none;"><img src="https://mcusercontent.com/27fd78d17d5cf84a3a161bbdf/images/bd92d065-cce4-1c1e-3142-2792e1d4a223.png" width="35" height="36" style="border:none;" /></a></td>
</tr>
</table>
</td>
</tr>
</table>
</td>
<td width="43px" align="center" style="background-color: #FFFFFF;">
<table width="43" border="0" cellspacing="0" cellpadding="0">
<tr>
<td align="center"><img src="https://mcusercontent.com/27fd78d17d5cf84a3a161bbdf/images/1ef8bbd6-700a-9519-01be-ba0bfc8f8cf0.png" width="43" height="67"></td>
</tr>
</table>
</td>
</tr>
</table>
</td>
</tr>
```

LinkedIn, en la plantilla, no lleva `text-decoration:none`. Déjalo así.

## Nota legal

```html
<tr>
<td width="600" colspan="2" valign="top">
<table width="600" border="0" align="center" cellpadding="0" cellspacing="0">
<tr>
<td>
<table width="600" border="0" cellspacing="0" cellpadding="0">
<tr>
<td style="text-align: left; font-size: 14px; font-family: Arial, Helvetica, sans-serif; color: #45494E; vertical-align: top; padding-top: 15px; padding-left: 50px; padding-right: 50px; line-height: 18px">TEXTO_LEGAL</td>
</tr>
</table>
</td>
</tr>
</table>
</td>
</tr>

<tr>  <td height="20">&nbsp;</td></tr>
```

Sustituye `TEXTO_LEGAL` por el texto entregado, con sus `<br/>`. Si hay que bajar el tamaño, cambia solo `font-size` y `line-height`.

Enlace legal:

```html
<a href="https://www.sbs.gob.pe/Estadísticas" target="_blank" style="color:#45494E; text-decoration:underline;">https://<br/>www.sbs.gob.pe/Estadísticas</a>
```

## Medición rápida

1. Si la captura no mide 600 px de ancho, escala con `600 / ancho`.
2. Mide el ancho de cada línea con Arial.
3. Elige el `font-size` cuyo ancho real quede más cerca, dentro de ±2.5 %.
4. Tras renderizar a 600 px, si un texto queda alto o bajo, corrige su `padding-top`. No cambies la fila de 20.

## Orden de armado

1. Esqueleto.
2. Bloques del cuerpo, de arriba abajo, cada uno con su módulo.
3. Separadores según `REGLAS.md`.
4. Cierre fijo.
5. Nota legal cuando el usuario la entregue.
6. Fila final de 20.
