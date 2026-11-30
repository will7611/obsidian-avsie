---
tags: [medicion]
fecha: 2026-11-27
---

# 2026-11-27 — Estado del vínculo

La primera medición completa, después de adoptar `id_cartera`. **Es la línea de base**: todo lo que venga después se compara contra esto.

## Los números

| Qué | Antes | Después |
|---|---|---|
| Vinculados | 9.271 | **9.330** |
| de confianza alta | 7.891 | **9.113** |
| En conflicto | 70 | **11** |
| Cola de revisión | 82 | **46** |
| Pendientes | — | 35 |
| Sin crédito | — | 2.641 |
| **Total de viviendas** | | **12.017** |

## Qué cambió y por qué

El salto de confianza alta — de 7.891 a 9.113, o sea del 85% al 97,7% de los vinculados — viene de adoptar `id_cartera` como primera señal. Ver [[03 Decisiones/ADR-002 id_cartera como senal principal|ADR-002]].

Los conflictos bajaron de 70 a 11 **no porque el desempate viejo los resolviera** — al contrario: muchos de los que "resolvía" estaban mal, acertaba 6 de 10. Bajaron porque apareció una señal de verdad.

## La medición que sostiene todo

`id_cartera` coincide con el vínculo reconstruido por las otras dos señales en **9.051 de 9.055 casos (99,96%)**.

Es una confirmación **independiente**, y eso es lo que importa: el cruce por cédula era circular, porque la sincronización anterior había escrito datos del Gestor dentro de SISDACA — tocó 9.053 de 9.414 filas.

## Otras mediciones del día

| Qué | Resultado |
|---|---|
| Cobertura de `id_cartera` | 9.117 unidades |
| Cobertura de `codigo_prest_restruc` | 8.196 |
| Control 5, antes de arreglarlo | 478 falsos positivos |
| Control 5, después | 13 reales |
| Pares `(cod_proy, nombre)` medidos | 320, de los cuales **316** apuntan a un solo proyecto |
| Créditos sin `cod_proy` | 29, **todos** desde marzo de 2026 |
| de esos, deducidos por unanimidad | 26 |
| Ideproses con sufijo `R01` | 5.580 — y en **cero** casos existe el idepro base |
| Créditos con expedido `QR` | 2.433, con pagos en el 70,3% |
| C.I. con la extensión pegada | 347 (3,7%), 271 con `expedido` vacío |
| Viviendas cuyo `unid_hab_id` quedó desactualizado | 186, de las cuales solo 3 por exceso de largo |
| Desvío de la copia del saldo del Gestor | **Bs 21.287.317**, en el 65,8% de los créditos |

## Lo que no se midió en el entorno de pruebas

**Nada.** Las migraciones no corrieron ahí. Esta medición es del entorno local. Ver [[Administrador del servidor]].
