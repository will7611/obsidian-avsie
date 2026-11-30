---
tags: [decision]
fecha: 2026-11-27
estado: vigente
---

# ADR-003 — Cuando las señales se contradicen, el sistema no elige

## El problema

En la [[Cascada de tres senales]] pasa que dos evidencias apuntan a créditos distintos. Por ejemplo: el código guardado dice un crédito y la cédula dice otro, y no hay `id_cartera` que lo defina.

Había dos caminos: elegir el más probable, o no elegir.

## La decisión

**El sistema no elige.** El caso queda en estado `en_conflicto`, con `idepro`, `confianza` y `metodo` en **null**, y pasa a la cola de revisión para que lo decida una persona.

## Por qué

Elegir acertaría la mayoría de las veces. Pero **una vivienda asignada al crédito equivocado significa un pago mal imputado**, y eso es peor que un caso sin resolver: un caso sin resolver se ve, un pago mal imputado no.

Esto no es teórico. Había un criterio automático de desempate y **acertaba 6 de 10**. Ver [[03 Decisiones/ADR-006 Eliminar el desempate por cedula|ADR-006]].

## El invariante, y el defecto que lo motivó

**Un conflicto nunca trae `idepro`, ni `metodo`, ni `confianza`.**

Hubo un defecto real: la fila arrastraba el método de la primera pasada, y la ficha mostraba "en conflicto" con un método al lado — una contradicción que solo se vio cuando el resumen se desglosó por método.

Hoy está cubierto por prueba. Ver [[Pruebas]].

## Lo que se muestra al usuario

Cada caso de la cola trae:

- Las alternativas, con nombre y estado de cada crédito.
- **Por qué** no se pudo resolver, escrito en palabras: *"El codigo guardado dice X y la cedula dice Y, no hay id_cartera que lo defina, y el sistema no elige."*
- Los datos de la vivienda, para poder ubicarla.

Si esa explicación no se entiende, es un defecto nuestro: el texto lo escribimos nosotros y está ahí para que alguien pueda decidir.

## Lo que decide una persona, queda

`guardar()` verifica antes de escribir: si la fila tiene método `manual` y lo nuevo no, **no escribe y devuelve false**. Ni el rearmado ni ningún proceso automático pisa una decisión humana. Solo otra decisión manual la cambia.

## Dos estados que no son lo mismo

| Estado | Qué pasó |
|---|---|
| `pendiente` | Hay un rastro que revisar, pero ninguna señal alcanzó |
| `en_conflicto` | Hay más de un crédito posible y se contradicen |
| `sin_credito` | No hay nada que vincular |

La distinción entre `pendiente` y `sin_credito` es a propósito: en el primero hay una pista, en el segundo no hay nada. Antes se veían iguales.
