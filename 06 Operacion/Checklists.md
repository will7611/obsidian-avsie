---
tags: [operacion, checklist]
actualizado: 2026-11-30
---

# Checklists

Para copiar y pegar en la nota del día. **Cada ítem está acá porque alguna vez se olvidó**, no porque suene prolijo.

## Antes de commitear

```markdown
- [ ] `php artisan test` pasa
- [ ] `php -l` en los archivos PHP tocados
- [ ] `git status` — ¿entró algún archivo de datos? (csv, dump, sql, xlsx, .env)
- [ ] ¿Todo lo que entra es de SISDACA o del Gestor? Nada de otros subsistemas
- [ ] Los archivos compartidos (`routes/web.php`, el router) ¿solo AGREGAN?
- [ ] ¿El mensaje dice qué escribe y qué NO toca?
- [ ] `./vendor/bin/pint --dirty`
```

Los dos del medio existen porque en el repo hay un dump de 61 MB y un CSV con datos de beneficiarios. Los ignora el `.gitignore`, pero `inconsistencias.csv` estuvo protegido **solo por una regla local** que nadie más tiene.

## Antes de pedirle algo al administrador del servidor

```markdown
- [ ] ¿Es `migrate` o `seed`? Si no, no se le pide: va por botón o solo
- [ ] Los comandos llevan `--path` Y `--database` (un `migrate` solo NO corre nuestras carpetas)
- [ ] Mandarle primero el `--pretend` y pedirle la salida ANTES de aplicar
- [ ] En la salida: ¿cada sentencia nombra una de nuestras cuatro tablas?
- [ ] Decirle que solo CREA tablas y no modifica datos — es lo que va a querer saber
- [ ] Si las tablas nacen vacías, avisarle que `cartera:vincular` va antes del catálogo
```

## Cuando entra un reporte de prueba

```markdown
- [ ] Nota nueva con la plantilla [[Reporte de incidencia]]
- [ ] ¿Tiene pantalla, dato, mensaje completo y hora? Si falta algo, pedirlo YA
- [ ] Clasificarlo: instalación / permisos / dato viejo / programa / mensaje confuso
- [ ] Si es dato viejo, buscarlo en [[Casos de datos reportados]] antes de investigar
- [ ] Si es «un número que no cierra», es prioridad: preguntar de dónde lo sabe el usuario
```

## Antes de afirmar algo con un número

```markdown
- [ ] ¿Lo medí o lo estoy extrapolando de una muestra?
- [ ] Si es de una muestra, decir el tamaño de la muestra
- [ ] ¿La verificación es circular? (comparar un sistema contra una copia de sí mismo)
- [ ] ¿La consulta devolvió vacío porque no hay nada, o porque la escribí mal?
```

El último salvó la auditoría: un `grep` cuyo patrón empezaba con `-` devolvió vacío en silencio y casi informé «ningún comando escribe en tablas heredadas», que era falso.

El tercero es el que más cuesta ver: el cruce por cédula entre los dos sistemas parecía una confirmación y no lo era, porque la sincronización vieja había escrito datos del Gestor dentro de SISDACA.

## Antes de tocar un archivo de producción

```markdown
- [ ] ¿La línea que estoy leyendo está comentada? Mirar el contexto, no el `grep`
- [ ] ¿Ya existe esta lógica en otro lado? Revisar el controlador antes de escribir
- [ ] ¿Hay prueba de lo que voy a cambiar? Si no, escribirla primero
- [ ] Verificar en disco después de editar, no confiar en que el script escribió
```

El segundo pasó tres veces en un día: el idepro ya se generaba en el servidor, y casi lo implementé de nuevo.
