---
tags: [sistema, nuestro]
actualizado: 2026-11-30
---

# SISDACA Cartera

Módulo de [[AEVSIE]]. Lleva los créditos: cuánto se prestó, qué se pagó, qué se debe. Conexión `car`, base `local_sisdaca_pruebas_3`.

Un crédito se identifica por su [[idepro]].

## Las tablas que importan

| Tabla | Guarda | Se une por |
|---|---|---|
| `beneficiaries` | El crédito y su titular | `idepro` |
| `plans` | El plan de cuotas | **`idepro`** |
| `readjustments` | Cuotas reajustadas | `idepro` |
| `payments` | Los pagos | **`numprestamo`** |
| `projects` | Los proyectos | `nombre_proyecto`, único |

**No existe `plans.numprestamo`.** Un join que asuma que las dos usan la misma columna falla en ejecución y no al leer el código. Ya pasó.

## La trampa de fondo

`beneficiaries.proyecto` es **texto libre**, no una clave ajena. `projects.nombre_proyecto` tiene índice único, pero el texto del beneficiario puede diferir en un espacio o un acento y entonces no coincide con nada.

De ahí sale casi toda la deuda de datos. Ver [[cod_proy y el par con nombre]] y [[Deuda tecnica]].

## Los flujos

**Activación** — `ActivacionController@aprobar`. Dos personas distintas: quien solicita no puede aprobar. Dentro de una transacción:

1. Verifica que esté pendiente y que el aprobador no sea el solicitante
2. Toma el beneficiario con `lockForUpdate()`
3. `CarteraGuardia::antes()`
4. `PlanVigenteService::escribir()` genera el plan
5. Actualiza a VIGENTE, sin pisar un `monto_activado` ya cargado
6. `CarteraGuardia::despues()` — **si quedó descuadrado, aborta**

Después del commit, **fuera de la transacción y dentro de un `try`**, se escribe el [[Vinculo vivienda-credito]].

**Liquidación** — cierre del crédito y descuentos, como asientos en `payments`.

**Correcciones** — el camino para arreglar un dato con permiso y con rastro. Por eso el C.I. y el idepro son de solo lectura en el formulario.

**Conciliación contra Síntesis** — carga el reporte mensual, previsualiza sin escribir, descarta los cobros deshechos, y si el archivo no trae la columna de estado **lo declara en lugar de asumir**. La bitácora muestra la serie completa, incluidos los meses sin archivo.

## Lo que falta

- Ningún reporte exporta a **PDF**, solo a Excel.
- El reporte pivot tiene **un solo filtro**: período.

Ver [[Pendientes]] y [[Deuda tecnica]].
