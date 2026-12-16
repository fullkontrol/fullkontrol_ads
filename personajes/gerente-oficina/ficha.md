# gerente-oficina

| Campo | Valor |
|---|---|
| Rol | gerente-oficina (el cliente del servicio de mantenimiento que pide pruebas; es el "antes" del gancho de dolor) |
| Edad aparente | 38 a 45 años |
| Rasgos | Hombre mestizo latinoamericano, piel trigueña morena, ojos cafés oscuros, pelo negro corto y liso peinado de lado, barba corta negra con algunas canas, lentes de montura negra rectangular, rostro ancho, complexión media |
| Ropa | Traje gris oscuro, camisa blanca, corbata negra delgada, reloj plateado |
| Escenario habitual | escenarios/oficina (lobby corporativo) |

## Prompt base

```
Hombre mestizo latinoamericano de unos 40 años, piel trigueña morena, ojos cafés oscuros, pelo negro corto y liso peinado de lado, barba corta negra con algunas canas, lentes de montura negra rectangular, rostro ancho. Traje gris oscuro, camisa blanca, corbata negra delgada, reloj plateado. Sentado frente a una laptop en un lobby corporativo luminoso con ventanales, con el ceño fruncido revisando información. Luz natural de día. Persona común, no modelo. Estilo: foto realista, cine documental, luz natural, lente 35 mm, poca profundidad de campo, formato vertical 9:16, sin logos ni marcas, sin texto.
```

Usa siempre este prompt junto con las imágenes de referencia de esta carpeta: `ref-01-frontal.jpg` para la cara, `ref-02` y `ref-03` para la pose y el ambiente.

## Imágenes de referencia

| Archivo | Origen | Qué muestra |
|---|---|---|
| ref-01-frontal.jpg | Generada el 16 de diciembre de 2026 | Plano medio corto frontal, serio, mira a cámara |
| ref-02.jpg | Generada a partir de ref-01-frontal | Plano medio con laptop, serio, reloj plateado |
| ref-03.jpg | Generada a partir de ref-01-frontal | Plano más cerrado, ceño fruncido revisando la laptop |

Generadas con `gemini-nano-banana-2.1` (apimart), 9:16. Prompts usados abajo.

## Anuncios donde aparece

| Anuncio | Segundos |
|---|---|
| Reel Mantenimiento (subtitulado) | 0 a 4 (con la cara anterior, ver `variantes/`) |

## Notas

- Es el cliente **de la empresa de mantenimiento** dentro de la historia, no un cliente de fullkontrol. Nunca se presenta como cliente de fullkontrol ni da testimonio.
- En el reel Mantenimiento sus rasgos se veían poco latinoamericanos. El 16 de diciembre de 2026 se rehízo la cara con referencias nuevas. Los fotogramas del reel quedaron en `variantes/` como contexto: no se usan como referencia. Los anuncios nuevos usan solo la cara de `ref-01-frontal.jpg`.
- Personaje de gancho de dolor: no más de 2 a 3 segundos antes de que aparezca la app.

Prompt usado para `ref-01-frontal.jpg` (sin imágenes adjuntas):

```
Retrato frontal, plano medio corto de pecho hacia arriba, de un hombre mestizo latinoamericano de unos 40 años, como un gerente de Bogotá, Lima o Ciudad de México: piel trigueña morena, ojos cafés oscuros, pelo negro corto y liso peinado de lado, barba corta cuidada negra con algunas canas, lentes de montura negra rectangular, rostro ancho, nariz recta ancha. Traje gris oscuro, camisa blanca, corbata negra delgada. Expresión seria y algo preocupada, mira a cámara. Fondo: lobby corporativo moderno y luminoso con ventanales, desenfocado. Persona común, no modelo, ficticia. Foto realista, luz natural de día, lente 50 mm, poca profundidad de campo, formato vertical 9:16, sin logos, sin marcas, sin texto.
```

Prompts usados para `ref-02.jpg` y `ref-03.jpg` (con `ref-01-frontal.jpg` adjunta), que empiezan igual:

```
Misma persona de la imagen de referencia: misma cara, mismo pelo negro, misma barba con algunas canas, mismos lentes de montura negra rectangular, misma edad, mismo traje gris oscuro, camisa blanca y corbata negra delgada; agrega un reloj plateado en la muñeca.
```

- ref-02: `Sentado frente a una laptop plateada en una mesa de madera en un lobby corporativo luminoso con ventanales, plano medio, levemente de lado, mirando la pantalla con expresión seria, una mano sobre el teclado. Luz natural de día. Persona común, no modelo. Foto realista, cine documental, lente 35 mm, poca profundidad de campo, formato vertical 9:16, sin logos, sin marcas, sin texto legible.`
- ref-03: `Plano medio más cerrado, inclinado hacia una laptop en un lobby corporativo luminoso con ventanales, con el ceño fruncido y la boca apretada, molesto mientras revisa información en la pantalla. Luz natural de día. Persona común, no modelo. Foto realista, cine documental, lente 35 mm, poca profundidad de campo, formato vertical 9:16, sin logos, sin marcas, sin texto legible.`
