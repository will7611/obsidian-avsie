---
tags: [concepto, dato]
actualizado: 2026-11-30
---

# unid_hab_id

La identidad de una **vivienda** en el [[Gestor de Beneficiarios]], y la clave de todas las tablas nuevas.

## Cómo se arma

```
orden . depto_id(1 dígito) . proy_id(2) . manzano(5, con ceros) . lote(5)
```

`varchar(17)`. Se genera **una sola vez al cargar la vivienda y nunca se regenera**.

## Por qué se puede usar como clave

**Es único en 12.017 de 12.017 filas.** Sin una sola repetición. Se verificó, y por eso se eligió.

## La trampa: está congelado como descripción

Si alguien editó el manzano o el lote **después** de la carga, el código ya no los refleja.

Hay **186 viviendas** en esa situación: en 183 el texto cambió después, y solo 3 exceden los 5 caracteres previstos.

> [!warning] No regenerar
> El código es **válido como identificador** y está **desactualizado como descripción**. Regenerarlo para "arreglarlo" rompería todos los vínculos.

Me equivoqué al interpretar esto la primera vez: dije que el roto era el ID y no la columna. Era al revés.

## Por qué importa el índice único

`aev_vinculo_credito.unid_hab_id` tiene índice único, y eso es lo que hace **seguro escribir el vínculo bajo demanda desde una lectura**: si dos pedidos resuelven la misma vivienda a la vez, uno gana y el otro vuelve a leer la fila que escribió el primero.

Sin esa restricción, la resolución perezosa de [[03 Decisiones/ADR-004 Solo migrate y seed al servidor|ADR-004]] no sería viable.

## Lo que no se puede hacer con él

**No se pueden crear viviendas nuevas.** El `store()` de unidades está vacío, y `created_at` está vacío en 12.010 de 12.017 filas: se cargaron por fuera de la aplicación.

Nadie puede cargar hoy las viviendas de un proyecto nuevo. Ver [[Preguntas abiertas]].
