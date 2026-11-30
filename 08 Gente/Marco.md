---
tags: [gente]
actualizado: 2026-11-30
---

# Marco

Usuario del sistema. El que reportó el problema de los nombres de proyecto.

## Lo que reportó

Que los nombres de proyecto **"no salen completos"** y que al seleccionar se toma el primero.

Su ejemplo, en sus palabras: un proyecto *San Matías* de la ciudad de Sucre, altura Alto San Matías SP-55, y otro proyecto *San Matías* distinto — el nombre no sale completo, se selecciona el primero, y queda mal.

## Qué resultó ser

**Tenía razón, pero la causa era otra.** No era el largo del nombre: era que un mismo `cod_proy` agrupa proyectos distintos. Ver [[cod_proy y el par con nombre]].

Su nombre largo está entre los **29 créditos sin `cod_proy`**, y el catálogo lo resuelve al `cod_proy 1206` — el mismo que `NUEVO AMANECER EL TORITO-SP2`.

Y hay un dato que confirma lo que vio: esos 29 créditos son **todos desde marzo de 2026**, y sus nombres promedian 51 caracteres contra 18 del resto. Él estaba viendo el síntoma de que el selector de proyecto es texto libre que auto-registra.

## Lo que hay que decirle

- Su reporte fue correcto y llevó a encontrar la causa raíz.
- **Los nombres no se van a corregir.** Esos proyectos tienen pagos: [[03 Decisiones/ADR-001 No renombrar proyectos|ADR-001]].
- Lo que sí cambió: las pantallas ahora muestran el nombre del Gestor, que es el confiable, y ningún reporte agrupa más por `cod_proy` solo.

## Pendiente con él

- [ ] Mostrarle el catálogo y que confirme que sus proyectos quedaron bien separados
- [ ] Preguntarle si al cargar vio el selector de proyecto como texto libre, y si alguna vez tipeó un nombre nuevo sin darse cuenta
