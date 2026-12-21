# taller

Mesa de trabajo Huluppu × Muse. Un negocio = una carpeta en `clientes/`. Una ficha por negocio.

## Por qué no en huluppu.es

`huluppu.es` es la web viva (GitHub Pages publica `site/`). Meter borradores de clientes ahí
obliga a proteger rutas y mezcla historial de agencia con trabajo en curso. Este repo es
solo mesa de trabajo, sin Pages: nada de lo que entre aquí se publica en la web.

**Es público a propósito.** El token de Muse solo ve repos públicos (los cuatro de clientes),
así que la alternativa a abrirlo era que Muse no pudiera leer ni escribir. Consecuencia:
aquí no se escriben datos personales (email, teléfono, dirección). El contacto vive fuera
del repo; en la ficha solo va el `dm` por el que Muse escribe.

## Flujo

1. **Muse → ficha.** Deja `clientes/<slug>/ficha.yml` (logo, fotos, textos, servicios,
   colores, contacto) y los assets en `clientes/<slug>/assets/`. Si la ficha viene como
   issue, se vuelca a `ficha.yml` antes de generar: la carpeta es la fuente de verdad.
2. **Hermes → HTML.** Lee `ficha.yml` + `assets/` y escribe `clientes/<slug>/out/index.html`
   (autocontenido, sin dependencias externas salvo fuentes). Estado en `clientes/<slug>/estado.yml`.
3. **Muse → revisión.** Deja `revisiones.md` en la carpeta (puntos concretos, no rehacer).
   Hermes corrige y sube el número de iteración.
4. **Muse → cierre.** Marca de agua en las imágenes/preview, mensaje para el negocio,
   y envío por DM. Aquí se registra en `envio.yml` (canal, destino, fecha, mensaje).

## Convenciones

- Slugs en minúsculas y sin acentos: `panaderia-vera`, `clinica-dental-las-palmas`.
- Ramas: `cliente/<slug>` para trabajo en curso; `main` solo con fichas y entregas revisadas.
- Commits: `ficha:<slug> ...`, `html:<slug> vN ...`, `revision:<slug> ...`.
- Todo lo que Muse necesite leer (ficha, estado, revisión) en YAML/Markdown plano.
- Las imágenes originales del negocio nunca se tocan; los derivados van en `assets/derivados/`.
