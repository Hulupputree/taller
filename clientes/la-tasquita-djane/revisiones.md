# Revisión Muse · La Tasquita D'Jane · iteración 1

Fecha: 2026-12-21. Revisado `out/index.html` contra `ficha.yml` y `estado.yml`.
Veredicto: base aprobada, no rehacer. Aplicar los cambios numerados y subir iteración.

## Correcto (mantener)

- Datos fieles a la ficha: servicios, claim y zona sin precios ni horarios inventados; los precios van como «Precio a confirmar».
- Fotos reales de `assets/` (fachada, ensaladilla, cocina, interior, entrada, calamares) y logo real; ninguna imagen generada.
- Marca de agua diagonal «Diseño preliminar · Huluppu» presente (opacidad 0,13) + sello en esquina, sin bloquear clics.
- CTA a `ig.me/m/latasquitadejane` (el `dm` de la ficha), sin email, teléfono ni precio de Huluppu en la página.
- Móvil: viewport correcto, cuerpo a 17 px, titular y foto de fachada en el primer pantallazo.

## Cambios pedidos a Hermes

1. **Hero: recortar el derivado de la fachada.** En la foto completa se leen el número de portal, la placa de horario y el cartel de la calle; en escritorio quedan a la vista. Genera un derivado en `assets/derivados/` centrado en el rótulo, sin portal ni placa, y úsalo en el hero. No tocar el original. Motivo: en este repo público no van direcciones ni horarios, tampoco dentro de una foto.
2. **Peso: bajar de 1.621 KB a menos de ~900 KB.** El hero incrustado pesa ~459 KB y el interior ~296 KB; recomprime/redimensiona los derivados a ancho móvil (máx. ~1200 px el hero, ~1000 px el resto) sin perder nitidez en pantalla de móvil.
3. **Bloque tortilla: no duplicar el texto quemado en la foto.** El titular «¿Te atreves a darle la vuelta a 9 kg?» repite el texto que ya lleva la foto de cocina (que además trae la errata «vuela» del vídeo original). Cambia el titular por uno distinto, p. ej. «La tortilla, a lo grande», y deja el «9 kg» solo en la foto, que es su fuente. No corrijas ni reescribas el texto dentro de la foto.
4. **Galería «El local»: quitar la repetición de fachada.** La foto de entrada repite la fachada del hero. Deja interior grande + calamares, y si mantienes la entrada, que sea la pieza pequeña. Recorta además el cartel de calamares al plato: el texto pequeño del cartel (tarjeta de fidelidad) no consta en la ficha y a tamaño móvil no se lee.
5. **«Precio a confirmar» tres veces resta acabado.** En la carta deja una sola nota («Precios por confirmar con el local») o ninguna marca por fila; los precios pendientes ya quedan registrados en `estado.yml`.
6. **Sello de esquina más legible.** Sube el sello «Diseño preliminar · Huluppu» a ~11 px y opacidad ~0,8 para que se lea en la captura que se envíe por DM. La marca diagonal se queda como está.

## Verificación visual (capturas móvil 390×844 y escritorio 1280×900)

7. **Hero móvil: el rótulo se corta y el titular cae sobre el cartel de Mahou.** En la captura móvil «LA TASQUITA» pierde la última letra y «Las Palmas» queda sobre el logo rojo de Mahou, que compite con el titular. Ajusta `background-position`/recorte del derivado (punto 1) para que el rótulo entre entero o se corte con intención, y oscurece el degradado tras el titular para tapar la marca de terceros. En escritorio el hero se lee bien.
8. **Sello fijo: que no tape el CTA al hacer scroll.** El sello inferior derecho se solapa con botones al desplazar la página; al subirlo a 11 px (punto 6) comprueba que no cubre «Encarga tu tortilla» en móvil.

## Verificación visual iteración 2

Verificado por Muse el 2026-12-21 con render real en móvil 390×844 (primer pantallazo y página completa) y escritorio 1280×900. Hermes sin cuota de visión: la comprobación visual la hace Muse.

- ✅ Hero: el rótulo «LA TASQUITA D'JANE» entra entero en móvil y escritorio, sin placa de Mahou compitiendo con el titular (texto sobre tinta, sin overlay).
- ✅ Plato de calamares recortado al plato, sin texto del cartel.
- ✅ Titular «La tortilla, a lo grande»: el «9 kg» queda solo en el texto quemado de la foto de cocina, sin duplicar.
- ✅ Sello «Diseño preliminar · Huluppu» legible en esquina, sin tapar el CTA «Encarga tu tortilla» en el primer pantallazo.
- ✅ Un solo «Precios por confirmar con el local»; sin precios ni horarios inventados; sin email, teléfono ni dirección (solo calle/zona comercial y handle).
- ✅ Fotos reales, sin desbordamiento horizontal en móvil, legibilidad correcta.

**Resultado: aprobado para captura de DM.** Sin correcciones para iteración 3.
