# Operaciones de la Ola 2b (insumo de `openapi.yaml` y `asyncapi.yaml`)

> **No es el contrato.** Es la propuesta que el agente de Alex lleva a `docs/api/openapi.yaml` y
> `docs/api/asyncapi.yaml` en la rama `contract/ola-2b`, con D-08 de la Ola 2b y 1 CODEOWNER
> (Principio I). Si algo de aquí contradice al contrato publicado, gana el contrato.

Todas requieren `Authorization: Bearer` (`401` sin sesión), responden errores con el envelope ADR-003
y las listas son array plano (ADR-002). Prefijo común: `/api/v1/checkin/events/{eventId}`. Fixtures en
`docs/api/fixtures/checkin/`. Límites de tasa por usuario en CONVENTIONS §9 (FR-030a).

## REST

| # | operationId | Método y ruta (tras el prefijo) | Quién | Éxito | Errores |
|---|-------------|----------------------------------|-------|-------|---------|
| 1 | `issueTicket` | `POST /ticket` | Invitado aceptado | `201` `Ticket` (`200` si ya existía, misma entrada) | 400, 401, 403 (no aceptado), 404, 429 |
| 2 | `getMyTicket` | `GET /ticket` | Invitado | `200` `Ticket` | 401, 404 (sin entrada) |
| 3 | `rebindTicket` | `PUT /ticket/key` | Invitado | `200` `Ticket` | 400, 401 (`REAUTH_REQUIRED`: la sesión tiene más de 5 min), 403 (límite de 3), 409 (ya usada), 429 |
| 4 | `validateCheckIn` | `POST /validations` | Organizador o personal | `200` `ValidationResult` | 400, 401, 403, 404, 429 |
| 5 | `addGateStaff` | `PUT /staff/{userId}` | Organizador | `204` (idempotente) | 401, 403, 404, 409 (más de 20) |
| 6 | `removeGateStaff` | `DELETE /staff/{userId}` | Organizador | `204` (idempotente) | 401, 403, 404 |
| 7 | `listGateStaff` | `GET /staff` | Organizador | `200` `UserSummary[]` | 401, 403, 404 |
| 8 | `getGateSettings` | `GET /gate-settings` | Organizador o personal | `200` `GateSettings` | 401, 403, 404 |
| 9 | `updateGateSettings` | `PATCH /gate-settings` (merge-patch) | Organizador | `200` `GateSettings` | 400, 401, 403, 404, 409 (evento finalizado) |
| 10 | `confirmGateClosure` | `POST /scanners/{scannerId}/closure` | Personal u organizador | `204` | 401, 403, 404, 409 (aún no es la hora) |
| 11 | `finishEventCheckIn` | `POST /finish` | Organizador | `204` (idempotente) | 401, 403, 404 |
| 12 | `getCheckInStats` | `GET /stats` | Organizador o personal | `200` `CheckInStats` | 401, 403, 404 |
| 13 | `listRecentCheckIns` | `GET /check-ins?page=&size=` | Organizador o personal | `200` `CheckInEntry[]` | 400, 401, 403, 404 |
| 14 | `searchPendingGuests` | `GET /pending-guests?query=` | Organizador o personal | `200` `UserSummary[]` (máx. 10) | 400, 401, 403, 404, 429 |
| 15 | `manualCheckIn` | `POST /manual-check-ins` | Organizador o personal | `200` `ValidationResult` | 400, 401, 403, 404, 429 |
| 16 | `getCheckInReport` | `GET /report?method=&outcome=&page=&size=` | Organizador | `200` `CheckInEntry[]` | 400, 401, 403, 404 |
| 17 | `getGateList` (P2) | `GET /gate-list?since=` | Organizador o personal | `200` `GateList` | 400, 401, 403, 404 |
| 18 | `syncOfflineCheckIns` (P2) | `POST /offline-check-ins` | Organizador o personal | `200` `OfflineSyncResult` | 400, 401, 403, 404, 429 |

**Se retiran del código** (nunca estuvieron en el contrato): las 7 rutas actuales de
`/api/v1/checkin/**` y, en `event-service`, `POST /events/{id}/check-in` y `GET /events/{id}/qr-code`.

## Cuerpos y schemas (borrador)

