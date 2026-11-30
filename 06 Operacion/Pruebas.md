---
tags: [operacion, pruebas]
actualizado: 2026-11-30
---

# Pruebas

```
php artisan test --filter=VinculoCascada
```

## Qué hay

**13 pruebas de SISDACA** en `tests/Feature/Sisdaca` y `tests/Unit/Sisdaca`: cuadre de planes, importe cobrable, liquidación de diferidos, escenarios de pagos antiguos, invariantes, prevención, correcciones.

**15 pruebas de la cascada**, 86 aserciones, en `tests/Unit/GestionBeneficiarios/VinculoCascadaTest.php`.

Esas 15 **no necesitan base de datos**: `decidirParaUnidad()` no consulta nada, recibe lo que cada señal ya resolvió y solo decide. **Esa separación es lo que permite probar la regla sin montar las tres bases**, y conviene no romperla.

## Los tres invariantes que fijan

Más que cada rama suelta, las pruebas fijan tres cosas que **ya se rompieron una vez**:

1. **`id_cartera` siempre gana.** Seis combinaciones de las otras dos señales, y en todas devuelve ese crédito y queda `vinculado`.
2. **Un conflicto nunca trae idepro, ni método, ni confianza.** Fue un defecto real: arrastraba el método de la primera pasada, y la ficha mostraba "en conflicto" con un método al lado — una contradicción visible solo cuando el resumen se desglosó por método.
3. **Un vinculado nunca viene a medias**: siempre idepro, confianza y método.

Más que las cédulas se comparan por dígitos, para que las 347 con la extensión pegada se sigan encontrando.

> [!tip] El criterio para escribir pruebas nuevas
> **Una prueba por invariante que ya falló**, no una por método. Las que sirvieron fueron exactamente esas.

## Qué falta, en orden

1. **`resolverParaUnidad()` y `resolverParaCredito()`** — las dos entradas con base de datos. Hoy solo está probada la decisión pura.
2. **`guardar()` respetando `manual`** — que una decisión humana no se pise. **Es una promesa que le hicimos al usuario en el manual.**
3. **El enganche en la activación** — que una activación se apruebe igual si el vínculo falla.
4. **La guardia de activación** (`CarteraGuardia`) — el control que impide dejar un crédito descuadrado, y no tiene prueba propia. Si se rompe, se rompe en silencio.
5. **La generación del idepro** — que el alta sin `idepro` grabe `ci.expedido`, y que uno repetido falle por `Rule::unique`.
6. **El catálogo** — la deducción con unanimidad, y que un nombre compartido no se fusione.
7. **El control mensual** — el control 3 debe dar 83.

## Las tres pruebas manuales del idepro

Todavía sin correr en la pantalla:

- [ ] C.I. `12345678` + expedido `LP` → el campo muestra `12345678LP`, gris, con candado. Cambiar a `CB` → pasa a `12345678CB` solo. No deja escribir.
- [ ] Con un C.I. que ya exista → sale el aviso **con el nombre** de quien tiene el número, se abre el candado.
- [ ] Guardar con un C.I. nuevo → el número grabado es exactamente C.I. + expedido.

## Lo que hay que decir con honestidad

**La vinculación se construyó antes de tener pruebas.** La regla que decide 9.330 vínculos se verificaba mirando la salida de un comando por consola, y las 15 pruebas llegaron después, cuando ya estaba en uso.

El orden correcto era el inverso. Queda anotado para que quien siga no repita el atajo.
