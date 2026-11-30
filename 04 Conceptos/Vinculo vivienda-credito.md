---
tags: [concepto, logica]
actualizado: 2026-11-30
---

# Vínculo vivienda-crédito

Lo que no existía: **un lugar donde una casa y su crédito estén unidos.**

Sin eso no se podía saber a qué vivienda corresponde un pago, ni quién está en mora dentro de un proyecto, ni llamar por teléfono a quien debe — la deuda estaba en [[SISDACA Cartera]] y el teléfono en el [[Gestor de Beneficiarios]].

## Dónde vive

`aev_vinculo_credito`, en la conexión del Gestor. **Una fila por vivienda**, con [[unid_hab_id]] como clave única.

Más `aev_vinculo_credito_historia`, que guarda cada cambio.

## Las columnas

`unid_hab_id` · `idepro` · `estado` · `confianza` · `metodo` · `ci_al_vincular` · `nota` · `vinculado_por` · `vinculado_at` · `retirado_at`

`retirado_at` permite retirar un vínculo sin borrarlo; todas las consultas filtran `whereNull('retirado_at')`.

## Los estados

| Estado | Significado |
|---|---|
| `vinculado` | Hay un crédito, con confianza *alta* o *media* |
| `en_conflicto` | Más de un candidato. **idepro, confianza y metodo en null** |
| `pendiente` | Hay un rastro que revisar, pero ninguna señal alcanzó |
| `sin_credito` | No hay nada que vincular |

## El método

Dice **con qué evidencia** se vinculó: `cartera`, `cartera_y_otra`, `ambos`, `guardado`, `cedula`, `manual`.

**`manual` gana siempre.** `guardar()` lo verifica antes de escribir: si la fila tiene método `manual` y lo nuevo no, **no escribe y devuelve false**.

## Cómo se crea, hoy

Tres caminos, y ninguno requiere consola:

1. **Al aprobar una activación** — el camino principal. Resuelve el problema de raíz: de los 772 créditos que no se pudieron unir, **768 fallaron porque nacieron sin vínculo** y hubo que adivinarlo meses después, cuando el manzano y el lote ya estaban vacíos.
2. **Al abrir una ficha sin vínculo** — se resuelve en ese momento y se guarda.
3. **Con el botón del tablero o el seeder** — para adelantar trabajo de una.

Ver [[03 Decisiones/ADR-004 Solo migrate y seed al servidor|ADR-004]].

## Por qué el enganche de la activación está donde está

**Fuera de la transacción**: el vínculo vive en la base del Gestor y la activación en la de SISDACA. Son dos bases: no existe una transacción que cubra las dos.

**Dentro de un `try`**: una activación ya aprobada **no se puede caer** porque no se pudo escribir un vínculo. Si falla, se reporta y el crédito queda en la cola de revisión.

## El aviso de cambio de titular

`ci_al_vincular` guarda los dígitos de la cédula del crédito al momento de vincular. Si después cambia, la ficha avisa: hubo una sustitución o reasignación.

**El vínculo aguanta** — va por vivienda, no por persona — pero es un hecho que el área legal quiere saber, así que se muestra en lugar de callarlo.

## El estado actual

| | |
|---|---|
| Vinculados | 9.330 |
| de confianza alta | 9.113 |
| En conflicto | 11 |
| Pendientes | 35 |
| Sin crédito | 2.641 |
| Sostenidos por una sola señal | 212 |
