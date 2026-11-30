---
tags: [concepto, dato]
actualizado: 2026-11-30
---

# cod_proy y el par con nombre

> [!warning] La regla más importante del módulo
> **Nunca agrupar por `cod_proy` solo.**

## Por qué

`cod_proy` **fusiona proyectos distintos**. El caso medido: el código `2086` junta BELLA VISTA I, BELLA VISTA II y VALENTINA.

De ahí salió el reporte de Marco sobre los nombres que "no salen completos": no era el largo del nombre, era la agrupación.

## Cuál es la identidad correcta

**El par `(cod_proy, nombre)`.** Se midieron 320 pares y **316 apuntan a un único proyecto** del Gestor.

Del lado del [[Gestor de Beneficiarios]] los nombres están bien: `gestor_cod` = `depto_id` + `-` + `proy_id`, **152 códigos, 1 a 1 con los nombres**. Esa es la clave de agrupación confiable, y por eso las pantallas muestran el nombre del Gestor cuando los dos sistemas difieren.

## Dónde está escrita la regla

Como **`COMMENT ON`** sobre la tabla `cartera_proyecto_catalogo`, con una migración dedicada.

La razón de ponerla ahí y no solo en un documento: **quien escriba el próximo reporte va a mirar el esquema, no este vault.**

## El catálogo

`cartera_proyecto_catalogo`, en la conexión `car`. Una fila por par, con índice único sobre el par, más el `gestor_cod` correspondiente, la cantidad de créditos, el `origen` y `activo`.

**Es la única tabla que el armado escribe.** No toca `projects` ni `beneficiaries`.

### Los códigos deducidos

Hay **29 créditos sin `cod_proy`**. El armado deduce el código apoyándose en el [[Vinculo vivienda-credito]], **y solo si hay unanimidad**: si las viviendas vinculadas de ese nombre apuntan todas al mismo código, se deduce; si no, se deja afuera.

Se marcan `origen='deducido'` y `activo=false`, para que nunca se confundan con un dato cargado. De los 29 se dedujeron 26; los otros 3 no tienen vínculo.

**Por eso el catálogo va después del vínculo.** Al revés, esos 26 quedan afuera.

## La causa raíz, con fecha

Los 29 créditos sin `cod_proy` son **todos desde marzo de 2026**. De los 4.415 anteriores, **ninguno**. Sus nombres promedian 51 caracteres contra 18, y llegan a 101.

El motivo está en el formulario: valida `cod_proy` como `nullable`, ningún formulario lo escribe, y el selector de proyecto es un combo de **texto libre que auto-registra**.

El nombre largo que reportó Marco y un lote de 9 créditos del 11-11 están entre esos 29.

## La trampa de fondo

`beneficiaries.proyecto` es **texto libre**, no una clave ajena. De ahí sale el riesgo de [[03 Decisiones/ADR-001 No renombrar proyectos|renombrar]] y el de borrar un proyecto cuyo texto difiere.

La salida propuesta y pendiente: una tabla al costado que una `idepro` con su proyecto, sin alterar el esquema viejo. Ver [[Deuda tecnica]].
