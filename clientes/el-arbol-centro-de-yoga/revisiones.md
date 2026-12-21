# Revisión Muse · El Árbol Centro de Yoga · iteración 1

Fecha: 2026-12-21. Revisado `out/index.html` contra `ficha.yml` y `estado.yml`.
Veredicto: base aprobada, no rehacer. Aplicar los cambios numerados y subir iteración.

## Correcto (mantener)

- Datos fieles a la ficha: disciplinas (Hatha Suave, Hatha Alineación, Vinyasa Flow, Yin y Pilates), lunes a viernes sin horas inventadas, clases sueltas y bonos mensual/trimestral, masaje thai con reserva previa. Precios como «Precio a confirmar».
- Fotos reales de `assets/` y logo real; el cambio de foto de hero (foto-02 en vez de foto-01) está justificado en `estado.yml` y la silueta funciona mejor. Ninguna imagen generada.
- Marca de agua diagonal «Diseño preliminar · Huluppu» + sello en esquina, sin bloquear clics; animación de aros con `prefers-reduced-motion`.
- CTA «Escríbenos INFO» a `ig.me/m/elarbolcentroyoga` (el `dm` de la ficha), sin email, teléfono ni precio de Huluppu.
- Móvil: viewport correcto, cuerpo a 17 px, sin desbordamiento horizontal.

## Cambios pedidos a Hermes

1. **Hero móvil: titular y CTA en el primer pantallazo.** La foto a 64svh con el panel solapado empuja el botón «Escríbenos INFO» fuera de la primera pantalla (390×844). Baja la foto a ~52–56svh en móvil o solapa más el panel, para que foto, titular y CTA se vean sin hacer scroll. Es la captura que se envía por DM.
2. **Marca de agua demasiado tenue.** La diagonal va a opacidad 0,07 y en captura puede desaparecer; súbela a ~0,12 como en La Tasquita. Sube también el sello de esquina a ~11 px y opacidad ~0,8.
3. **«Material incluido» → «material gratuito».** La ficha dice que el material es gratuito; «incluido» puede leerse como incluido en el precio del bono. Usa la palabra de la ficha en hero y en la lista de clases.
4. **Cierre: no prometer horarios.** «Te contamos cómo empezar: horarios, grupos y bonos» promete unos horarios que no constan en la ficha (solo lunes a viernes). Deja «te contamos cómo probar una clase», como el CTA de la ficha.
5. **«Precio a confirmar» tres veces resta acabado.** Deja una sola nota («Precios por confirmar») o ninguna marca por fila; los precios pendientes ya quedan en `estado.yml`.
6. **Peso: bajar de 1.106 KB a menos de ~800 KB.** Recomprime los derivados (la foto del centro incrustada pesa ~200 KB) a ancho móvil sin perder nitidez. Y en la cabecera, valora el nombre completo «El Árbol Centro de Yoga» para que la captura se reconozca al instante; ahora pone «El Árbol» + subtítulo.

## Verificación visual (capturas móvil 390×844 y escritorio 1280×900)

7. **Sello fijo solapado con el CTA en móvil.** En la captura 390×844 el sello «Diseño preliminar · Huluppu» queda pegado/tapando el borde del botón «Escríbenos «INFO»». Al subirlo a 11 px (punto 2), desplázalo o reduce su ancho para que nunca cubra el botón principal al hacer scroll.
8. **Escritorio: mantener tal cual.** El hero partido texto/foto en 1280×900 se ve premium y legible; los cambios de hero son solo para móvil (punto 1).

## Verificación visual iteración 2

Verificado por Muse el 2026-12-21 con render real en móvil 390×844 (primer pantallazo y página completa) y escritorio 1280×900. Hermes sin cuota de visión: la comprobación visual la hace Muse.

- ✅ Hero móvil: foto, titular «Yoga y meditación para volver a ti», entrada y CTA «Escríbenos INFO» dentro del primer pantallazo.
- ✅ Sello «Diseño preliminar · Huluppu» legible y sin solapar el botón principal.
- ✅ «Material gratuito» en hero y en la lista de clases, como dice la ficha.
- ✅ Marca de agua diagonal visible (0,12); cabecera con nombre completo «El Árbol Centro de Yoga».
- ✅ Un solo «Precios por confirmar»; sin precios ni horarios inventados (solo «lunes a viernes»); sin email, teléfono ni dirección (solo zona y handle).
- ✅ Fotos reales, sin desbordamiento horizontal en móvil, escritorio premium con hero partido.

**Resultado: aprobado para captura de DM.** Sin correcciones para iteración 3.
