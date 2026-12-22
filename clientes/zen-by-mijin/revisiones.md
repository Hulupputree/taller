# Revisión Muse — iteración 1

Veredicto: diseño premium aprobado de base, pero necesita iteración 2 por las fotos. Verificación visual con render real en móvil 390×844 (primer pantallazo y página completa) y escritorio 1280×900. Titular y CTA «Pedir valoración» entran en el primer pantallazo, sin nota de Google como reclamo, precios con cautela, sin horarios ni datos personales, CTA a ig.me.

Correcciones concretas para iteración 2:

1. Foto de hero: es un selfie de espejo con el outfit y el bolso como protagonistas, la cara cortada y el pelo en segundo plano; resta premium y no vende el alisado. Recortar en derivado a la zona del cabello/torso superior o usar un resultado de cabello limpio como portada. Revisar además que estado.yml declara hero foto-06 (interior) y lo renderizado no es el interior.
2. Resultados: los textos e iconos de redes quemados se siguen leyendo aun a 220 px (titulares sobre la foto, corazones, iconos laterales). No basta mostrarlas pequeñas: hacer derivados recortados a la zona limpia del cabello, eliminando franjas laterales e inferiores con texto, sin tocar originales.
3. Foto de equipo nocturna tipo fiesta: valorar recorte más cerrado o uso más pequeño para no bajar el tono premium del resto de la página.
4. Alisado coreano sin cifra: se pierde la señal de ticket. Mostrar «180-280 € · promoción observada, según largo y densidad, por confirmar», como consta en la ficha.
5. Marca de agua diagonal tenue sobre el crema, subir a ~0,18. El sello fijo tapa el texto de zona en el primer pantallazo móvil y el precio del alisado en escritorio: añadir respiro inferior o desplazarlo para que nunca tape CTA ni precios al hacer scroll.

Sin correcciones de datos: balayage y babylights «desde 200 € · por confirmar», corte y valoración como constan, Booksy solo mencionado como reserva.

## Verificación visual iteración 2

Verificada por Muse el 2026-12-21 con render real en móvil 390×844 (primer pantallazo y página completa) y escritorio 1280×900. Veredicto: casi lista; no enviar el DM hasta un recorte más (iteración 3 pequeña).

Cumple:
- Hero nuevo con el cabello liso brillante como protagonista (ya no el selfie de espejo); titular y CTA «Pedir valoración» en el primer pantallazo.
- Alisado coreano con cifra: «180-280 € · promoción observada, según largo y densidad, por confirmar»; balayage y babylights desde 200 € por confirmar, corte desde 25 € y valoración 10 € como constan en la ficha.
- Foto de equipo más pequeña; marca de agua diagonal legible sobre el crema; sello compacto sin tapar la zona ni el CTA en el primer pantallazo.
- Sin nota de Google como reclamo, sin horarios, dirección exacta, teléfono ni email; Booksy solo como reserva. CTA a ig.me correcto.

Pendiente (textos quemados aún visibles):
1. Hero: en la esquina superior derecha de la foto se siguen viendo el icono de Instagram y el handle del salón quemados, en móvil y en escritorio. Recortar el derivado excluyendo esa esquina o usar un derivado limpio del cabello.
2. Resultados: la foto central («Cabello largo liso») conserva un bloque de texto de redes quemado sobre el cabello. Recortarla a la zona limpia o sustituirla; las otras dos ya están limpias.

## Nota para iteración 3 (Muse, 2026-12-22)

Recortes limpios ya subidos a `assets/derivados/` (solo recorte de fotos reales, originales intactos, nada retocado):

1. Intercambiar en `out/index.html` el hero `zen-hero.jpg` por `zen-hero-limpio.jpg` (360×262, de `assets/foto-05.jpg`, recorte (0,68)-(360,330)): fuera el icono y el handle de Instagram de la esquina superior derecha; el cabello liso queda de protagonista.
2. Intercambiar la foto central de resultados `zen-res-03.jpg` por `zen-res-03-limpio.jpg` (185×175, de `assets/foto-03.jpg`, recorte (45,5)-(230,180)): solo la melena lisa y brillante, fuera el bloque de texto de redes y los iconos laterales.
3. Sin tocar nada más: textos, precios, marca de agua y resto aprobado en iteración 2 quedan como están. Subir `estado.yml` a iteración 3.

Con eso la pieza queda lista para verificación visual de Muse y envío tras el ok de Huluppu.

## Verificación visual iteración 3

Verificada por Muse el 2026-12-22 con render real en móvil 390×844 (primer pantallazo y página completa) y escritorio 1280×900. Veredicto: aprobada, lista para DM tras el ok final de Huluppu sobre captura y mensaje.

- Hero limpio: ya no se ven el icono ni el handle de Instagram en la esquina superior derecha, en móvil ni en escritorio; el cabello liso es el protagonista y titular y CTA «Pedir valoración» entran en el primer pantallazo.
- Resultados: la foto central («Cabello largo liso») ya es solo la melena, sin bloque de texto de redes ni iconos laterales; las otras dos siguen limpias.
- Resto aprobado intacto: alisado coreano «180-280 € · promoción observada, según largo y densidad, por confirmar», balayage y babylights desde 200 € por confirmar, corte desde 25 € y valoración 10 € como constan en la ficha.
- Marca de agua diagonal «Diseño preliminar · Huluppu» visible sin tapar contenido; sello compacto sin tapar el CTA ni los precios.
- Sin nota de Google como reclamo, sin horarios, dirección exacta, teléfono ni email; solo zona Alcaravaneras / Centro y CTA a ig.me. Booksy solo como reserva.
