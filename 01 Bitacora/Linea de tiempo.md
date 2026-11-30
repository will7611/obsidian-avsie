---
tags: [bitacora, historia]
actualizado: 2026-11-30
---

# Línea de tiempo

Lo que pasó, en orden. Las fechas que no tengo registradas las marco como tal en lugar de inventarlas.

## Antes (fecha no registrada)

Trabajo previo a que se empezara a llevar esta bitácora:

- **Flujos de cartera**: activación con solicitud y aprobación por personas distintas, liquidación, correcciones con rastro, auditoría de inconsistencias.
- **Conciliación contra Síntesis**: carga del reporte mensual, previsualización, cruce.
- **Reportes**: reporte de beneficiarios con cinco filtros y exportación, reporte pivot.
- **El Gestor dentro de AEVSIE**: ficha por áreas, proyectos, reportes por departamento.
- **Observaciones de la capacitación**: el pivot con un solo filtro, la falta de exportación a PDF.

## 2026-11-26

- Se crean las dos migraciones del Gestor: `aev_vinculo_credito` con su historia, y `aev_seguimiento`.

## 2026-11-27 — el día que cambió el enfoque

Ver la nota completa: [[2026-11-27]]

- Seeder de usuarios con Omar Gemio y Cecilia Cornejo. Commit y MR.
- Marco reporta que los nombres de proyecto "no salen completos".
- Se descarta renombrar: [[03 Decisiones/ADR-001 No renombrar proyectos|ADR-001]].
- **Se descubre `id_cartera`** y se vuelve la señal principal: [[03 Decisiones/ADR-002 id_cartera como senal principal|ADR-002]].
- Auditoría completa del sistema.
- Tres commits y el MR. 15 pruebas de la cascada.
- El idepro deja de escribirse a mano: [[03 Decisiones/ADR-005 El idepro se arma solo|ADR-005]].
- El vínculo pasa a nacer con el crédito, al aprobar la activación.
- Error del administrador del servidor por tablas sin migrar → nace `GbTablas`.
- Se decide que al servidor solo se le pida `migrate` y `seed`: [[03 Decisiones/ADR-004 Solo migrate y seed al servidor|ADR-004]].

## 2026-11-30

Ver la nota completa: [[2026-11-30]]

- Cuatro manuales: usuario y técnico de cada sistema.
- Este vault.

## Lo que todavía no pasó

El administrador no corrió las migraciones en pruebas, así que **nada de esto se probó en ese entorno**. Las cuatro pantallas nuevas siguen sin abrirse. Ver [[Preguntas abiertas]].
