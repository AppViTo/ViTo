# Data Model: Ola 2b — check-in con QR dinámico

Fase 1 de [plan.md](./plan.md). Todo vive en la base de `checkin-service` (`vito_checkin`), salvo lo
indicado. Fechas en UTC (`Instant`); en la API, ISO-8601 con `Z` (CONVENTIONS §6).

## Colecciones de `checkin-service`

### `tickets` (Entrada)

| Campo | Tipo | Regla |
|-------|------|-------|
| `_id` | ObjectId | Identificador de la entrada (12 bytes, va en el QR, R1) |
| `eventId` | string | Obligatorio |
| `userId` | string | Obligatorio |
| `status` | enum | `ACTIVE`, `USED`, `REVOKED` |
| `publicKey` | string \| null | P-256 sin comprimir, base64url. `null` en ingresos manuales sin entrada y tras el fin del evento (FR-028a) |
| `keyVersion` | int | Empieza en 1; sube al mover la entrada (FR-019) |
| `hardwareBacked` | bool | FR-003a; `false` = "dispositivo sin protección" |
| `moves` | int | 0–3 (FR-019) |
| `issuedAt` | Instant | |
| `checkedInAt`, `checkedInBy`, `checkedInScannerId` | Instant, string, string | Al usarse |
| `checkInMethod` | enum \| null | `QR_ONLINE`, `QR_OFFLINE`, `MANUAL` |
| `revokedAt`, `revokedReason` | Instant, enum | `RSVP_CHANGED`, `EVENT_CANCELLED` |
| `expireAt` | Instant \| null | Fin del evento + 90 días (TTL, FR-028a) |
| `updatedAt` | Instant | Cursor de la lista blanca (R12) |

Índices: único `{eventId, userId}` (una entrada por persona y evento, FR-002; la que se anula se
reactiva con llave nueva, US4 escenario 5); `{eventId, updatedAt}` (lista incremental); TTL `{expireAt}`.

Transiciones: `ACTIVE → USED` (validación atómica, R5); `ACTIVE → REVOKED` (RSVP o cancelación);
`REVOKED → ACTIVE` (vuelve a aceptar: llave nueva, `keyVersion` + 1). `USED` es final. No se puede
mover una entrada `USED` (FR-019).

### `check_in_records` (Ingreso)

Historial y reporte (FR-022a). Una fila por intento admitido o conflictivo.

| Campo | Tipo | Regla |
|-------|------|-------|
| `eventId`, `ticketId`, `userId` | string | |
| `method` | enum | `QR_ONLINE`, `QR_OFFLINE`, `MANUAL` |
| `scannedAt` | Instant | Hora real de la puerta (sin conexión: la del escáner corregida) |
| `registeredBy`, `scannerId` | string | Persona de puerta y escáner |
| `outcome` | enum | `ADMITTED`, `DUPLICATE` (P2), `ADMITTED_REVOKED` (FR-026b), `REJECTED_NO_PROOF` (FR-026a), `REJECTED_STAFF_REMOVED` (FR-020a) |
| `clientScanId` | string \| null | Idempotencia de la sincronización (R12) |
| `expireAt` | Instant | Fin del evento + 90 días (TTL) |

Índices: `{eventId, scannedAt: -1}` (últimos en entrar, reporte); único `{clientScanId}` (parcial,
solo si existe); TTL `{expireAt}`.

### `event_snapshots` (copia del evento)

`_id` = `eventId`; `organizerId`, `status` (`PUBLISHED`, `CANCELLED`, …), `startDate`, `endDate`,
`updatedAt`. Se llena al emitir la primera entrada o al configurar las puertas (`my-access`, R6) y se
actualiza con `event-events`.

### `accepted_guests` (copia de aceptados)

`{eventId, userId}` único; `username`, `displayName`, `avatar` (de `getUsersByIds`, R9); `status`
(`ACCEPTED` o retirado). Alimenta la búsqueda del ingreso manual (FR-021c) y las pendientes (FR-022).
Se borra al cumplirse la retención (FR-028a).

### `gate_settings` (Ajustes de puertas)

| Campo | Tipo | Regla |
|-------|------|-------|
| `_id` | string | `eventId` |
| `opensMinutesBefore` | int | 0–1440, múltiplo de 15; por defecto 180 (FR-021a) |
| `closesAt` | Instant \| null | No puede pasar de `maxEndAt` (FR-021f) |
| `closurePolicy` | enum | `ON_CONFIRM` (por defecto) o `AUTOMATIC` |
| `maxDurationMinutes` | int \| null | 60–10080 (1 h a 7 días); si es `null`, vale el fin del evento o inicio + 24 h (FR-021g) |
| `closedScanners` | array | `{scannerId, staffUserId, confirmedAt}` (FR-021f) |
| `finishedAt` | Instant \| null | Al finalizar (FR-021e); irreversible |
| `updatedAt` | Instant | |

Valores derivados (no se guardan): `opensAt = startDate − opensMinutesBefore`;
`maxEndAt = startDate + duración máxima`; "puertas abiertas para un escáner" = `opensAt ≤ ahora` y no
finalizado y `ahora < maxEndAt` y (sin `closesAt`, o `ahora < closesAt`, o política `ON_CONFIRM` y ese
escáner aún no confirmó).

### `gate_staff` (Personal de puerta)

`{eventId, userId}` único; `addedAt`, `removedAt` (para FR-020a: rechazar ingresos sin conexión
posteriores). Máximo 20 activos por evento.

## Fuera de la base

- **Redis** (`checkin-service`): contadores con expiración de FR-021h y del límite de 3 fallos por
  invitado (`manual:fail:{eventId}:{userId}`, `manual:fail:staff:{userId}`,
  `manual:search:staff:{userId}`).
- **Teléfono del invitado** (almacenamiento seguro): entrada (`ticketId`, `eventId`, `keyVersion`,
  desfase de reloj, `maxEndAt`) y la llave privada en el Keystore o el Keychain (R2).
- **Teléfono del escáner** (almacenamiento seguro, P2): `scannerId`, lista blanca, cursor, ajustes de
  puertas, ingresos pendientes y desfase de reloj. Se borra según FR-027.

## Cambios en otros servicios

- **`event-service`:** `EventAccess` (`my-access`) suma `status`, `startDate` y `endDate` (R6). Con T-B36,
  `event-events` pasa a sobre versionado con outbox. Se retiran `POST /events/{id}/check-in` y
  `GET /events/{id}/qr-code` (FR-031).
- **`auth-service`:** operaciones internas `email-match` (R8) y `notifications/ticket-moved` (R7), y el
  puerto de correo.
