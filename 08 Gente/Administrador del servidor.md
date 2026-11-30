---
tags: [gente, bloqueante]
actualizado: 2026-11-30
---

# Administrador del servidor

**Nombre: (confirmar)**

Quien maneja el servidor de pruebas. **No es quien usa el sistema**, y esa distinción es la que define cómo trabajamos con él: ver [[03 Decisiones/ADR-004 Solo migrate y seed al servidor|ADR-004]].

> [!warning] Es el cuello de botella actual
> Nada de esta versión se probó en el entorno de pruebas porque las migraciones no corrieron.

## Lo que pasó

Corrió `cartera:catalogo-proyectos` y `cartera:control` en el contenedor y los dos reventaron:

```
SQLSTATE[42P01]: Undefined table: 7
ERROR: relation "aev_vinculo_credito" does not exist
```

No era un error suyo: **faltaban las migraciones** en ese entorno. Y el mensaje era malo — decía *relation does not exist* en lugar de "falta correr una migración". Eso se corrigió: ahora `GbTablas` le dice el comando exacto.

## Lo que hay que pedirle, y nada más

```
php artisan migrate --database=gestion_beneficiarios --path=database/migrations/gestion_beneficiarios --pretend
php artisan migrate --database=car --path=database/migrations/sisdaca --pretend
```

**Primero los `--pretend`**, y pedirle la salida antes de aplicar. Después los mismos sin `--pretend`.

El detalle que se equivoca fácil: **van con `--path` Y `--database`**. Un `php artisan migrate` a secas **no corre nuestras carpetas y no avisa**. Me equivoqué una vez y le iba a mandar el comando mal.

Todo el detalle en [[Despliegue]].

## Lo que le hace la vida fácil

Decirle, en el mismo mensaje, que esas migraciones **solo crean tablas nuevas**: no alteran ninguna existente y no modifican ningún dato, y que puede verificarlo con `--pretend`. Es lo que va a querer saber antes de tocar una base con datos sensibles.

## Pendiente con él

- [ ] Que corra los dos `--pretend` y mande la salida
- [ ] Que aplique las migraciones
- [ ] **Preguntarle: ¿hay un proceso `queue:work` corriendo?** La respuesta cambia el diseño de cualquier proceso largo. Es una pregunta de una línea
- [ ] Pedirle la línea del crontab: `* * * * * php /ruta/artisan schedule:run`
- [ ] Pedirle que deje los dos `migrate --force` en el despliegue, después del `git pull`

## Lo que NO hay que pedirle nunca más

Comandos nuestros. Ni `cartera:vincular`, ni el catálogo, ni el control. Todo eso se resuelve solo, por botón o con el seeder. Si alguna vez hace falta pedirle un comando que no sea `migrate` o `seed`, **es señal de que algo está mal diseñado de nuestro lado**.
