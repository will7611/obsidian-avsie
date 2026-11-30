---
tags: [decision]
fecha: 2026-11-27
estado: vigente
---

# ADR-007 — No tocar el residual ni la API de pagos

## La decisión

**El [[SISDACA residual]] es de solo lectura. La [[API de cobros]] no se modifica.**

Palabras del usuario:

> "no debemos tocar nada q no sea sisdaca"

> "la api no se modifica eso es con la app de sintesis q pagan"

## Por qué

**La API**: la gente paga por ahí. Un cambio que la rompa deja a los beneficiarios sin poder pagar, y la coordinación con Síntesis no es nuestra.

**El residual**: atiende la página pública de pago y escribe en `local_sisdaca_pruebas_3`, **la misma base que usa `car`**. Es un sistema vivo que no controlamos.

## La consecuencia más importante

**Cualquier cambio de esquema en `car` afecta a un sistema ajeno.** Por eso toda tabla nueva se agrega y **ninguna existente se altera**. Las cuatro migraciones de este trabajo solo crean tablas; la única que toca algo ya creado pone `COMMENT ON` sobre nuestra propia tabla.

Ver [[Despliegue]].

## Lo que sí se hizo: leer y reportar

Se revisó el código de los dos para entender la lógica del negocio, y de ahí salieron hallazgos que **se reportan y no se tocan**:

**Residual**
- La consulta de pago desreferencia `->saldo_credito` **antes** de verificar null, así que el mensaje "no se encontró" es código muerto. Afecta a 347 personas. **Dos líneas, esperando autorización.**
- La "firma" del QR es `sha256` mientras el XML declara `rsa-sha1`.
- Credenciales de ejemplo y claves privadas en la raíz del repositorio.

**API de cobros**
- Filtra mensajes de excepción al cliente.

**Gestor independiente**
- `middleware('auth')` comentado, con **3 rutas fuera del grupo autenticado**, una de ellas escribe teléfonos **sin auditoría**.
- Guzzle con `verify => false`, **credenciales de un Gmail personal en el código** y una IP sin esquema.

Ver [[Casos de datos reportados]].

## Dónde se resuelven entonces los problemas

**Del lado de [[AEVSIE]].** Si un dato entra mal, se impide en el alta de AEVSIE; si un cruce falla, se arregla en nuestra lógica. No se persigue el problema hacia los sistemas que no manejamos.
