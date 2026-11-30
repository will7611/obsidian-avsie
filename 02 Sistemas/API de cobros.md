---
tags: [sistema, ajeno, solo-lectura]
actualizado: 2026-11-30
---

# API de cobros

> [!warning] No se modifica
> Es el acuerdo con Síntesis y funciona. Ver [[03 Decisiones/ADR-007 No tocar el residual ni la API|ADR-007]].

`E:\will\sisdaca\apicobros\apicobros`. Recibe los pagos desde la aplicación de **Síntesis** y escribe en la base de [[SISDACA Cartera]].

## Cómo entra un pago

La gente pone su número de carnet en la aplicación de Síntesis y paga. El [[Gestor de Beneficiarios]] independiente también la consulta, por C.I., para traer saldos.

## Lo que sí cambió, y lo que no

- **La API no cambió.** Los pagos siguen entrando por donde entraban.
- **SISDACA registra los pagos**, como siempre.
- **Lo nuevo**: cuando un pago entra, ahora se puede saber **a qué vivienda corresponde**. Antes no. Eso es todo lo que aportó esta vuelta del lado de los pagos.

## Hallazgo reportado y no corregido

Filtra mensajes de excepción al cliente.

## Por qué no se mueve

Porque la gente paga por ahí. Cualquier cambio que la rompa deja a los beneficiarios sin poder pagar, y la coordinación con Síntesis no es nuestra. La solución a los problemas de datos tiene que venir del lado de [[AEVSIE]].