```yaml
IssueTicketRequest:   { publicKey: string (base64url, P-256 sin comprimir), keyAlgorithm: [ES256], hardwareBacked: boolean }
RebindTicketRequest:  { publicKey, keyAlgorithm, hardwareBacked }   # exige un access token emitido hace menos de 5 min (R17)
Ticket:
  ticketId, eventId, status: [ACTIVE, USED, REVOKED], keyVersion: integer, hardwareBacked: boolean,
  moves: integer (0-3), checkedInAt: date-time|null, serverTime: date-time, windowSeconds: 15,
  maxEndAt: date-time            # para el borrado en el teléfono (FR-018a)
ValidateRequest:      { code: string (VT1.…), scannerId: uuid }
ManualCheckInRequest: { userId: string, email: string, scannerId: uuid }
ValidationResult:
  result: [ADMITTED, ALREADY_USED, EXPIRED_CODE, INVALID_CODE, REVOKED, WRONG_EVENT,
           GATES_NOT_OPEN, GATES_CLOSED, EVENT_CANCELLED, EMAIL_MISMATCH, MANUAL_LOCKED]
  ticketId: string|null, displayName: string|null, username: string|null, avatar: string|null,
  unprotectedDevice: boolean, firstCheckInAt: date-time|null, gatesOpenAt: date-time|null,
  serverTime: date-time
GateSettings:
  opensMinutesBefore: integer, opensAt: date-time, closesAt: date-time|null,
  closurePolicy: [ON_CONFIRM, AUTOMATIC], maxDurationMinutes: integer|null, maxEndAt: date-time,
  closedScanners: [{ scannerId, staffUserId, confirmedAt }], finishedAt: date-time|null
CheckInStats:         { issued: integer, checkedIn: integer, pending: integer, accepted: integer }
CheckInEntry:
  ticketId, displayName|null, username, method: [QR_ONLINE, QR_OFFLINE, MANUAL],
  outcome: [ADMITTED, DUPLICATE, ADMITTED_REVOKED, REJECTED_NO_PROOF, REJECTED_STAFF_REMOVED],
  scannedAt: date-time, registeredByUsername: string
GateList:
  entries: [{ ticketId, keyVersion, publicKey|null, status, displayName|null, username, unprotectedDevice }],
  settings: GateSettings, cursor: string, serverTime: date-time
OfflineSyncRequest:   { items: [{ clientScanId: uuid, scannerId, scannedAt, code }] }   # máx. 200
OfflineSyncResult:    { items: [{ clientScanId, outcome }] }
```

Ninguna respuesta lleva correo, teléfono ni ubicación (SC-008). El correo del ingreso manual va solo en
el cuerpo de la petición y nunca se registra (FR-029).

## Frames nuevos en `/ws/checkin/{eventId}` (`asyncapi.yaml`)

Además de `CHECK_IN` y `STATS_UPDATE` (T-C05):

| type | data | A quién |
|------|------|---------|
| `GATE_SETTINGS_UPDATED` | `GateSettings` | Organizador y personal |
| `SCANNER_CLOSED` | `{scannerId, staffUserId, confirmedAt}` | Organizador y personal |
| `GATES_REOPENED` | `{closesAt}` | Organizador y personal |
| `EVENT_FINISHED` | `{finishedAt}` | Organizador y personal (borrar la lista, FR-027) |
| `STAFF_REMOVED` | `{userId}` | Solo esa persona (borrar su lista, FR-020a) |
| `TICKET_REVOKED` | `{ticketId, keyVersion}` | Organizador y personal (actualizar la lista) |

## Operaciones internas (no van al gateway ni a `openapi.yaml`; se registran en el inventario como `INTERNO`)

| Servicio | Ruta | Uso |
|----------|------|-----|
| `event-service` | `GET /internal/v1/events/{eventId}/my-access` (ampliada: `status`, `startDate`, `endDate`) | Emitir la entrada y refrescar fechas (R6) |
| `auth-service` | `POST /internal/v1/users/{userId}/email-match` → `{match}` | Ingreso manual (R8) |
| `auth-service` | `POST /internal/v1/users/{userId}/notifications/ticket-moved` | Correo al mover la entrada (R7) |
| Kafka | `event-events`: `RSVP_CHANGED`, `EVENT_CANCELLED`, `EVENT_UPDATED` (con T-B36) | Anulación automática (R6) |
