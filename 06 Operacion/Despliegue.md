---
tags: [operacion]
actualizado: 2026-11-30
---

# Despliegue

## Lo único que hay que pedirle al administrador

```
php artisan migrate --database=gestion_beneficiarios --path=database/migrations/gestion_beneficiarios
php artisan migrate --database=car --path=database/migrations/sisdaca
php artisan db:seed --class=CarteraVinculoSeeder
```

**El tercero es opcional**: si no se corre, el sistema se llena con el uso. Ver [[03 Decisiones/ADR-004 Solo migrate y seed al servidor|ADR-004]].

## Por qué van con `--path` y `--database`

> [!warning] Esto es lo que más fácil se equivoca
> Las carpetas `database/migrations/sisdaca` y `database/migrations/gestion_beneficiarios` **no están registradas** como rutas de migración: no hay ningún `loadMigrationsFrom`. Un `php artisan migrate` a secas **no las corre, y no avisa**: simplemente no pasa nada.

Me equivoqué una vez con esto: le dije al usuario que `migrate --force` alcanzaba. No alcanza.

Cada migración declara `protected $connection`, así que el `--database` es redundante pero deja explícito adónde va.

**No se registraron esas carpetas a propósito**, aunque sería más cómodo: ya contienen migraciones viejas aplicadas con `--path --database=car`, cuyos registros quedaron en la tabla `migrations` de *esa* base. Si se registraran las rutas, Laravel no las vería como aplicadas e intentaría volver a crear tablas que ya existen.

## Verificar antes de aplicar

Siempre `--pretend` primero.

> [!tip] El criterio es el nombre de la tabla, no el verbo
> Cada sentencia tiene que nombrar `aev_vinculo_credito`, `aev_vinculo_credito_historia`, `aev_seguimiento` o `cartera_proyecto_catalogo`. Si aparece cualquier otra, no aplicar.

"Ningún ALTER TABLE debe aparecer" es un criterio **equivocado** — también me equivoqué con eso: sí aparece uno, sobre la tabla que la propia migración acaba de crear.

## Las cuatro migraciones

| Archivo | Qué hace |
|---|---|
| `2026_11_26_000001_crear_vinculo_credito` | Crea `aev_vinculo_credito` y su historia |
| `2026_11_26_000002_crear_seguimiento` | Crea `aev_seguimiento` |
| `2026_11_27_000002_cartera_proyecto_catalogo` | Crea el catálogo, en `car` |
| `2026_11_27_000003_cartera_catalogo_aviso_fusion` | Solo `COMMENT ON` sobre esa tabla |

Todas solo **crean**. **Ninguna altera una tabla existente y ninguna modifica un dato.** Al revertirse, cada una borra únicamente la suya.

Eso importa especialmente porque el [[SISDACA residual]] escribe en la misma base.

## Después de migrar

Si las tablas nacen vacías, el vínculo se rearma de tres formas: el seeder, el botón del tablero, o solo con el uso. **No hace falta elegir ninguna** — el sistema funciona en los tres casos; solo cambia cuándo se paga el trabajo.

## Para que esto no se repita

Dejar los dos comandos de migración en el despliegue, después del `git pull`, con `--force`. Y la línea del crontab que Laravel necesita para cualquier tarea programada:

```
* * * * * php /ruta/a/aevsie/artisan schedule:run
```

Hoy no hay nada programado, así que no cambia nada todavía; sin ella **no se puede programar nada**.

## Lo que no se puede arreglar con código

**Las tablas tienen que existir donde corra la aplicación.** Crearlas desde el código sería peor: sin registro de qué se creó, sin vuelta atrás, y exigiendo permiso de DDL en tiempo de ejecución.

## Estado

**El administrador todavía no corrió las migraciones en pruebas.** Hasta que lo haga, las cuatro pantallas nuevas no se pueden abrir ahí y el control 3 no se puede verificar.
