---
tags: [decision]
fecha: 2026-11-27
estado: vigente
---

# ADR-004 — Al servidor solo se le pide `migrate` y `seed`

## El problema

El administrador del servidor corrió `cartera:catalogo-proyectos` y `cartera:control` en pruebas y los dos reventaron:

```
SQLSTATE[42P01]: Undefined table: 7 ERROR:  relation "aev_vinculo_credito" does not exist
```

Y ahí apareció el problema real, dicho por el usuario:

> "no puedo hacer en docker eso es del servidor"

> "para el siguiente mr q hagamos eso debe ser dinamico nada de q este haciendo eso a mas q sea migrate o seed"

Quien administra el servidor **no es quien usa el sistema**. Pedirle que corra comandos nuestros cada vez que haga falta rearmar algo lo deja de cuello de botella.

## La decisión

**A quien administra el servidor se le pide lo que es estándar de cualquier despliegue de Laravel — `migrate` y `seed` — y nada más.** Los comandos siguen existiendo para UTIC, pero no son requisito de nada.

## La admisión que hay que hacer

**Los comandos fueron herramienta de desarrollo, no el diseño.** Se escribieron para ver la salida mientras se construía. Que el sistema los necesitara para funcionar era un error mío.

## Tres caminos, de menos a más intervención

**1. Solo, sin que nadie haga nada**
- El vínculo nace **al aprobar la activación** (`ActivacionController::vincularVivienda`)
- Si falta, se resuelve **al abrir la ficha** (`GbCarteraService::porUnidad` → `resolverParaUnidad`)
- Los compromisos vencidos se calculan **al abrir la pantalla**: no necesitan proceso

**2. Un botón**, en el tablero, con `cartera.administrar`. Copia el patrón de `CorreccionController@auditar`: candado de caché, freno de un minuto, `set_time_limit(300)`.

**3. Un seeder**, `CarteraVinculoSeeder`, último en `DatabaseSeeder`. Repetible, y si faltan las tablas **avisa y sigue** en lugar de romper todo el `db:seed`.

## El costo, dicho

- **Una lectura escribe.** Pedir una ficha puede provocar una escritura. Lo protege el índice único de `unid_hab_id`, pero es un olor de diseño: **si la base de lectura fuera una réplica, esto se rompe.**
- **La primera apertura de cada ficha es más lenta.** Después no.
- **Los botones son síncronos**, hasta 300 segundos. Si el servidor web corta antes, el navegador ve un error aunque el trabajo termine. La salida entonces es **partirlo en tandas con barra de progreso, no subir más el límite**.

## Lo que NO se hizo dinámico, a propósito

**El tablero no resuelve lo que falta al abrirse.** Muestra cobertura de *todos*: resolver ahí sería el pase completo disfrazado de pantalla, con un GET que tarda minutos.

Esconder un proceso largo detrás de un GET es peor que pedir un comando.

## Lo que no se puede arreglar con código

**Las tablas tienen que existir.** Crearlas desde la aplicación sería peor: sin registro de qué se creó, sin vuelta atrás, y exigiendo permiso de DDL en tiempo de ejecución. Es un paso de despliegue. Ver [[Despliegue]].
