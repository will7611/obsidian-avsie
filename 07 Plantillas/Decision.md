---
tags: [decision]
fecha: {{date:YYYY-MM-DD}}
estado: vigente
---

# ADR-NNN — Título en una línea

## El problema

Qué pasaba, con el número que lo demuestra. Si no hay número, decirlo.

## La decisión

Una frase. Lo que se decidió, no lo que se consideró.

## Por qué

Las razones, con la medición al lado. Si una razón no se puede medir, decir que es un criterio y no un dato.

## Qué se hizo en su lugar

Si se descartó el camino obvio, qué se hizo en cambio.

## Consecuencias

Lo que esta decisión obliga a hacer, y lo que rompe. Incluir el costo, no solo el beneficio: **una decisión escrita sin su costo es propaganda, no documentación.**

## Lo que queda abierto

Lo que esta decisión no resuelve y hay que decidir después.

---

**Cómo numerar:** la siguiente libre. Nunca reusar un número, aunque la decisión se revierta.

**Si se revierte:** no se borra. Se cambia `estado: revertida` en el frontmatter y se agrega al final por qué, con enlace a la que la reemplaza. El registro de lo que se intentó y no funcionó es la parte más útil.
