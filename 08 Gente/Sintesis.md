---
tags: [gente, externo]
actualizado: 2026-11-30
---

# Síntesis

La empresa externa por cuya aplicación pagan los beneficiarios. No es parte de UTIC.

## Qué les toca a ellos

- **La aplicación de pago.** La gente pone su número de carnet y paga.
- **La [[API de cobros]]**, que consulta y escribe en la base de SISDACA.
- **El reporte mensual** que mandan y que nosotros conciliamos.

## La regla

> [!warning] No se modifica
> La API no se toca. Es el acuerdo con ellos y funciona. Ver [[03 Decisiones/ADR-007 No tocar el residual ni la API|ADR-007]].

Palabras del usuario: *"la api no se modifica eso es con la app de sintesis q pagan"*.

Si un problema de datos parece exigir cambiar la API, la solución tiene que venir del lado de [[AEVSIE]]. **La gente paga por ahí**: un cambio que la rompa deja a los beneficiarios sin poder pagar.

## Lo que sí se mejoró de nuestro lado

Nada de la API, pero la conciliación de su reporte mensual:

- **Los cobros deshechos ya no se comparan.** No entraron en caja, así que compararlos daba diferencias falsas.
- **Si el archivo no trae la columna de estado, el sistema no asume nada**: lo declara en el resultado, porque cambia lo que se puede afirmar del cruce.
- Las cabeceras se resuelven con un mapeo propio, no por el orden de las columnas.
- Hay una **bitácora** que muestra la serie completa desde el primer archivo, incluidos **los meses sin archivo**, que son los que había que poder ver.

## Pendiente con ellos

- [ ] El defecto del nombre de canal en los datos de 2025, detectado en la conciliación — queda por cruzar y decidir si se les reporta
- [ ] El cruce de anulaciones contra sus registros
- [ ] Si alguna vez hay que coordinar un cambio en la API, **va por jefatura**, no directo

## Lo que conviene tener a mano cuando se hable con ellos

Que el número de préstamo ahora se arma como `C.I. + expedido` ([[idepro]]), igual que en el sistema anterior. Eso **mejora** la experiencia del que paga: puede deducir su propio código desde su cédula. No les cambia nada técnico, pero explica por qué los números nuevos tienen esa forma.
