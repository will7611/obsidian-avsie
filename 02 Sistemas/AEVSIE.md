---
tags: [sistema, nuestro]
actualizado: 2026-11-30
---

# AEVSIE

Nuestro sistema. Laravel 11 (PHP 8.2+), Vue 3 con `<script setup>`, Vuetify 3, Vite, pnpm. PostgreSQL.

Dentro viven [[SISDACA Cartera]] y [[Gestor de Beneficiarios]] como módulos, no como aplicaciones aparte: un solo usuario para todo.

## Las cuatro conexiones

| Conexión | Base | Para qué |
|---|---|---|
| `pgsql` | AEVSIE | Usuarios, permisos, menús |
| `car` | `local_sisdaca_pruebas_3` | Toda la cartera |
| `gestion_beneficiarios` | `bd_beneficiarios` | El Gestor |
| `bn` | `bd_beneficiarios` | **La misma base física que la anterior** |

Las dos últimas apuntando al mismo lugar es deuda conocida. **Para código nuevo, siempre `GbAcceso::CONEXION`.** Ver [[Deuda tecnica]].

## El mapa

```
GESTOR independiente ──HTTP por C.I.──> API de cobros ──> BD de SISDACA
                                              ^                 ^
                                     app de Sintesis            |
                                                                |
SISDACA residual ───── pagina publica de pago ──────────────────┤
                                                                |
AEVSIE ──── lee las dos bases directo ─────────────────────────┘
```

Lo importante: **AEVSIE y el [[SISDACA residual]] escriben en la misma base.** Un cambio de esquema en `car` afecta a un sistema que no controlamos. Por eso las tablas se agregan y nunca se altera una existente.

## Lo que depende de Postgres

Índices únicos parciales, `COMMENT ON`, `MODE() WITHIN GROUP`, `OVERRIDING SYSTEM VALUE`. No es portable a otro motor sin trabajo.

## El entorno

`QUEUE_CONNECTION=database` y la tabla de trabajos existe, **pero una cola de base de datos no corre sola**: necesita un `queue:work` vivo. Y no hay ningún planificador configurado: `routes/console.php` solo tiene el ejemplo de Laravel.

Ver [[Despliegue]].

## Un detalle de seguridad que no se puede olvidar

El método `middleware()` estático **solo corre si la clase implementa `HasMiddleware`**. Si alguien agrega un controlador con ese método y se olvida la interfaz, se ignora en silencio y la ruta queda sin protección.

Hoy los 26 controladores la implementan — se verificó — pero es el error exacto a buscar en una revisión.
