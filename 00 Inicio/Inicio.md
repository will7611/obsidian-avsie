---
tags: [inicio]
actualizado: 2026-11-30
---

# AEVSIE — Inicio

Unir las viviendas del **Gestor de Beneficiarios** con los créditos de **SISDACA**, sin tocar ni un dato de los que ya existen.

## Dónde está todo

- **El mapa visual** → [[Los cuatro sistemas.canvas|Los cuatro sistemas]] — quién escribe en cada base, de un vistazo
- **Hoy** → [[01 Bitacora/2026-11-30|2026-11-30]] · [[Linea de tiempo]]
- **Los sistemas** → [[AEVSIE]] · [[SISDACA Cartera]] · [[Gestor de Beneficiarios]] · [[SISDACA residual]] · [[API de cobros]]
- **Por qué hicimos lo que hicimos** → [[03 Decisiones/ADR-001 No renombrar proyectos|las decisiones]]
- **Los conceptos** → [[Glosario]] · [[idepro]] · [[unid_hab_id]] · [[Vinculo vivienda-credito]] · [[cod_proy y el par con nombre]] · [[Cascada de tres senales]]
- **Lo que falta** → [[Preguntas abiertas]] · [[Deuda tecnica]] · [[Casos de datos reportados]]
- **Cómo se opera** → [[Despliegue]] · [[Comandos]] · [[Pruebas]] · [[Checklists]] · [[Cuentas y usuarios]]
- **Con quién** → [[Marco]] · [[Administrador del servidor]] · [[Los que prueban]] · [[Jefatura]] · [[Sintesis]]
- **Los números, fechados** → [[Como medir]] · [[2026-11-27 estado del vinculo]]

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

**El día a día:** `Ctrl+P` → *Abrir nota diaria*. Crea la nota del día en `01 Bitacora` con la plantilla [[Bitacora diaria]] ya puesta. Todo lo del día entra ahí; lo que sobrevive se promueve a una nota permanente.

**Los dos atajos:** `Ctrl+O` salta a cualquier nota por nombre. `Ctrl+Shift+F` busca en todo el vault — antes de preguntar un dato, buscalo acá.

**El tablero de pendientes:** `Ctrl+Shift+F` → buscá `- [ ]` → guardá la búsqueda como marcador. Queda en la barra lateral y te muestra todas las tareas abiertas del vault.

**Dónde va cada cosa:**

| Qué | Dónde | Con qué plantilla |
|---|---|---|
| Lo del día | `01 Bitacora` | [[Bitacora diaria]] |
| Una decisión de fondo | `03 Decisiones` | [[Decision]] |
| Un reporte de prueba | `05 Pendientes` | [[Reporte de incidencia]] |
| Lo que se aprende de los datos | `04 Conceptos` | — |
| La salida de un control | `09 Mediciones` | [[Como medir]] |

Lo que queda sin resolver va a `05 Pendientes`, y **se saca de ahí solo cuando se resuelve de verdad**.

Las notas de `08 Gente` se mencionan con `[[Marco]]` cuando alguien reporta o pide algo. Después se abre su nota y los **backlinks** muestran todo lo pendiente con esa persona, sin llevar ninguna lista aparte.
