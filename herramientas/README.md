# Herramientas

Scripts y notas técnicas para producir: extracción de fotogramas, armado con ffmpeg, subtítulos, exportación por formato.

Reglas: nada de claves en los scripts (se leen de variables de entorno) y nada de videos pesados en el repo.

## Extraer un fotograma de referencia

```bash
# segundo 4.8, recortando abajo para quitar subtítulos, a 720 px de ancho
ffmpeg -ss 4.8 -i reel.mp4 -frames:v 1 -vf "crop=1080:1640:0:0,scale=720:-2" -q:v 4 ref-01.jpg
```

Si el reel tiene una etiqueta arriba (por ejemplo el nombre de la industria), recorta también por arriba: `crop=1080:1300:0:330`.
