---
tags: [incidencia]
fecha: {{date:YYYY-MM-DD}}
estado: abierta
sistema:
gravedad:
reporto:
---

# Título en una línea, con la pantalla adelante

## Quién y cuándo

**Reportó:**
**Fecha y hora del caso:** — hace falta para buscarlo en el registro del servidor

## Lo que se esperaba

## Lo que pasó

El mensaje **completo**, copiado o en captura:

```

```

## Con qué dato

Sin esto casi nunca se puede reproducir.

- **Nº préstamo / C.I.:**
- **Código de vivienda:**
- **Proyecto:**

## Clasificación

Marcá una. La diferencia importa porque cambia a quién le toca:

- [ ] **Instalación** — falta un paso en el servidor. *"Esta pantalla necesita una tabla que todavía no se creó"*. Va al administrador
- [ ] **Permisos** — se asigna y listo
- [ ] **Dato viejo conocido** — ya está medido en [[Casos de datos reportados]]. No se corrige, por [[03 Decisiones/ADR-001 No renombrar proyectos|ADR-001]]
- [ ] **Programa** — es nuestro
- [ ] **Comportamiento correcto que se vio como error** — entonces el problema es el mensaje, y hay que reescribirlo
- [ ] **Un número que no cierra** — el más valioso. Ver abajo

## Si es un número que no cierra

Lo que el usuario sabe y el sistema dice. Esto es lo que más sirve, porque el usuario conoce su cartera y el sistema solo conoce los datos cargados.

| | |
|---|---|
| Lo que dice el sistema | |
| Lo que el usuario esperaba | |
| De dónde lo sabe | |

## Qué se hizo

-

## Cierre

**Causa:**
**Se arregló en:** (commit o nota)
**Si no se arregla, por qué:**

---

**Cómo nombrar la nota:** `AAAA-MM-DD pantalla — síntoma corto`.
Ejemplo: `2026-12-02 Tablero — la mora de Villa Esperanza no cierra`.

**Al cerrarla**, cambiar `estado: cerrada` en el frontmatter. No borrarla: una incidencia cerrada con su causa evita la próxima.
