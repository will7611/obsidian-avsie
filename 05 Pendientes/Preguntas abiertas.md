---
tags: [pendiente, bloqueante]
actualizado: 2026-11-30
---

# Preguntas abiertas

Cosas que no sabemos y que **nadie en UTIC puede responder solo**. Están ordenadas por lo que cuesta no saberlas.

## 1. ¿Quién escribió `id_cartera`?

**La más importante.** Toda la vinculación descansa en ese dato: cubre 9.117 unidades y coincide con la reconstrucción en 9.051 de 9.055 casos.

Pero **no auditamos su origen.** Si resultara que lo escribió la misma sincronización que contaminó los otros campos, la confirmación "independiente" de [[03 Decisiones/ADR-002 id_cartera como senal principal|ADR-002]] dejaría de serlo.

**A quién preguntar:** quien haya hecho la migración original de datos del Gestor, o quien administre `bd_beneficiarios` desde antes.

## 2. ¿Quién carga las viviendas de un proyecto nuevo?

**Hoy no lo puede hacer ninguno de los sistemas.** El `store()` de unidades del Gestor está vacío, y `created_at` está vacío en 12.010 de 12.017 filas: las viviendas se cargaron por fuera.

Cuando aparezca el próximo proyecto, no hay camino. No es un defecto que se arregle solo con código: hay que decidir **quién** y **por dónde**.

**A quién preguntar:** al jefe. Es una decisión de proceso, no técnica.

## 3. ¿Se autoriza el arreglo de la página pública?

La consulta de pago del [[SISDACA residual]] desreferencia `->saldo_credito` **antes** de verificar null, así que el mensaje "no se encontró" es código muerto.

Afecta a las **347 personas** con el C.I. mal cargado, que no se encuentran escribiendo sus dígitos.

**Son dos líneas.** Pero ese sistema es de solo lectura por decisión ([[03 Decisiones/ADR-007 No tocar el residual ni la API|ADR-007]]), así que necesita autorización expresa.

## 4. ¿Hay un `queue:work` corriendo en el servidor?

`QUEUE_CONNECTION=database` y la tabla de trabajos existe, **pero una cola de base de datos no corre sola.** Si nadie tiene un worker levantado, los trabajos se apilan y no pasa nada.

Hoy no encolamos nada, así que no molesta. Pero la respuesta **cambia el diseño** de cualquier proceso largo que queramos hacer en segundo plano.

**A quién preguntar:** al administrador del servidor. Es una pregunta de una línea.

## 5. ¿Qué filtros y qué PDF hacen falta de verdad?

- El reporte pivot tiene **un solo filtro**: período.
- **Ningún reporte exporta a PDF.**

No queremos agregar diez filtros que nadie use. **Hay que preguntarles a los usuarios cuál usan todos los días.** Está pedido en los dos manuales de usuario.

## 6. Preguntas que ya tienen respuesta

Para no volver a preguntarlas:

- **¿El `QR` es para los pagos?** No. Se midió: los canales de esos 2.433 créditos son idénticos a los demás, y su tasa de pago es la más baja. El campo era libre y `QR` era la opción fácil.
- **¿El idepro cambia al reestructurarse?** No. Hay 5.580 con sufijo `R01` y en **cero** casos existe el idepro base como otra fila.
