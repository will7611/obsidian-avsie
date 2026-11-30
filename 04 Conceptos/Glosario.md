---
tags: [concepto, glosario]
actualizado: 2026-11-30
---

# Glosario

Los términos como los usa **el sistema**, que no siempre es como los usa la gente. Cuando las dos cosas difieren, lo digo.

## Del crédito

**Activación** — El momento en que un crédito empieza a existir: se genera el plan de pagos y el beneficiario pasa a VIGENTE. La piden dos personas distintas; quien solicita no puede aprobar.

**Beneficiario** — En [[SISDACA Cartera]], una fila de `beneficiaries`, que es **el crédito y su titular juntos**. Ojo: no es "una persona". La misma persona con dos créditos son dos filas.

**Beneficiario final** — En el [[Gestor de Beneficiarios]], quien va a vivir en la casa, que puede no ser el titular del crédito. Se guarda aparte (`ci_beneficiario_final`) y la búsqueda por cédula mira los dos.

**Titular** — Quien figura en el crédito.

**Cartera** — El conjunto de créditos y su estado de cobro. "Cartera de cobranza" es la parte en mora con los datos de contacto.

**Idepro** — El número de préstamo. Ver [[idepro]].

**Liquidación** — El cierre de un crédito, con los descuentos que correspondan.

**Mora** — La deuda vencida. Una cuota está VENCIDA cuando su fecha de pago ya pasó; ese estado se recalcula, no se escribe a mano.

**Plan / plan de cuotas** — El calendario de pagos, en `plans`. Se une al crédito por `idepro`.

**Reajuste** — Cuotas recalculadas, en `readjustments`. Se une también por `idepro`.

**Reactivación** — Un crédito que vuelve, con el mismo C.I. Es distinto de un segundo crédito.

**Reestructurado** — Un crédito renegociado. La convención en los datos es el sufijo `R01` en el idepro, y hay 5.580. **No reemplaza al original**: en cero casos existe el idepro base como otra fila.

**Saldo** — Lo que falta pagar. AEVSIE lo lee de SISDACA, nunca de la copia del Gestor, que está desviada.

## De la vivienda

**Unidad habitacional** — Una casa. Identificada por [[unid_hab_id]]. Son 12.017.

**Manzano y lote** — La ubicación dentro del proyecto. Van dentro del `unid_hab_id`, pero **se pueden editar después**, y entonces el código queda desactualizado como descripción.

**Proyecto** — Un conjunto de viviendas. Acá está el problema: del lado del Gestor son 152 códigos bien formados; del lado de SISDACA el nombre es texto libre y `cod_proy` puede estar compartido. Ver [[cod_proy y el par con nombre]].

**Expedido** — El departamento que emitió la cédula. Es la segunda parte del idepro.

**Complemento** — El sufijo de la cédula (por ejemplo `1B`). Opcional, y va en su propio campo: **no dentro del C.I.**

## Del vínculo

**Vínculo** — La unión entre una vivienda y su crédito. Ver [[Vinculo vivienda-credito]].

**Señal** — Una evidencia para unir los dos. Hay tres. Ver [[Cascada de tres senales]].

**Confianza** — *alta* si más de una señal coincide; *media* si la sostiene una sola o si hay una discrepancia que se resolvió tomando la llave primaria.

**En conflicto** — Hay más de un crédito posible y se contradicen. **El sistema no elige.** Ver [[03 Decisiones/ADR-003 El sistema no elige en conflicto|ADR-003]].

**Pendiente** — Hay un rastro que revisar pero ninguna señal alcanzó. **No es lo mismo que `sin_credito`**, donde no hay nada.

**Compromiso de pago** — Un monto y una fecha que el beneficiario prometió. Van juntos: o los dos o ninguno.

## De la operación

**Conciliación** — El cruce del reporte mensual de Síntesis contra lo registrado.

**Cobro deshecho** — Un cobro anulado. **No entró en caja**, así que no se compara en la conciliación.

**Corrección** — El camino para arreglar un dato con permiso y con rastro de quién lo hizo.

**Guardia** — El control que verifica que una activación no deje el crédito descuadrado. Si lo dejaría, no aprueba.

**Catálogo** — `cartera_proyecto_catalogo`, la tabla de solo lectura que registra la identidad de cada proyecto sin tocar `projects`.
