---
tags: [decision]
fecha: 2026-11-27
estado: vigente
---

# ADR-001 — No renombrar proyectos

## El problema

Marco reportó que los nombres de proyecto "no salen completos" y que al seleccionar se toma el primero. Ejemplo suyo: un proyecto *San Matías* de Sucre, altura Alto San Matías SP-55, y otro *San Matías* distinto.

Se midieron 458 hallazgos: nombres repetidos, incompletos, con errores de tipeo, y un mismo `cod_proy` compartido por proyectos distintos.

La salida obvia era renombrar y unificar.

## La decisión

**No se renombra nada. No se fusiona nada. No se corrige ningún dato cargado.**

Palabras del usuario:

> "no debemos renombrar nada, debe quedar tal cual es porq deben tener datos y pagos y demas entonces eso no es viable"

> "no debe haber esa fusion son diferentes q lo hayan credo asi esta mal pero ya tienen datos y no podemos cambiar"

## Por qué

Esos proyectos **tienen pagos**. Un nombre cambiado arrastra consigo la trazabilidad de créditos que ya recibieron dinero.

Y hay un riesgo técnico concreto, descubierto en la auditoría: `ProyectoController@update` reescribe `beneficiaries.proyecto` **en masa, por coincidencia de texto exacto**. Los beneficiarios cuyo texto difiere en un espacio o un acento **no se renombran y quedan huérfanos**. El botón existe y no avisa antes.

## Qué se hizo en su lugar

- **Un informe de solo lectura** con los 458 hallazgos, en CSV.
- **Un catálogo**, `cartera_proyecto_catalogo`, que registra la identidad de cada proyecto sin tocar `projects`. Ver [[cod_proy y el par con nombre]].
- **Las pantallas muestran el nombre del Gestor** cuando los dos sistemas difieren, porque ese es el confiable: 152 códigos, 1 a 1 con los nombres.
- Se eliminó el comando `cartera:nombres-proyecto`, que proponía renombrados. Dejarlo era dejar la tentación.

## Consecuencias

- Los nombres raros **siguen ahí** y los usuarios los van a ver. Está dicho en los manuales.
- Cualquier reporte nuevo tiene que agrupar por el par `(cod_proy, nombre)`, nunca por `cod_proy` solo. La regla está escrita como `COMMENT ON` en la tabla, para quien lea el esquema y no este vault.
- Queda pendiente decidir una tabla al costado que una cada crédito con su proyecto sin alterar el esquema viejo. Ver [[Deuda tecnica]].
