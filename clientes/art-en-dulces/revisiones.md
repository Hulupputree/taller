# Revisión Muse · Art en Dulces · iteración 1

Fecha: 2026-12-21. Revisado `out/index.html` contra `ficha.yml` y `estado.yml`.
Veredicto: base aprobada, no rehacer. Aplicar los cambios numerados y subir iteración.
Nota: sigue siendo la pieza más débil del piloto por falta de fotos de tartas; eso no es culpa del HTML, los huecos están bien resueltos.

## Correcto (mantener)

- Sin logo inventado: nombre en tipografía con punto rosa, como pedía la ficha; la única foto es la real de la repostera, en círculo a 92 px (original 150×150, sin estirar).
- Cuatro huecos «Foto de tarta por confirmar» marcados como pendientes; ninguna imagen generada.
- Datos fieles a la ficha: servicios y claim sin precios ni horarios inventados; precios como «Precio a confirmar».
- Marca de agua diagonal «Diseño preliminar · Huluppu» + sello en esquina, sin bloquear clics.
- CTA a `ig.me/m/artendulces` (el `dm` de la ficha), sin email, teléfono ni precio de Huluppu. Peso ligero: 124 KB.

## Cambios pedidos a Hermes

1. **Hero móvil: que el arco asome en el primer pantallazo.** Con titular a ~52 px + entrada + botones + línea de zona, el hueco en arco queda fuera de la primera pantalla (390×844), y la captura de portada para el DM saldría solo con texto. Compacta el hero en móvil (titular ~44 px, menos márgenes) o sube el arco antes de la línea de zona, para que titular y arco se vean juntos sin hacer scroll.
2. **Marca de agua demasiado tenue.** La diagonal va a opacidad 0,075 y en captura puede desaparecer; súbela a ~0,12 como en La Tasquita. Sube también el sello de esquina a ~11 px y opacidad ~0,8.
3. **Aclarar la ruta WhatsApp.** El servicio dice «Encargos por WhatsApp» y el texto añade «escribiendo desde Instagram», que no consta en la ficha y confunde. Deja una sola ruta visible: CTA por Instagram y, si se menciona WhatsApp, como «pide el WhatsApp por Instagram». Sin número, como hasta ahora.
4. **Suavizar dos promesas no fichadas.** «Te contestamos con disponibilidad y presupuesto» y «se piensa contigo, se diseña para tu ocasión» son copy nuevo que compromete al negocio. Déjalas en tono de propuesta («cuéntanos la fecha y la idea») o márcalas en `estado.yml` como pendientes de confirmar con la repostera.
5. **Etiquetas de los huecos de galería.** «Tarta de tres pisos» promete una foto concreta que aún no tenemos en `assets/`; usa etiquetas genéricas («Cumpleaños», «Detalle», «Celebración») hasta que lleguen los originales.
6. **«Precio a confirmar» tres veces resta acabado.** Deja una sola nota («Precios por confirmar») o ninguna marca por fila; los precios pendientes ya quedan en `estado.yml`.

## Verificación visual (capturas móvil 390×844 y escritorio 1280×900)

7. **Arco de portada demasiado alto en móvil.** Además de asomar en el primer pantallazo (punto 1), el hueco en arco ocupa casi una pantalla entera de rosa vacío y los tres huecos de galería hacen la página muy larga sin contenido. Reduce la altura del arco en móvil (~320–360 px) y la de los huecos de galería (proporción más panorámica), manteniendo la marca «Foto de tarta por confirmar». En escritorio la composición texto + arco funciona.
8. **Sello fijo: que no tape el CTA al hacer scroll.** Al subirlo a 11 px (punto 2) comprueba que no cubre «Cuéntanos tu idea» / «Escríbenos por Instagram» en móvil.

## Verificación visual iteración 2

Verificado por Muse el 2026-12-21 con render real en móvil 390×844 (primer pantallazo y página completa) y escritorio 1280×900. Hermes sin cuota de visión: la comprobación visual la hace Muse.

- ✅ Arco de portada completo dentro del primer pantallazo móvil, con titular, entrada y CTA «Cuéntanos tu idea» visibles.
- ✅ Marca de agua diagonal visible (0,12) y sello legible en esquina sin tapar el CTA.
- ✅ Huecos de galería acortados (4:3) con etiquetas genéricas Cumpleaños / Detalle / Celebración; página más corta que en iteración 1.
- ✅ Ruta WhatsApp aclarada sin número («Pide el WhatsApp por Instagram»); copy suavizado, sin promesas no fichadas.
- ✅ Un solo «Precios por confirmar»; sin precios ni horarios inventados; sin email, teléfono ni dirección (solo calle/zona comercial y handle). Ninguna imagen generada.

**Resultado: diseño aprobado.** Única reserva, ya conocida y no de diseño: los 4 huecos «Foto de tarta por confirmar» siguen vacíos por falta de fotos reales de tartas, así que la captura de DM lucirá mucho más con una foto real en el arco de portada. Sin correcciones de código para iteración 3.
