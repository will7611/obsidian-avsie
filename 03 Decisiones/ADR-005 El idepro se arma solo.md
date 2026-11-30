---
tags: [decision]
fecha: 2026-11-27
estado: vigente
---

# ADR-005 — El idepro se arma solo

## El problema

El campo **Nº préstamo** era texto libre en el formulario de alta. Nadie lo dejaba vacío: el operador escribía, y al escribir elegía `QR` como expedido casi siempre.

Resultado medido: **2.433 créditos con un expedido que no corresponde a la cédula**, más unos 20 con valores basura (`1I`, `VS`, `UC`, `MS`, `BENI`, `0`).

## El hallazgo que cambió el alcance

**El servidor ya lo generaba.** `SdBeneficiarioController` línea 261:

```php
$idepro = strtoupper(trim($data['idepro'] ?? '')) ?: $ci . $data['expedido'];
```

Es la misma regla del [[SISDACA residual]]. El backend estaba bien desde el principio.

**El problema era la pantalla**, que lo pedía. Casi implementé algo que ya existía; fue la tercera vez ese día. La lección: revisar el controlador antes de proponer.

## La decisión

El campo se muestra **armado y de solo lectura**, con candado. `form.idepro` queda vacío, así el servidor lo genera con su propia regla — **no hay dos lugares calculando lo mismo**.

Se destraba **solo si choca** con otro crédito, y entonces el aviso dice de quién es el número: nombre, estado y proyecto.

## Lo que esto afecta

**Solo a los beneficiarios nuevos.** Ni un registro existente se toca; los 2.433 con `QR` quedan como están.

**La página pública mejora:** la gente paga con código de préstamo y cédula, así que si el número se deriva de la cédula, el beneficiario **puede deducir su propio código**.

**El alta estaba más protegida de lo que creía.** Se verificó: `expedido` es `required` contra lista cerrada, y `ci` valida `^(E-?)?\d{4,12}$`. Esa expresión **rechaza una cédula con la extensión pegada**, así que no pueden entrar casos nuevos de los 347 que existen.

## El riesgo residual, y cómo cerrarlo

**Quien tenga dos créditos va a chocar.** Mismo C.I. + mismo expedido = mismo número. Hoy el campo se destraba y el operador escribe lo que se le ocurra, y ahí podemos generar inconsistencias nuevas.

**La convención ya existe en los datos: 5.580 números terminan en `R01`.**

Propuesta pendiente: que el sistema **sugiera el siguiente sufijo libre** siguiendo esa convención, en lugar de dejarlo al criterio de cada uno. Ver [[Pendientes]].

## Un cambio que sí hubo en el backend

El endpoint `verificar` devolvía solo `existe: true`. Ahora devuelve **de quién es** el número. Si el operador no puede escribirlo, el aviso tiene que decirle qué lo ocupa, para que sepa si es un error de carga o una reactivación.
