---
tags: [decision]
fecha: 2026-11-27
estado: vigente
---

# ADR-002 — `id_cartera` como señal principal

## El problema

Para unir una vivienda del [[Gestor de Beneficiarios]] con su crédito en [[SISDACA Cartera]] se venían usando dos señales: el código guardado (`codigo_prest_restruc`) y la cédula. El resultado era 9.271 vínculos con solo 7.891 de confianza alta y 70 conflictos.

Peor: **el cruce por cédula era circular.** La sincronización anterior escribía datos del Gestor dentro de SISDACA — tocó 9.053 de 9.414 filas — así que comparar esos campos era comparar el Gestor contra una copia de sí mismo.

## La decisión

**`extracreditos.id_cartera` pasa a ser la primera señal**, por delante de las otras dos.

Apunta a `beneficiaries.id`, que es la **llave primaria** de SISDACA, no un código de negocio.

## Por qué, con el número

- Cubre **9.117 unidades**, contra 8.196 de `codigo_prest_restruc`.
- Coincide con el vínculo reconstruido por las otras dos señales en **9.051 de 9.055 casos (99,96%)**.

Ese segundo número es lo que importa: es una confirmación **independiente**. No es circular, porque ninguna sincronización que revisamos escribe esa columna, y apunta al id y no al idepro.

**Nadie la estaba usando.** Era el mejor dato disponible y estaba ahí.

## Un argumento que usé y era falso

Dije que `id_cartera` era mejor porque "el idepro cambia cuando se reestructura". **Se midió y es falso**: hay 5.580 ideproses con sufijo `R01` y en **cero** casos existe el idepro base como otra fila. La decisión se sostiene por los números de arriba, no por ese argumento.

## Resultado

| | Antes | Después |
|---|---|---|
| Vinculados | 9.271 | **9.330** |
| Confianza alta | 7.891 | **9.113** |
| En conflicto | 70 | **11** |
| Cola de revisión | 82 | 46 |

## El riesgo que asumimos

**No sabemos quién escribió `id_cartera` ni cuándo.** Toda la vinculación descansa en ese dato y no auditamos su origen. Es la pregunta abierta más importante del proyecto. Ver [[Preguntas abiertas]].

Si resultara que lo escribió la misma sincronización que contaminó los otros campos, habría que revisar la confirmación independiente.

## Lo que no es señal

**El cruce por vivienda — proyecto + manzano + lote — no se usa**, aunque parezca lo más natural. El manzano de SISDACA lo escribió un sincronizador que lo copiaba del Gestor emparejando por cédula: también es circular.
