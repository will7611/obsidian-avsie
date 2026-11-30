---
tags: [inicio]
actualizado: 2026-11-30
---

# AEVSIE — Inicio

Unir las viviendas del **Gestor de Beneficiarios** con los créditos de **SISDACA**, sin tocar ni un dato de los que ya existen.

## Dónde está todo

- **Hoy** → [[01 Bitacora/2026-11-30|2026-11-30]] · [[Linea de tiempo]]
- **Los sistemas** → [[AEVSIE]] · [[SISDACA Cartera]] · [[Gestor de Beneficiarios]] · [[SISDACA residual]] · [[API de cobros]]
- **Por qué hicimos lo que hicimos** → [[03 Decisiones/ADR-001 No renombrar proyectos|las decisiones]]
- **Los conceptos que hay que entender** → [[idepro]] · [[unid_hab_id]] · [[Vinculo vivienda-credito]] · [[cod_proy y el par con nombre]]
- **Lo que falta** → [[Preguntas abiertas]] · [[Deuda tecnica]] · [[Casos de datos reportados]]
- **Cómo se opera** → [[Despliegue]] · [[Comandos]] · [[Pruebas]]

## El estado, en números

| | |
|---|---|
| Viviendas | 12.017 |
| Unidas a su crédito | 9.330 |
| de ellas verificadas con más de una señal | 9.113 |
| En conflicto, esperando decisión humana | 11 |
| Pendientes de revisar | 35 |
| Sin crédito cargado | 2.641 |

Antes de esta vuelta: 9.271 vinculados, 7.891 de confianza alta, 70 conflictos.

## Las tres reglas que no se negocian

1. **No se corrige ningún dato cargado.** Esos créditos tienen pagos.
2. **No se toca el [[SISDACA residual]] ni la [[API de cobros]].**
3. **Al servidor solo se le pide `migrate` y `seed`.** Ver [[Despliegue]].

## Lo próximo

- [ ] Que el administrador corra las migraciones en pruebas → [[Despliegue]]
- [ ] Verificar que el control 3 dé **83** → [[Comandos]]
- [ ] Abrir las cuatro pantallas nuevas por primera vez → [[Gestor de Beneficiarios]]
- [ ] Pruebas de `resolverParaUnidad` y de `guardar()` respetando `manual` → [[Pruebas]]
- [ ] Decidir sobre la tabla al costado para proyectos → [[Deuda tecnica]]

## Cómo usar este vault

Cada día, una nota en `01 Bitacora` con la plantilla [[Bitacora diaria]]. Lo que se decide va a `03 Decisiones` como una nota aparte, con la plantilla [[Decision]] — una decisión por nota, para poder enlazarla desde donde haga falta.

Lo que se aprende sobre los datos va a `04 Conceptos`. Lo que queda sin resolver, a `05 Pendientes`, y se saca de ahí solo cuando se resuelve de verdad.
