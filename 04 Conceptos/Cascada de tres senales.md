---
tags:
  - concepto
  - logica
actualizado: 2026-11-30
---

# Cascada de tres señales

La regla que decide a qué crédito pertenece una vivienda. Vive en **`GbVinculoService`**, en un solo lugar.

## Por qué en un servicio y no repetida

La necesitan dos llamadores con formas de cargar datos muy distintas: el comando que resuelve 12.000 unidades con mapas en memoria, y la pantalla que resuelve una. **Si cada uno trae su copia, en seis meses dicen cosas distintas.**

## Las tres señales, en orden

| Orden | Señal | De dónde | Cobertura |
|---|---|---|---|
| 1 | **`id_cartera`** | `extracreditos.id_cartera` → `beneficiaries.id` | 9.117 |
| 2 | **código guardado** | `extracreditos.codigo_prest_restruc` → `beneficiaries.idepro` | 8.196 |
| 3 | **cédula** | `ci_titular` / `ci_beneficiario_final`, **solo dígitos** | — |

Por qué `id_cartera` va primero: [[03 Decisiones/ADR-002 id_cartera como senal principal|ADR-002]].

## Lo que NO es señal

**El cruce por vivienda — proyecto + manzano + lote.** El manzano de SISDACA lo escribió un sincronizador que lo copiaba del Gestor emparejando por cédula: compararlos es comparar el Gestor contra una copia de sí mismo.

## Cómo decide

```php
decidirParaUnidad($porCartera, $porGuardado, $porCedula, $candCi, $guardadoCrudo, $guardadoExiste)
```

**No consulta nada**: recibe lo que cada señal ya resolvió y solo decide. Esa separación es lo que permite probarla sin montar las tres bases, y **conviene no romperla**.

1. `id_cartera` y nada la contradice → **alta** (`cartera`, o `cartera_y_otra` si otra coincide)
2. `id_cartera` y otra dice algo distinto → se toma igual, pero **media**, con nota. *Tomar la mejor señal no es razón para dejar de avisar que algo no cuadra.*
3. Sin `id_cartera`, código guardado y cédula coinciden → **alta** (`ambos`)
4. Se contradicen → **`en_conflicto`**: no elige. [[03 Decisiones/ADR-003 El sistema no elige en conflicto|ADR-003]]
5. Una sola señal → **media**
6. Varios candidatos por cédula, sin `id_cartera` → **`en_conflicto`**
7. Código guardado que apunta a un crédito inexistente, y nada más → **`pendiente`**
8. Nada → **`sin_credito`**

## Las dos entradas

| Método | Desde dónde | Qué hace |
|---|---|---|
| `resolverParaCredito($idepro, $ci)` | Al aprobar una activación | Del crédito a la vivienda. **Solo resuelve, no escribe.** Si ya hay vínculo, lo devuelve sin recalcular |
| `resolverParaUnidad($unidHabId)` | Al abrir una ficha | De la vivienda al crédito, cinco consultas puntuales. Escribe si resuelve |
| `guardar(...)` | Ambas | Escribe la fila y su historia, respetando `manual` |

## Los tres invariantes

Cubiertos por prueba porque **los tres se rompieron una vez**:

1. **`id_cartera` siempre gana.**
2. **Un conflicto nunca trae idepro, ni método, ni confianza.**
3. **Un vinculado nunca viene a medias**: siempre idepro, confianza y método.

Ver [[Pruebas]].
