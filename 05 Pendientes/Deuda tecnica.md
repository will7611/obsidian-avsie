---
tags: [pendiente, deuda]
actualizado: 2026-11-30
---

# Deuda técnica

Todo lo de acá está **medido, no estimado**. Salió de la auditoría del [[2026-11-27]].

## ALTO — renombrar un proyecto reescribe beneficiarios en masa

`ProyectoController@update` línea 188:

```php
->table('beneficiaries')->where('proyecto', $actual->nombre_proyecto)
->update(['proyecto' => $data['nombre_proyecto']])
```

Falla de dos maneras:

- Si el mismo nombre se usa bajo más de un `cod_proy` — y pasa — reescribe beneficiarios **de proyectos que no son ese**.
- Los beneficiarios cuyo texto difiere en un espacio o un acento **no se renombran y quedan huérfanos**.

Tiene auditoría (`beneficiarios_renombrados` queda en el historial) pero **no avisa antes**. Es código preexistente y está vivo en un botón.

Mitigación hoy: [[03 Decisiones/ADR-001 No renombrar proyectos|ADR-001]] y el aviso en los manuales de usuario.

## ALTO — la relación proyecto-beneficiario es texto libre

Es la raíz de lo anterior. `destroy` también cuenta beneficiarios por nombre, así que un proyecto cuyo texto difiere **cuenta 0 y se puede borrar**.

**La salida propuesta**, respetando que no se toca el esquema viejo: una tabla al costado — `idepro` → `cod_proy`, nombre, `gestor_cod`, confianza — llenada desde el catálogo. Mismo patrón que `aev_vinculo_credito`: nada se altera, y si se borra todo sigue como hoy.

**Pendiente de decisión.** Es lo próximo que conviene resolver.

## ALTO — "Importar desde beneficiarios" legitima los errores de tipeo

`ProyectoController@importar` inserta una fila en `projects` por cada texto distinto, **sin `cod_proy`**. Es el mecanismo por el que se registró un nombre de 101 caracteres.

Ver [[cod_proy y el par con nombre]] para la causa raíz con fecha.

## MEDIO

| Qué | Riesgo |
|---|---|
| **Una lectura escribe**: la ficha resuelve y guarda el vínculo que falta | Protegido por el índice único, pero se rompe si la base de lectura fuera una réplica |
| **Los botones son síncronos**, hasta 300 s | Si el servidor web corta antes, el navegador ve error aunque el trabajo termine. La salida es partirlo en tandas, **no subir el límite** |
| `cartera:actualizar-estados` actualiza en masa `estado` y `prppgmpag` **sin registrar en el historial**, a diferencia del resto | Tiene `--dry-run` y se autocorrige en ambos sentidos, así que el daño es limitado. Pero no queda rastro de que corrió |
| **Las dos conexiones a la misma base** (`gestion_beneficiarios` y `bn`) | Alguien cambia una y no la otra |
| **`GbCampos` no se filtra en el camino de guardado** | Misma familia que `telefono_titul`, pero al grabar |
| **La lógica del control mensual y del catálogo vive en los comandos**, no en servicios | Mientras siga ahí, cada botón nuevo es un parche |

## BAJO

`SettlementController.php` tiene **mojibake en el código**: 17 ocurrencias, **2 que ve el usuario** (`'LiquidaciÃ³n registrada.'`). Un solo archivo, se arregla en una pasada.

## Lo que falta en pruebas

Ver [[Pruebas]]. La más urgente: que `guardar()` respete `manual`, porque es una promesa que le hicimos al usuario en el manual.

## Sobre el proceso, no el código

**La vinculación se construyó antes de tener pruebas.** La regla que decide 9.330 vínculos se verificaba mirando la salida de un comando por consola; las 15 pruebas llegaron después, cuando ya estaba en uso.

Y se construyeron **cuatro pantallas sin abrir ninguna**.

El orden correcto era el inverso. Queda anotado para no repetir el atajo.
