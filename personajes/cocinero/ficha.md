# cocinero

| Campo | Valor |
|---|---|
| Rol | cocinero (cocinero de línea en un restaurante) |
| Edad aparente | 25 a 30 años |
| Rasgos | Hombre latinoamericano joven, piel clara a trigueña, pelo castaño oscuro corto con los lados más cortos, cejas pobladas, sin barba, complexión delgada |
| Ropa | Polo negro de manga corta, delantal gris oscuro de lona |
| Escenario habitual | escenarios/cocina |

## Prompt base

```
Hombre latinoamericano de 25 a 30 años, piel trigueña clara, pelo castaño oscuro corto con los lados más cortos, cejas pobladas, sin barba, complexión delgada. Polo negro de manga corta y delantal gris oscuro de lona. Cortando pimiento rojo en una tabla de madera en una cocina profesional, con bowls de hierbas y compañeros desenfocados al fondo. Luz cálida dorada, vapor en el ambiente. Estilo: foto realista, cine documental, luz natural, lente 35 mm, poca profundidad de campo, formato vertical 9:16, sin logos ni marcas, sin texto.
```

## Imágenes de referencia

| Archivo | Origen (reel y segundo) | Qué muestra |
|---|---|---|
| ref-01.jpg | Reel Home, s 0,3 | Plano medio cortando verduras, compañeros al fondo |
| ref-02.jpg | Reel Home, s 0,9 | Plano medio más cerrado, mirada a la tabla |
| ref-03-frontal.jpg | Generada (no sale del reel), a partir de ref-01 y ref-02 | Plano medio corto frontal, mirada a cámara, sonrisa leve |

## Anuncios donde aparece

| Anuncio | Segundos |
|---|---|
| Reel Home – todas las industrias (subtitulado) | 0 a 1 |

## Notas

- En el reel solo hay dos fotogramas útiles, los dos con la mirada hacia abajo (s 0 a 1,2). El plano frontal `ref-03-frontal.jpg` se generó el 5 de diciembre de 2026 con `gemini-nano-banana-2.1` (apimart), usando `ref-01.jpg` y `ref-02.jpg` como referencia y el prompt de abajo. Úsalo para la cara; usa `ref-01` y `ref-02` para la pose y el ambiente.
- No confundir con `cocinera`, que es otra persona (reel Restaurantes).

Prompt usado para `ref-03-frontal.jpg` (con ref-01 y ref-02 adjuntas):

```
Retrato frontal del mismo hombre de las imágenes de referencia: misma cara, mismo corte de pelo, mismas cejas, misma edad y misma ropa. Hombre latinoamericano de 25 a 30 años, piel trigueña clara, pelo castaño oscuro corto con los lados más cortos, cejas pobladas, sin barba, complexión delgada. Polo negro de manga corta y delantal gris oscuro de lona. Mira directo a cámara con expresión tranquila y una sonrisa leve, cabeza recta, plano medio corto de pecho hacia arriba. Fondo: la misma cocina profesional desenfocada, estantes con ollas de acero, luz cálida dorada. Foto realista, cine documental, lente 50 mm, poca profundidad de campo, formato vertical 9:16, sin logos, sin texto.
```
