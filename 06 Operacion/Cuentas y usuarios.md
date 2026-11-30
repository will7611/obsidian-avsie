---
tags: [operacion, cuentas]
actualizado: 2026-11-30
---

# Cuentas y usuarios

Decisiones sobre cuentas que **no son obvias y que si se olvidan rompen algo**. Están acá porque son el tipo de cosa que nadie documenta y que alguien "corrige" seis meses después.

## La regla que no se puede romper

> [!danger] La contraseña de Edwin Gemio NO se modifica
> La usa para **SIGES, SIGEPRO y SIMCO**. Cambiarla en AEVSIE lo deja afuera de tres sistemas.

El seeder **no lo puede alcanzar**: busca por `usr_usuario`, email e `id_sisdaca`, y ninguno coincide. Pero está verificado a propósito, no por casualidad.

**Omar Gemio no es Edwin Gemio.** Mismo apellido, personas distintas. Antes de correr cualquier cosa que toque Gemio, listar a todos los Gemio y mirar.

## El usuario mal escrito que se deja así

`kimberly.cazorla` tiene el nombre mal escrito en el usuario. **Se queda así**, por instrucción:

> "eso se queda nomas asi con ese user"

Si alguien lo "corrige", esa persona pierde su cuenta.

## Los roles no los pone el seeder

Por instrucción:

> "deja los roles solo respuesta no modifiques el seeeder lo haremos por sitema"

El seeder crea las cuentas; **los roles se asignan desde el sistema**. Si una cuenta nueva no ve nada, es esto, no una falla.

## Las tres cuentas que se agregaron

| Persona | Dónde | Detalle |
|---|---|---|
| Paula Arrieta | ya existía | Contraseña por defecto, `reset_hasta` 2026-12-31 |
| Omar Gemio | las tres bases | Creada. `reset_hasta` 2026-12-31 |
| Cecilia Cornejo | las tres bases | Creada. `reset_hasta` 2026-12-31 |

`reset_hasta` es la fecha límite para que cambien la contraseña por defecto. **Pasada esa fecha hay que revisarlas.**

## El defecto que casi dejó dos cuentas sin crear

`isset($crearGb[...])` es **false para null**, así que las dos cuentas nuevas del Gestor se salteaban en silencio. Se arregló con `array_key_exists`.

Cómo se detectó: en la salida del seeder **no aparecía la línea `· Gestor N°`** para esas dos personas. Si alguna vez se agregan cuentas y esa línea no aparece, es esto.

## Datos que hacen falta para el seeder

El `id_bn` — el número de cuenta en el Gestor — **no se puede adivinar**: si se pone uno que no existe, el seeder **crea** una cuenta con ese número, y si la persona ya tenía una quedan dos.

Los últimos ids al momento de correrlo: **beneficiarios 116**, **sisdaca 1057**.

El seeder alinea la secuencia antes y después de insertar con id explícito. Si la secuencia quedara atrás del `max(id)`, la próxima cuenta que cree el propio Gestor chocaría.

## Buscar personas: por apellido, no por correo

**118 cuentas de AEVSIE no tienen correo cargado.** Buscar por correo no las encuentra aunque existan. El script de verificación busca por apellido por eso.

## Pendiente

- [ ] Revisar las tres cuentas con `reset_hasta` después del 2026-12-31
- [ ] Asignarles los roles desde el sistema a Omar Gemio y Cecilia Cornejo
- [ ] Confirmar `nombres2` y `apmat` de los dos nuevos, que ninguna de las tres bases separa
