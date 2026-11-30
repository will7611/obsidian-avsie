---
tags: [gente]
actualizado: 2026-11-30
---

# Los que prueban

Los usuarios que van a probar esta versión. Tienen cuatro manuales: usuario y técnico de cada sistema.

## Lo que les pedimos, en orden de valor

**1. Un número que no cierra.** Es lo más valioso y lo que solo ellos pueden dar. Ellos conocen sus proyectos; el sistema solo conoce los datos cargados. Donde las dos cosas no coincidan hay algo que arreglar, y puede ser el dato o puede ser nuestro cálculo.

**2. Una explicación que no se entiende.** Los textos del vínculo y de la cola de revisión los escribimos nosotros, y están ahí para que una persona pueda decidir. Si no se entienden, no sirven — y eso es un defecto nuestro, no de ellos.

**3. Un botón que no anda.** Importante, pero más fácil de encontrar que los dos anteriores.

## Las tres preguntas concretas que necesitamos que contesten

- [ ] **¿Qué filtros les faltan** en los reportes, y en qué orden de prioridad? No queremos agregar diez que nadie use
- [ ] **¿Qué reportes necesitan en PDF?** Hoy ninguno lo tiene; queremos empezar por los que de verdad se usan
- [ ] **¿A alguno le tocó un número de préstamo repetido?** Qué hizo. Queremos que el sistema sugiera el sufijo `R01` en lugar de dejarlo al criterio de cada uno

## Lo que hay que advertirles antes

**Que distingan tres mensajes**, para que no reporten lo que no es error:

| Mensaje | Qué es |
|---|---|
| *Esta pantalla necesita una tabla que todavía no se creó* | **Instalación.** No es error de sus datos |
| *No tiene permiso* | Se asigna y listo |
| Cualquier otro error, o pantalla en blanco | **Ese sí** nos interesa |

**Que los datos raros ya están medidos.** Nombres de proyecto repetidos, números de préstamo con expedido que no corresponde (2.433), cédulas con la extensión pegada (347). **No se van a corregir**, por [[03 Decisiones/ADR-001 No renombrar proyectos|ADR-001]]. Lo que se evita es que entren nuevos.

**Que no renombren un proyecto para "arreglar" un nombre.** Es la advertencia más importante: reescribe beneficiarios en masa por coincidencia de texto, y los que difieren en un espacio quedan huérfanos. Ver [[Deuda tecnica]].

**Que cuatro pantallas nunca las usó nadie** — tablero, cobranza, revisión de vínculos y bitácora. Van a encontrar cosas, y está bien.

## Lo que necesitamos que incluyan en cada reporte

Pantalla · qué hacía · qué esperaba · el mensaje **completo** · **con qué dato** (Nº préstamo, C.I. o código de vivienda) · la hora aproximada.

Sin el dato casi nunca se puede reproducir. La plantilla está en [[Reporte de incidencia]].

## Pendiente

- [ ] Mandar los cuatro manuales
- [ ] Confirmar que los nombres de menú y campo de los manuales coinciden con las pantallas reales — están escritos leyendo el código, no usándolas
- [ ] Juntar las respuestas a las tres preguntas de arriba
