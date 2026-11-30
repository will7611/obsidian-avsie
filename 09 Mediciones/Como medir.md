---
tags: [medicion]
actualizado: 2026-11-30
---

# Cómo medir

Los seis controles son **los signos vitales del proyecto**. Una medición suelta dice poco; comparar la de este mes con la del anterior es cómo se ve si mejora o se degrada.

Por eso cada corrida se guarda fechada en esta carpeta, en lugar de mirarla y cerrarla.

## Qué correr

```
php artisan cartera:control --limite=25
```

Solo lectura. Para marcar los vencidos: `--marcar`.

## El número que sirve de ancla

> [!tip] El control 3 tiene que dar 83
> = 9.413 créditos − 9.330 vinculados.
> **Si da 142, el vínculo no se guardó.** Si da otro número, algo cambió y hay que mirar qué.

Ese es el primer número que mirar siempre: dice si el vínculo está en pie.

## Cómo guardar una corrida

Nota nueva acá, nombre `AAAA-MM-DD control mensual`. Pegar la salida completa en un bloque de código, y arriba una tabla con los números que se comparan mes a mes:

| Qué | Valor |
|---|---|
| Vinculados | |
| de confianza alta | |
| En conflicto | |
| Pendientes | |
| Sin crédito | |
| Control 3 | |

**Y abajo, una línea con lo que cambió respecto del mes anterior y por qué.** Esa línea es lo único que alguien va a leer en seis meses.

## Las otras mediciones que vale repetir

```
php artisan cartera:informe-proyectos      # ocho controles de nombres, a CSV
php artisan cartera:exportar-diagnostico   # las tablas a CSV
```

> [!warning] Los CSV no van al repositorio
> Tienen datos de beneficiarios. Quedan en `storage/app/`, que está ignorado por git. **No los copies a este vault**: el vault sí va a GitHub.
> Lo que va acá son los **números**, no las filas.

## Al leer un resultado, cuatro preguntas

De [[Checklists]], porque las cuatro ya fallaron una vez:

1. **¿Lo medí o lo extrapolé de una muestra?** Si es muestra, decir el tamaño. Predije 89 en un control desde una muestra de 15; dieron 81.
2. **¿La verificación es circular?** Comparar un sistema contra una copia de sí mismo parece confirmación y no lo es.
3. **¿La consulta devolvió vacío porque no hay nada, o porque la escribí mal?** Un `grep` cuyo patrón empezaba con `-` devolvió vacío en silencio.
4. **¿El número que cambió es mejora o es que cambió la forma de contar?** El control 5 pasó de 478 a 13, pero no porque se arreglaran 465 casos: la medición anterior estaba mal.

## Lo que ya está medido

Para no volver a medirlo: [[Casos de datos reportados]] tiene todas las cifras conocidas con su contexto.
