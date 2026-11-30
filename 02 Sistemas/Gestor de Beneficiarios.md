---
tags: [sistema, nuestro]
actualizado: 2026-11-30
---

# Gestor de Beneficiarios

Módulo de [[AEVSIE]]. Lleva las **viviendas**: quién vive en cada casa, de qué proyecto, manzano y lote, y los datos de contacto. Base `bd_beneficiarios`.

Son **12.017 viviendas**, identificadas por [[unid_hab_id]].

Existe además un **Gestor independiente**, la aplicación original en producción, sobre la misma base.

## Lo que el Gestor no puede hacer

**No puede crear viviendas.** El `store()` de unidades está vacío, y `created_at` está vacío en 12.010 de 12.017 filas: se cargaron por fuera.

Es la pregunta abierta más importante: **nadie puede cargar hoy las viviendas de un proyecto nuevo.** Ver [[Preguntas abiertas]].

## El saldo congelado

El Gestor independiente guarda una copia del saldo **Bs 21.287.317 desviada**, que difiere en el 65,8% de los créditos.

AEVSIE **no usa esa copia**: lee el saldo de [[SISDACA Cartera]], que es la base que recibe los pagos.

## Las cuatro pantallas nuevas

Ninguna fue usada todavía por nadie.

| Pantalla | Contesta |
|---|---|
| **Tablero** | Cobertura del vínculo, mora por proyecto, seguimiento, cumplimiento |
| **Cartera de cobranza** | A quién llamar, cuánto debe, a qué número |
| **Revisión de vínculos** | Los 46 casos que el sistema no pudo decidir solo |
| **Bitácora de seguimiento** | Qué se hizo con cada beneficiario y qué prometió pagar |

Más los dos botones de mantenimiento en el tablero: *Rearmar vínculos* y *Reconstruir catálogo*. Ver [[Comandos]].

## Las tablas nuevas

| Tabla | Guarda |
|---|---|
| `aev_vinculo_credito` | El [[Vinculo vivienda-credito]], una fila por vivienda |
| `aev_vinculo_credito_historia` | Cada cambio de ese vínculo |
| `aev_seguimiento` | La bitácora de contactos y compromisos |

`unid_hab_id` tiene **índice único**, y eso es lo que hace seguro escribir el vínculo bajo demanda desde una lectura.

`idepro` **no** tiene único, a propósito: un crédito reclamado por dos viviendas es un dato que hay que poder ver, no un error a bloquear en la base.

## Dos trampas del código

**`GbCampos` declara un superconjunto de columnas.** `extrasocial.telefono_titul` está declarada y no existe; pedirla tumbaba la pantalla. Las lecturas filtran con `GbCampos::columnas('extrasocial')`. **El camino de guardado todavía no filtra.**

**`Conditionable::when($valor, $callback)`** hace `$valor = $valor instanceof Closure ? $valor($this) : $valor`. Pasar el mismo closure como condición y como callback **lo aplica dos veces**. Nos dio un `Duplicate alias`.
