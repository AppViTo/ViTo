# Inventario de endpoints — código vs contrato

> Generado del código el 2026-10-16 (rama `docs/constitution-v1`, commit `1e80ac4`).
> **100 operaciones de negocio**: 87 Java + 13 FastAPI (sin contar `/health`, `/actuator/*`
> ni `/fallback/*`). En `openapi.yaml`: **45** tras la Ola 2a (una de ellas, `GET /events`, no existe en el código). Total de filas: 108.
>
> La columna **Decisión propuesta** NO es vinculante hasta que los leads la aprueben por
> ola (D-08 en `decisions-pending.md`). Mientras tanto, según la constitución (Principio I),
> todo lo que no está en el contrato se considera **no publicado**.
> **✅ OLA 3 APROBADA (D-08) el 2026-10-24 por AlexVilla y Bernardo.** Los endpoints de mosaico
> de la Ola 3 pasan a ser oficiales para el contrato (T-C07).
> **✅ OLA 1 APROBADA (D-08) el 2026-11-01 por AlexVilla y Bernardo (PR #245)**, con el alcance de
> `specs/003-ola-1-eventos-invitaciones`: las operaciones de la Ola 1 más los enlaces de
> invitación y `scope=invited` (RFC #204); `PUT /events/{eventId}` pasa a `PATCH` y
> `invitations/respond` se fusiona en `/rsvp`. `searchUsers` sigue en la Ola 2. La rama
> `contract/ola-1` (T-C10) aplica estos cambios en la tabla.
> **✅ OLA 2a APROBADA (D-08) el 2026-11-10 por AlexVilla y Bernardo (PR #283)**, con el alcance de
> `specs/004-ola-2a-social-busqueda`: la parte social (follow, unfollow, perfil con
> `isFollowing`, seguidores y seguidos), `searchUsers` en `auth-service` (RFC #277) y
> `getUsersByIds`. El check-in/QR queda para la Ola 2b. La rama `contract/ola-2a` (T-C11) aplica
> estos cambios en la tabla: 7 operaciones `CONTRATO (Ola 2a)`, `/social/search` a `RETIRAR` y
> `/social/is-following` fusionada en el perfil.
> **✅ OLA 2b APROBADA (D-08) el 2026-12-11 por AlexVilla y Bernardo (PR de la spec 005)**, con el
> alcance de `specs/005-ola-2b-checkin-qr`: 18 operaciones de check-in con QR dinámico bajo
> `/api/v1/checkin/events/{eventId}`, 3 operaciones `INTERNO` (`my-access` ampliado, `email-match`
> y `notifications/ticket-moved`) y las 9 rutas actuales de check-in y QR a `RETIRAR`. La rama
> `contract/ola-2b` (T-C12) aplica estos cambios en la tabla.

## Leyenda

| Decisión | Significado |
|----------|-------------|
| `CONTRATO` | Ya está en `openapi.yaml`. Falta fixture/mock (Ola 0). |
| `PUBLICAR` | Entra al contrato en la ola indicada, tal cual o con ajustes a CONVENTIONS. |
| `FUSIONAR→x` | Se retira y su función la cubre `x` (ver ADR-016 / ADR-014). |
| `INTERNO` | Lo usa otro servicio o un consumidor Kafka; **no** se enruta en el gateway ni entra a `openapi.yaml`. |
| `DIFERIR` | Fuera del MVP. Se retira del gateway de producción; el frontend oculta la UI. |

Columna **Front**: ✔ = el código Flutter ya lo llama (`lib/**/datasources`, `repositories`).

## Auth — `auth-service` (:8081)

| Método | Ruta | Contrato | Front | Decisión propuesta | Ola |
|--------|------|:-------:|:-----:|--------------------|:---:|
| POST | `/api/v1/auth/register` | ✔ | ✔ | `CONTRATO` | 0 |
| POST | `/api/v1/auth/login` | ✔ | ✔ | `CONTRATO` | 0 |
| POST | `/api/v1/auth/refresh` | ✔ | ✔ | `CONTRATO` | 0 |
| POST | `/api/v1/auth/logout` | ✔ | ✔ | `CONTRATO` | 0 |
| GET | `/api/v1/auth/me` | ✔ | ✔ | `CONTRATO (Ola 1)` (auto-login) | 1 |
| GET | `/api/v1/auth/validate` | | | `INTERNO` (el gateway valida el JWT localmente) | — |
| GET | `/api/v1/users/search` | ✔ | | `CONTRATO (Ola 2a)` (`searchUsers`, RFC #277; reemplaza `/social/search`; sin correo ni privados; 1/s por usuario) | 2a |
| GET | `/api/v1/users` | ✔ | | `CONTRATO (Ola 2a)` (`getUsersByIds`, `?ids=` de 1 a 50; lo usa `social-service`) | 2a |

## Events — `event-service` (:8083)

| Método | Ruta | Contrato | Front | Decisión propuesta | Ola |
|--------|------|:-------:|:-----:|--------------------|:---:|
| POST | `/api/v1/events` | ✔ | ✔ | `CONTRATO` | 0 |
| GET | `/api/v1/events` | ✔ | ✔ | `CONTRATO` — **no implementado en backend** (O-26, D-03) | 0 |
| GET | `/api/v1/events/{eventId}` | ✔ | ✔ | `CONTRATO` | 0 |
| PATCH | `/api/v1/events/{eventId}` | ✔ | | `CONTRATO (Ola 1)` (solo organizador; `application/merge-patch+json`) | 1 |
| DELETE | `/api/v1/events/{eventId}` | ✔ | ✔ | `CONTRATO (Ola 1)` (solo organizador; pasa a `CANCELLED`) | 1 |
| GET | `/api/v1/events/my-events` | | | `FUSIONAR→GET /events?scope=mine` (D-03) | 0 |
| GET | `/api/v1/events/upcoming` | | ✔ | `FUSIONAR→GET /events?scope=upcoming` (D-03) | 0 |
| POST | `/api/v1/events/{eventId}/rsvp` | ✔ | ✔ | `CONTRATO (Ola 1)` (ACCEPTED/DECLINED/MAYBE/WAITLISTED, cupo atómico) | 1 |
| GET | `/api/v1/events/{eventId}/attendees` | ✔ | ✔ | `CONTRATO (Ola 1)` (solo organizador, paginado) | 1 |
| POST | `/api/v1/events/{eventId}/invitations` | ✔ | ✔ | `CONTRATO (Ola 1)` (solo organizador) | 1 |
| GET | `/api/v1/events/{eventId}/invitations` | ✔ | ✔ | `CONTRATO (Ola 1)` (solo organizador, paginado) | 1 |
| POST | `/api/v1/events/{eventId}/invitations/respond` | | ✔ | `FUSIONAR→/rsvp` (D-01, ADR-016) | 1 |
| POST | `/api/v1/events/{eventId}/invite-links` | ✔ | | `CONTRATO (Ola 1)` (solo organizador) | 1 |
| GET | `/api/v1/events/{eventId}/invite-links` | ✔ | | `CONTRATO (Ola 1)` (solo organizador, paginado) | 1 |
| DELETE | `/api/v1/events/{eventId}/invite-links/{linkId}` | ✔ | | `CONTRATO (Ola 1)` (solo organizador, idempotente) | 1 |
| GET | `/api/v1/invite-links/{token}` | ✔ | | `CONTRATO (Ola 1)` (**público**, sin dirección exacta) | 1 |
| POST | `/api/v1/invite-links/{token}/accept` | ✔ | | `CONTRATO (Ola 1)` (idempotente) | 1 |
| POST | `/api/v1/events/{eventId}/check-in` | | ✔ | `FUSIONAR→/checkin/validate` (ADR-016) | 2 |
| GET | `/api/v1/events/{eventId}/qr-code` | | ✔ | `FUSIONAR→/checkin/ticket` (ADR-016) | 2 |
| GET | `/internal/v1/events/{eventId}/my-access` | | | `INTERNO` (T-B33: organizador y RSVP de quien llama, para el acceso de `media-service`; con el Bearer reenviado) | 3 |

## Check-in / QR — `checkin-service` (:8084)

| Método | Ruta | Contrato | Front | Decisión propuesta | Ola |
|--------|------|:-------:|:-----:|--------------------|:---:|
| POST | `/api/v1/checkin/ticket` | | ✔ | `PUBLICAR` (emite QR JWT RSA, ver O-07) | 2 |
| POST | `/api/v1/checkin/validate` | | ✔ | `PUBLICAR` (solo staff; < 200 ms p99) | 2 |
| GET | `/api/v1/checkin/ticket/{ticketId}` | | ✔ | `PUBLICAR` | 2 |
| GET | `/api/v1/checkin/event/{eventId}/tickets` | | ✔ | `PUBLICAR` (organizador, paginado) | 2 |
| GET | `/api/v1/checkin/event/{eventId}/recent` | | ✔ | `PUBLICAR` | 2 |
| GET | `/api/v1/checkin/event/{eventId}/stats` | | ✔ | `PUBLICAR` | 2 |
| DELETE | `/api/v1/checkin/ticket/{ticketId}` | | ✔ | `PUBLICAR` (revocar) | 2 |

## Social — `social-service` (:8082)

| Método | Ruta | Contrato | Front | Decisión propuesta | Ola |
|--------|------|:-------:|:-----:|--------------------|:---:|
| POST | `/api/v1/social/follow/{userId}` | ✔ | ✔ | `CONTRATO (Ola 2a)` (`followUser`, idempotente, `204`) | 2a |
| DELETE | `/api/v1/social/follow/{userId}` | ✔ | ✔ | `CONTRATO (Ola 2a)` (`unfollowUser`, idempotente, `204`) | 2a |
| GET | `/api/v1/social/profile/{userId}` | ✔ | ✔ | `CONTRATO (Ola 2a)` (`getSocialProfile`, con `isFollowing` e `isFollowedBy`) | 2a |
| GET | `/api/v1/social/followers/{userId}` | ✔ | ✔ | `CONTRATO (Ola 2a)` (`listFollowers`, paginado, `size` ≤ 50) | 2a |
| GET | `/api/v1/social/following/{userId}` | ✔ | ✔ | `CONTRATO (Ola 2a)` (`listFollowing`, paginado, `size` ≤ 50) | 2a |
| GET | `/api/v1/social/search` | | ✔ | `RETIRADA` (T033: la reemplaza `searchUsers` de `auth-service`, ADR-016) | 2a |
| GET | `/api/v1/social/is-following/{userId}` | | ✔ | `FUSIONADA en profile.isFollowing` (se retira en T-B39) | 2a |

## Media — `media-service` (:8089)

| Método | Ruta | Contrato | Front | Decisión propuesta | Ola |
|--------|------|:-------:|:-----:|--------------------|:---:|
| POST | `/api/v1/media/upload` | ✔ | ✔ | `CONTRATO` | 0 |
| GET | `/api/v1/media/{mediaId}` | ✔ | | `CONTRATO` | 0 |
| GET | `/api/v1/media/event/{eventId}` | | | `PUBLICAR` (paginado) | 3 |
| GET | `/api/v1/media/user` | | | `DIFERIR` | — |
| PUT | `/api/v1/media/{mediaId}` | | | `DIFERIR` | — |
| DELETE | `/api/v1/media/{mediaId}` | | | `PUBLICAR` (dueño/organizador) | 3 |
| GET | `/api/v1/media/{mediaId}/presigned-url` | | | `PUBLICAR` (Principio IX) | 3 |
| POST | `/api/v1/media/{mediaId}/process` | | | `INTERNO` (transcode vía Kafka) | — |

## Mosaico — `mosaic-service` (:8085)

| Método | Ruta | Contrato | Front | Decisión propuesta | Ola |
|--------|------|:-------:|:-----:|--------------------|:---:|
| POST | `/api/v1/mosaic/post` | ✔ | ✔ | `PUBLICAR` (con `mediaId`) | 3 |
| POST | `/api/v1/mosaic/photo` | | ✔ | `FUSIONAR→/media/upload + /mosaic/post` (ADR-016) | 3 |
| POST | `/api/v1/mosaic/checkin` | | ✔ | `INTERNO` (consumidor de `checkin-events`, ADR-016) | — |
| GET | `/api/v1/mosaic/feed/{eventId}` | ✔ | ✔ | `PUBLICAR` (paginado) | 3 |
| GET | `/api/v1/mosaic/grid/{eventId}` | ✔ | ✔ | `PUBLICAR` | 3 |
| POST | `/api/v1/mosaic/grid/{eventId}/initialize` | ✔ | ✔ | `PUBLICAR` (solo organizador) | 3 |
| GET | `/api/v1/mosaic/item/{itemId}` | ✔ | ✔ | `PUBLICAR` | 3 |
| POST | `/api/v1/mosaic/item/{itemId}/like` | ✔ | ✔ | `PUBLICAR` | 3 |
| DELETE | `/api/v1/mosaic/item/{itemId}/like` | ✔ | ✔ | `PUBLICAR` | 3 |
| DELETE | `/api/v1/mosaic/item/{itemId}` | ✔ | | `PUBLICAR` (moderación del organizador, excepción A3; #182) | 3 |

## Streaming — `streaming-service` (:8086)

| Método | Ruta | Contrato | Front | Decisión propuesta | Ola |
|--------|------|:-------:|:-----:|--------------------|:---:|
| POST | `/api/v1/streaming` | | ✔ | `PUBLICAR` (solo organizador) | 4 |
| POST | `/api/v1/streaming/{streamId}/start` | | ✔ | `PUBLICAR` | 4 |
| POST | `/api/v1/streaming/{streamId}/stop` | | ✔ | `PUBLICAR` | 4 |
| GET | `/api/v1/streaming/{streamId}` | | ✔ | `PUBLICAR` | 4 |
| GET | `/api/v1/streaming/{streamId}/info` | | ✔ | `FUSIONAR→GET /streaming/{streamId}` (ADR-016) | 4 |
| GET | `/api/v1/streaming/event/{eventId}` | | ✔ | `PUBLICAR` | 4 |
| GET | `/api/v1/streaming/live` | | ✔ | `PUBLICAR` (paginado) | 4 |
| POST | `/api/v1/streaming/{streamId}/reaction` | | ✔ | `PUBLICAR` (también como frame WS) | 4 |
| GET | `/api/v1/streaming/{streamId}/reactions` | | ✔ | `PUBLICAR` | 4 |
| POST | `/api/v1/streaming/{streamId}/chat` | | ✔ | `FUSIONAR→chat-service` (ADR-016) | — |
| GET | `/api/v1/streaming/{streamId}/chat` | | ✔ | `FUSIONAR→chat-service` (ADR-016) | — |

## Archivo — `archive-service` (:8087)

| Método | Ruta | Contrato | Front | Decisión propuesta | Ola |
|--------|------|:-------:|:-----:|--------------------|:---:|
| POST | `/api/v1/archive` | | ✔ | `PUBLICAR` (organizador, al cerrar evento) | 5 |
| GET | `/api/v1/archive/{archiveId}` | | ✔ | `PUBLICAR` | 5 |
| GET | `/api/v1/archive/event/{eventId}` | | ✔ | `PUBLICAR` | 5 |
| GET | `/api/v1/archive/public` | | ✔ | `PUBLICAR` (paginado; share link) | 5 |
| GET | `/api/v1/archive/my` | | ✔ | `PUBLICAR` (paginado) | 5 |
| PUT | `/api/v1/archive/{archiveId}` | | ✔ | `PUBLICAR` | 5 |
| POST | `/api/v1/archive/{archiveId}/media` | | ✔ | `PUBLICAR` | 5 |
| GET | `/api/v1/archive/{archiveId}/media` | | ✔ | `PUBLICAR` (paginado) | 5 |
| GET | `/api/v1/archive/media/{mediaId}` | | ✔ | `PUBLICAR` | 5 |
| POST | `/api/v1/archive/{archiveId}/comments` | | ✔ | `DIFERIR` | — |
| GET | `/api/v1/archive/{archiveId}/comments` | | ✔ | `DIFERIR` | — |
| PUT | `/api/v1/archive/comments/{commentId}` | | ✔ | `DIFERIR` | — |
| DELETE | `/api/v1/archive/comments/{commentId}` | | ✔ | `DIFERIR` | — |
| POST | `/api/v1/archive/media/{mediaId}/like` | | ✔ | `DIFERIR` | — |
| DELETE | `/api/v1/archive/media/{mediaId}/like` | | ✔ | `DIFERIR` | — |

## Chat — `chat-service` (:8088) — fuera de los 10 hitos del MVP

| Método | Ruta | Contrato | Front | Decisión propuesta | Ola |
|--------|------|:-------:|:-----:|--------------------|:---:|
| POST | `/api/v1/chat/rooms` | ✔ | ✔ | `CONTRATO` | 0 |
| POST | `/api/v1/chat/rooms/{roomId}/join` | ✔ | ✔ | `CONTRATO` | 0 |
| POST | `/api/v1/chat/messages` | ✔ | ✔ | `CONTRATO` | 0 |
| GET | `/api/v1/chat/rooms/{roomId}/messages` | ✔ | ✔ | `CONTRATO` | 0 |
| GET | `/api/v1/chat/rooms/{roomId}` | | ✔ | `PUBLICAR` | 6 |
| GET | `/api/v1/chat/rooms/event/{eventId}` | | ✔ | `PUBLICAR` | 6 |
| GET | `/api/v1/chat/rooms/user` | | ✔ | `PUBLICAR` | 6 |
| POST | `/api/v1/chat/rooms/{roomId}/leave` | | ✔ | `PUBLICAR` | 6 |
| POST | `/api/v1/chat/rooms/{roomId}/read` | | ✔ | `PUBLICAR` | 6 |
| PUT | `/api/v1/chat/messages/{messageId}` | | | `DIFERIR` | — |
| DELETE | `/api/v1/chat/messages/{messageId}` | | | `DIFERIR` | — |

## Servicios Python (FastAPI)

| Método | Ruta | Servicio | Contrato | Front | Decisión propuesta | Ola |
|--------|------|----------|:-------:|:-----:|--------------------|:---:|
| POST | `/api/v1/recommendations/events` | recommendation | ✔ | | `CONTRATO` (revisar si es MVP) | 6 |
| POST | `/api/v1/recommendations/users` | recommendation | | | `DIFERIR` | — |
| POST | `/api/v1/recommendations/content` | recommendation | | | `DIFERIR` | — |
| GET | `/api/v1/recommendations/trending` | recommendation | | | `DIFERIR` | — |
| GET | `/api/v1/recommendations/similar/{event_id}` | recommendation | | | `DIFERIR` | — |
| POST | `/api/v1/moderation/check` | moderation | ✔ | | `INTERNO` (pipeline de subida; retirar del contrato público vía RFC) | 6 |
| POST | `/api/v1/moderation/report` | moderation | | | `DIFERIR` | — |
| GET | `/api/v1/moderation/stats/{event_id}` | moderation | | | `DIFERIR` | — |
| GET | `/api/v1/moderation/reports` | moderation | | | `DIFERIR` | — |
| PUT | `/api/v1/moderation/reports/{report_id}/resolve` | moderation | | | `DIFERIR` | — |
| POST | `/api/v1/transcode` | transcode | | | `INTERNO` (Kafka) — retirar ruta del gateway | — |
| GET | `/api/v1/transcode/{job_id}/status` | transcode | | | `INTERNO` | — |
| POST | `/api/v1/thumbnail` | transcode | | | `INTERNO` | — |

## WebSockets (van a `asyncapi.yaml`)

| Ruta | Servicio | Estado en código | Estado en front | Ola |
|------|----------|------------------|-----------------|:---:|
| `/ws/checkin/{eventId}` | checkin | WS crudo registrado ✔ | conecta sin `?token=` | 2 |
| `/ws/mosaic/{eventId}` | mosaic | handler **sin** `WebSocketConfig` | conecta sin `?token=` | 3 |
| `/ws/streaming/{streamId}` | streaming | handler **sin** `WebSocketConfig` | conecta sin `?token=` | 4 |
| `/ws/chat` | chat | **STOMP/SockJS** (viola ADR-006) | WS crudo con `?userId=` (ADR-015 lo retira; T-F04) | 6 |

Ninguna ruta WS pasa por el gateway: falta la ruta `/ws/**` (O-08, T-B04).

## Totales por decisión propuesta

| Decisión | Filas |
|----------|------:|
| `CONTRATO` (ya publicado; incluye `GET /events` sin implementar) | 26 |
| `PUBLICAR` | 44 |
| `FUSIONAR` | 11 |
| `INTERNO` (incluye `moderation/check`, hoy en el contrato) | 8 |
| `DIFERIR` | 18 |
| **Total** | **107** = 100 del código + `GET /events` + 5 rutas de enlaces + `my-access` (T-B33) |
