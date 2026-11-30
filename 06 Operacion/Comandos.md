---
tags: [operacion]
actualizado: 2026-11-30
---

# Comandos

> [!info] Una aclaración de diseño primero
> **Los comandos fueron herramienta de desarrollo, no el diseño.** Se escribieron para ver la salida mientras se construía. Que el sistema los necesitara para funcionar era un error, y está corregido: **ninguno es requisito**. Ver [[03 Decisiones/ADR-004 Solo migrate y seed al servidor|ADR-004]].

## La lista

| Comando | Qué hace | ¿Hace falta? |
|---|---|---|
| `cartera:vincular` | Rearma el vínculo de las 12.017 viviendas | **No.** Nace al activar y se resuelve al abrir la ficha. Hay botón |
| `cartera:catalogo-proyectos` | Arma el catálogo `(cod_proy, nombre)` | **No.** Hay botón |
| `cartera:control` | Seis controles sobre el estado del cruce | Herramienta de UTIC |
| `cartera:informe-proyectos` | Ocho controles de nombres, a CSV | Herramienta de UTIC |
| `cartera:exportar-diagnostico` | Exporta las tablas a CSV | Herramienta de UTIC |
| `cartera:verificar-compromisos` | Marca compromisos vencidos | **No.** Se calcula al abrir la pantalla |
| `cartera:auditar` | Busca inconsistencias | Hay botón en Correcciones |
| `cartera:actualizar-estados` | Recalcula ACTIVO/VENCIDO de las cuotas | Sí, periódico. Tiene `--dry-run` |

Se eliminó `cartera:nombres-proyecto`: proponía renombrados y dejarlo era dejar la tentación.

## El orden importa

**`cartera:catalogo-proyectos` va después de `cartera:vincular`.** Deduce el código de los 29 créditos que no lo tienen apoyándose en el vínculo; al revés, esos 26 quedan afuera.

El seeder los corre en ese orden.

## Los dos botones

En el tablero del [[Gestor de Beneficiarios]], con `cartera.administrar`:

```
POST /api/sisdaca/admin/rearmar/vinculos
POST /api/sisdaca/admin/rearmar/catalogo
```

Copian el patrón de `CorreccionController@auditar`, que ya existía en la casa, y por las mismas razones:

- **Candado**: dos personas apretando a la vez correrían el mismo trabajo sobre las mismas filas. El segundo recibe 409.
- **Freno** de un minuto: un botón que tarda invita a apretarlo de nuevo.
- **Tiempo**: `set_time_limit(300)` y `SET statement_timeout`.

**Son síncronos.** Si el servidor web corta antes, el trabajo termina del lado de la base pero el navegador ve un error. La salida entonces es partirlo en tandas con barra de progreso, **no subir más el límite**.

## El número de control que sirve de ancla

```
php artisan cartera:control --limite=25
```

**El control 3 tiene que dar 83** = 9.413 créditos − 9.330 vinculados. Si da 142, el vínculo no se guardó.

## La verificación de tablas

Todos los comandos y las pantallas que leen las tablas nuevas pasan por `GbTablas::aviso()` o `avisoCorto()`.

Existe por un defecto real: **cada comando verificaba su propia tabla y no las que leía.** `cartera:catalogo-proyectos` comprobaba el catálogo en `car` y después leía `aev_vinculo_credito` en la conexión del Gestor sin comprobarla, así que en un entorno sin migrar reventó con un `QueryException` a media ejecución.

Son cuatro tablas en **dos bases distintas**: hay que preguntar en la conexión de cada una.

**Dos mensajes distintos a propósito:** `aviso()` para consola, con el comando exacto; `avisoCorto()` para pantalla, sin comandos, porque el operador no va a correr artisan.
