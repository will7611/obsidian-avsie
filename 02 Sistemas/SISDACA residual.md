---
tags: [sistema, ajeno, solo-lectura]
actualizado: 2026-11-30
---

# SISDACA residual

> [!warning] Solo lectura
> `C:\residual\sisdaca`. **No se toca, por decisión expresa.** Está acá para entenderlo, no para modificarlo. Ver [[03 Decisiones/ADR-007 No tocar el residual ni la API|ADR-007]].

El sistema anterior. Todavía atiende la **página pública de pago**, sobre `local_sisdaca_pruebas_3` — **la misma base que usa `car` en [[AEVSIE]]**.

Laravel con Livewire.

## De dónde salió la regla del idepro

De acá, en `app/Livewire/Beneficiaries/CreateBeneficiary.php:90`:

```php
$this->idepro = $this->ci . $this->departamentos[$this->expedido];
```

Con este mapa:

```php
['' => '', 'QR' => 'QR', 'LA PAZ' => 'LP', 'COCHABAMBA' => 'CB',
 'SANTA CRUZ' => 'SC', 'ORURO' => 'OR', 'POTOSI' => 'PO',
 'CHUQUISACA' => 'CH', 'TARIJA' => 'TJ', 'BENI' => 'BE', 'PANDO' => 'PA']
```

Es la regla que [[AEVSIE]] replica. Ver [[idepro]] y [[03 Decisiones/ADR-005 El idepro se arma solo|ADR-005]].

## Sobre el `QR`

Me explicaron que `QR` era "para los pagos". **Se midió y no es así:** los 2.433 créditos con `QR` tienen pagos en el 70,3% de los casos — la tasa **más baja** de todos los expedidos — y sus canales son idénticos a los demás: SINTESIS, Banco Solidario, Ecofuturo, UNICOBRO.

La explicación real es más simple: el campo era libre y `QR` era la opción fácil.

## La página pública de pago

Pide **código de préstamo y cédula**. Que el [[idepro]] se derive de la cédula significa que el beneficiario puede deducir su propio código.

## Hallazgos reportados y no corregidos

- La consulta de pago **desreferencia `->saldo_credito` antes de verificar null**, así que el mensaje "no se encontró" es código muerto. Afecta a las 347 personas con el C.I. mal cargado. **Es un arreglo de dos líneas y espera autorización.**
- La "firma" del QR es un `sha256` mientras el XML declara `rsa-sha1`.
- Credenciales de ejemplo y claves privadas en la raíz del repositorio.

Ver [[Casos de datos reportados]].
