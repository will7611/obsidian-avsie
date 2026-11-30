---
tags: [gente, bloqueante]
actualizado: 2026-11-30
---

# Jefatura

Las decisiones que **no son técnicas** y que nadie en UTIC puede tomar solo. Son dos, y las dos están frenadas esperando respuesta.

## 1. ¿Quién carga las viviendas de un proyecto nuevo?

**Hoy no lo puede hacer ninguno de los sistemas.**

El dato que lo prueba: el `store()` de unidades del Gestor está vacío, y `created_at` está vacío en **12.010 de las 12.017** filas. Las viviendas se cargaron por fuera de la aplicación.

**Por qué es urgente:** cuando aparezca el próximo proyecto, no hay camino. No se resuelve solo con código — hay que decidir **quién** y **por dónde**, y recién después se construye.

**Cómo plantearlo:** no como un defecto del sistema, sino como un proceso que nunca existió. Alguien cargó esas 12.017 viviendas de alguna forma; la pregunta es si ese alguien sigue y si ese camino se puede repetir.

## 2. ¿Se autoriza el arreglo de la página pública de pago?

La consulta de pago del [[SISDACA residual]] desreferencia `->saldo_credito` **antes** de verificar si encontró algo, así que el mensaje "no se encontró" es código muerto.

**A quién afecta:** a las **347 personas** (3,7%) que tienen el C.I. cargado con la extensión pegada dentro del número. No se las encuentra escribiendo sus dígitos, y por lo tanto **no pueden pagar por la página**.

**Son dos líneas de código.**

**Por qué necesita autorización:** ese sistema es de solo lectura por decisión ([[03 Decisiones/ADR-007 No tocar el residual ni la API|ADR-007]]). Tocarlo sin permiso rompería el acuerdo.

**Cómo plantearlo:** el costo de no hacerlo es que 347 beneficiarios no pueden pagar en línea. El riesgo de hacerlo es mínimo y verificable: dos líneas, en una consulta de lectura.

## Para informar, no para decidir

Cosas que conviene que sepan aunque no haya que preguntarles nada:

- **El vínculo funciona**: 9.330 de 12.017 viviendas unidas a su crédito, 9.113 con más de una evidencia. Antes no había ninguna.
- **No se modificó ni un dato existente.** Las únicas tablas que se escriben son cuatro nuevas; si se borran, los dos sistemas quedan como estaban.
- **La copia del saldo del Gestor independiente está Bs 21.287.317 desviada** y difiere en el 65,8% de los créditos. AEVSIE no la usa, pero si alguien reporta cifras desde ahí, no cuadran por eso.
- **Hay hallazgos de seguridad en sistemas que no manejamos** — credenciales personales en código, rutas sin autenticación, claves privadas en un repositorio. Reportados, no tocados. Ver [[Casos de datos reportados]].

## Pendiente

- [ ] Llevar la pregunta 1 — quién carga las viviendas
- [ ] Llevar la pregunta 2 — autorización para las dos líneas
- [ ] Informar el estado del vínculo con los números de arriba
