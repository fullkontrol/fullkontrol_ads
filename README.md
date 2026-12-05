# fullkontrol_ads

Repositorio de producción de los anuncios en video de fullkontrol.

Aquí vive **cómo** se hacen los anuncios, no los anuncios terminados: reglas, personajes, escenarios, marca, voz, storyboards, prompts y scripts. Con esto, cualquier sesión puede producir anuncios consistentes sin regenerar a los personajes cada vez.

> Los videos terminados **no** van aquí (pesan mucho). Se guardan fuera del repo y en el storyboard se anota dónde quedaron.

## Estructura

| Carpeta | Qué contiene |
|---|---|
| `reglas/` | Reglas obligatorias de los anuncios. Se leen antes de producir. |
| `personajes/` | Elenco fijo: una carpeta por personaje con ficha e imágenes de referencia. |
| `escenarios/` | Lugares recurrentes: una carpeta por escenario con ficha e imágenes de referencia. |
| `marca/` | Colores, tipografías, logo y elementos gráficos. |
| `voz/` | Voz en off: proveedor, voz, modelo y ajustes. |
| `storyboards/` | Un storyboard por anuncio, aprobado por Andrés antes de producir. |
| `herramientas/` | Scripts y notas técnicas (ffmpeg, generación, subtítulos, exportación). |

## Flujo

1. **Storyboard.** Cada anuncio nuevo arranca con un archivo en `storyboards/` (usa `storyboards/_plantilla.md`). Se arma con personajes y escenarios que ya existen en el repo.
2. **Aprobación.** Andrés revisa y aprueba el storyboard. Sin aprobación no se produce.
3. **Producción.** Se generan escenas, voz y pantallas siguiendo `reglas/reglas.md`, reutilizando los prompts base de las fichas y sus imágenes de referencia.
4. **Archivo final fuera del repo.** El video terminado se guarda fuera del repo con la nomenclatura de las reglas. En el storyboard se anota el nombre del archivo y dónde quedó.

## Cómo se usa

- Antes de producir, lee `reglas/reglas.md` y `CLAUDE.md`.
- Para poner a alguien en escena, busca su carpeta en `personajes/` y usa su prompt base con sus imágenes de referencia.
- Si un anuncio necesita una persona o un lugar que no existe, primero se agrega aquí (ficha + referencias) y después se usa.
