---
tags: [concepto, dato]
actualizado: 2026-11-30
---

# idepro

El **número de préstamo**: la identidad de un crédito en [[SISDACA Cartera]], y el dato con el que el beneficiario consulta y paga en la página pública.

## Cómo se arma

```
idepro = C.I. + expedido
```

C.I. `12345678` + expedido `LP` → `12345678LP`.

Viene del [[SISDACA residual]], que lo hacía así:

```php
$this->idepro = $this->ci . $this->departamentos[$this->expedido];
```

En [[AEVSIE]], `SdBeneficiarioController` línea 261:

```php
$idepro = strtoupper(trim($data['idepro'] ?? '')) ?: $ci . $data['expedido'];
```

El servidor lo genera **si el formulario no lo manda**. Desde [[03 Decisiones/ADR-005 El idepro se arma solo|ADR-005]] la pantalla nunca lo manda.

## Los expedidos

`LP` La Paz · `CB` Cochabamba · `SC` Santa Cruz · `OR` Oruro · `PO` Potosí · `CH` Chuquisaca · `TJ` Tarija · `BE` Beni · `PA` Pando · `QR` Otro / QR

## Lo que hay cargado, medido

| | |
|---|---|
| Créditos con expedido `QR` | **2.433** |
| de ellos con pagos | 70,3% — la tasa **más baja** de todos |
| Valores de expedido basura (`1I`, `VS`, `UC`, `MS`…) | ~20 |
| Ideproses con sufijo `R01` | **5.580** |
| C.I. con la extensión pegada adentro | **347** (3,7%), 271 con `expedido` vacío |

**Sobre el `QR`:** me dijeron que era "para los pagos". Se midió y no: los canales de esos créditos son idénticos a los demás. El campo era libre y `QR` era la opción fácil.

**Sobre el `R01`:** es la convención para un segundo crédito o una reestructuración. Y un dato importante: en **cero** de los 5.580 casos existe el idepro base como otra fila, así que el idepro **no cambia** al reestructurarse — se crea otro.

## Reglas de las que depende otra cosa

- **`plans` se une por `idepro`. `payments` se une por `numprestamo`.** No existe `plans.numprestamo`.
- **Las cédulas se comparan por dígitos**, siempre: `regexp_replace(coalesce(ci::text,''), '\D', '', 'g')`. Comparar como texto pierde a las 347 personas con la extensión pegada.
- La unicidad la impone `Rule::unique` sobre `idepro`.

## El riesgo abierto

Dos créditos de la misma persona con el mismo expedido chocan. Hoy el operador escribe lo que quiera; la propuesta es que el sistema sugiera el siguiente sufijo libre. Ver [[Pendientes]].
