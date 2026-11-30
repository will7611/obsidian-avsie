---
tags: [pendiente, datos]
actualizado: 2026-11-30
---

# Casos de datos reportados

Por decisión expresa, **no se corrige ningún dato cargado** ([[03 Decisiones/ADR-001 No renombrar proyectos|ADR-001]]). Esta nota es el registro de lo que encontramos, para que nadie lo vuelva a descubrir desde cero y para poder decidir qué hacer con cada cosa.

## Del vínculo

| Caso | Cuántos | Qué significa |
|---|---|---|
| `id_cartera` apunta a créditos que no existen | **7** | El dato está, el crédito no |
| Vínculos en conflicto | **11** | Esperando decisión humana en la cola |
| Pendientes de revisar | **35** | Hay rastro, ninguna señal alcanzó |
| Sostenidos por **una sola señal** | **212** | Marcados como no verificados en la ficha |

Los 46 de la cola (35 + 11) son los que una persona tiene que mirar.

## De los créditos

| Caso | Cuántos | Detalle |
|---|---|---|
| Créditos con saldo desviado | **6** | Activados el 30-09-2025, Bs 182.691 |
| Departamentos que no coinciden entre sistemas | **6** | |
| Créditos sin `cod_proy` | **29** | **Todos** desde marzo de 2026 |
| Créditos con expedido `QR` | **2.433** | Ver [[idepro]] |
| Valores de expedido basura | ~20 | `1I`, `VS`, `UC`, `MS`, `BENI`, `0`, `1H` |

## De las personas

**347 C.I. (3,7%) cargados con la extensión pegada dentro del número** — `1234567LP` en el campo del C.I. en lugar de `1234567` más el expedido aparte. De esos, **271 tienen `expedido` vacío**.

Consecuencia: **a esa gente no se la encuentra escribiendo sus dígitos** en la página pública de pago.

Dos cosas sobre eso:

- El alta de [[AEVSIE]] ahora **impide** que entren nuevos: `ci` valida `^(E-?)?\d{4,12}$`.
- Dentro de AEVSIE la búsqueda compara solo dígitos, así que **acá sí los encuentra**.
- Lo que falta es el arreglo de la página pública, que **espera autorización**. Ver [[Preguntas abiertas]].

## De las viviendas

**186 viviendas** cuyo [[unid_hab_id]] ya no describe su manzano y lote actuales: en 183 el texto se editó después de la carga, y solo 3 exceden los 5 caracteres previstos.

**No hay que regenerarlo**: el código es válido como identificador y está desactualizado como descripción.

## Del saldo del Gestor

La copia congelada del Gestor independiente está **Bs 21.287.317 desviada** y difiere en el **65,8%** de los créditos. AEVSIE no la usa.

## Hallazgos en sistemas ajenos

Reportados, no tocados. Ver [[03 Decisiones/ADR-007 No tocar el residual ni la API|ADR-007]].

**[[SISDACA residual]]**
- La consulta de pago desreferencia `->saldo_credito` antes del null check → "no se encontró" es código muerto. **Dos líneas, esperando autorización.**
- La "firma" del QR es `sha256` mientras el XML declara `rsa-sha1`.
- Credenciales de ejemplo y claves privadas en la raíz del repositorio.

**[[API de cobros]]**
- Filtra mensajes de excepción al cliente.

**Gestor independiente**
- `middleware('auth')` comentado, con **3 rutas fuera del grupo autenticado**; una escribe teléfonos **sin auditoría**.
- Guzzle con `verify => false`, **credenciales de un Gmail personal en el código**, IP sin esquema — probablemente ya no funciona.
