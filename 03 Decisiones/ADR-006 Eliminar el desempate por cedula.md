---
tags: [decision]
fecha: 2026-11-27
estado: vigente
---

# ADR-006 — Eliminar el desempate por cédula dentro del idepro

## Qué era

Cuando dos señales se contradecían, había un criterio de desempate: mirar si el `idepro` **contenía la cédula** de la vivienda. Como el idepro se arma con `ci + expedido` (ver [[idepro]]), parecía una forma razonable de decidir.

Lo escribí yo.

## La medición

Se probó contra casos conocidos: **acertaba 6 de 10**.

## La decisión

**Se eliminó.** No se corrigió, no se ajustó el umbral: se sacó.

En su lugar, cuando las señales se contradicen el sistema no elige. Ver [[03 Decisiones/ADR-003 El sistema no elige en conflicto|ADR-003]].

## Por qué eliminar y no corregir

Un criterio que acierta 6 de 10 **no es un criterio, es una moneda con sesgo**. Y el costo de equivocarse no es simétrico: un vínculo mal asignado significa un pago mal imputado, que nadie ve.

## Por qué se borró el código en lugar de dejarlo sin uso

Las funciones `idepro_esDeLaCedula()` y `desempatar()` **se borraron**, y en su lugar quedó un comentario que explica por qué:

```php
// idepro_esDeLaCedula() y desempatar() se eliminaron el 27/11. Sostenian el
// desempate que acerto 6 de 10 veces. Se borran en lugar de dejarlas sin uso:
// una funcion que quedo porque "capaz sirve despues" es la que alguien vuelve
// a llamar sin leer por que se habia sacado.
```

El comentario vale más que el código: dice que se intentó, que se midió, y que no funcionó. Sin eso, alguien lo reescribe en seis meses.

## Lo que se ganó

Los conflictos pasaron de 70 a 11, pero **no porque el desempate los resolviera** — al contrario: muchos de los que "resolvía" estaban mal. La mejora vino de [[03 Decisiones/ADR-002 id_cartera como senal principal|adoptar `id_cartera`]], que es una señal de verdad.
