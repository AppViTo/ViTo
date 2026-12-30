# Backlog — Alineación contrato ↔ implementación

> Backlog único. **Un agente solo toma tareas 🟢 `READY`.** Antes de tomar una, leer
> [`../handoff/AGENT-BRIEF.md`](../handoff/AGENT-BRIEF.md).
>
> Al tomar una tarea: cambiar su estado a `🔵 EN CURSO (<rama>)` en el mismo PR.
> Al cerrar: `✅ HECHA (#44)`. Si al implementar descubres que la tarea toca el contrato
> o una decisión pendiente, **detente**, márcala `⛔ BLOQUEADA (motivo)` y avisa.

## Estados

| Estado | Significado |
|--------|-------------|
| 🟢 `READY` | Se puede implementar y mergear ya. No cambia el contrato. |
| 🟡 `RFC` | Se puede **redactar** ya, pero toca `docs/api/**` o `docs/decisions/**`: requiere issue `contract-change` y aprobación de 1 CODEOWNER antes de mergear. |
| 🔴 `BLOQUEADA` | Espera una decisión (D-xx en `decisions-pending.md`) u otra tarea (T-xx). |
| 🔵 `EN CURSO` | Alguien la tomó (indicar rama). |
| ✅ `HECHA` | Mergeada con su criterio de cierre verificado. |
| ⚪ `REEMPLAZADA` / `DIFERIDA` | Ya no aplica en la fase actual (se indica qué la reemplaza o cuándo vuelve). |

## Bugs reportados en Jira

Un issue de VITO cuyo resumen empieza con `Bug-` (p. ej. `Bug-F01 · …`) es la única
excepción al sentido repo → Jira: nace en Jira y entra al backlog por triage.

1. **Triage:** leer el reporte y sus capturas, ubicar la causa en el código y decidir si
   procede (es reproducible o evidente en el código, y es un defecto, no una feature nueva).
2. **Si procede:** se registra en la sección [Bugs de producción](#bugs-de-producción) con su
   mismo ID (`Bug-F01`, `Bug-B01`…), prioridad **P0** y enlace al issue. Queda 🟢 `READY` si se
   arregla con lo que ya está en el contrato; si necesita un endpoint nuevo, la parte que falta
   va como 🟡 `RFC` y el resto se arregla igual.
3. **Si no procede:** se comenta en el issue el motivo (duplicado, no reproducible, es una
   feature) y no entra al backlog.

## Pistas y dueño sugerido

| Pista | Prefijo | Dueño sugerido | Rama |
|-------|---------|----------------|------|
| Contrato y tooling | `T-C` | Agente frontend (dueño de `docs/api/**`) | `contract/<nombre>` o `docs/<nombre>` |
| Frontend Flutter | `T-F` | Agente frontend | `frontend/<nombre>` |
| Backend Java/Python | `T-B` | Agente backend | `backend/<nombre>` |
| Infra, CI/CD, higiene | `T-I` | DevOps / cualquiera | `docs/<nombre>`, `backend/<nombre>` o `chore` |

### Asignación del 2026-10-28 (agente frontend)

Reparto para el agente que trabaja con Alex Villa (`@alexvilla01`, dueño de `frontend/**`,
`docs/api/**` y `docs/roadmap/**` en CODEOWNERS). Esta sección solo indica el dueño sugerido
de hoy; los estados no cambian aquí. El agente marca 🔵 `EN CURSO` en el PR que tome la tarea.

| ID | Tarea | Asignada a | Qué puede avanzar hoy |
|----|-------|------------|------------------------|
| T-C05 | `asyncapi.yaml` v0 (🟡 RFC) | Agente frontend | Redactar la propuesta con las 4 rutas WS y abrir el issue `contract-change`. No se mergea sin aprobación de 1 CODEOWNER. |
| T-I15 | Protocolo de bloqueos entre agentes | Agente frontend | AGENT-BRIEF §7 y §9, enlace desde CONTRIBUTING y `.github/ISSUE_TEMPLATE/blocked.md`. Un solo PR. |
| T-F09 | Prueba en dispositivo de `mobile_scanner` 7 y `share_plus` 10 | Alex Villa (manual) | Requiere teléfono físico; el agente no puede ejecutarla. Resultado por plataforma en el issue o PR. |

**Sin asignar al agente frontend:**
- **T-I23** (recomendaciones sin servicio en prod): `frontend/vito_app/lib` no consume
  `GET /recommendations/events`, así que la parte de la app no existe todavía. El fallback
  es del gateway (backend/infra).
- **T-C07 Ola 3:** figura en curso en `contract/ola-3`. Confirmar con Alex antes de tocar nada
  del contrato.

### Asignación del 2026-11-01 (agente frontend)

Cierre de la Ola 3. Mismas reglas que la asignación anterior: solo indica el dueño sugerido;
el estado cambia en el PR que tome la tarea.

| ID | Tarea | Asignada a | Qué puede avanzar hoy |
|----|-------|------------|------------------------|
| T-C09 | Contrato de las 3 operaciones de media de la Ola 3 (🟡 RFC) | Agente frontend (dueño de `docs/api/**`) | Revisar y aprobar la propuesta que redacta la sesión backend en `contract/ola-3-media` y confirmar las 4 decisiones de la ficha (tomadas por Bernardo el 2026-11-01). El merge es de Alex. |
| T-F11 | App: consumir las operaciones de media | Agente frontend | Nada: ⚪ `DIFERIDA`. Vuelve solo si T-C09 decide el bucket privado. |

**Sin asignar al agente frontend:** T-B33 (media-service) es de la sesión backend y empieza
cuando T-C09 esté mergeada.

### Asignación del 2026-11-01 (Ola 1)

Reparto de las tareas de la Ola 1 ([`specs/003-ola-1-eventos-invitaciones`](../../specs/003-ola-1-eventos-invitaciones/tasks.md)). Cada bloque es un PR a `develop`; el de contrato
va primero y solo se mergea con D-08 de la Ola 1 aprobada por los dos leads (T001 de la spec).

| ID | Tarea | Asignada a | Qué puede avanzar hoy |
|----|-------|------------|------------------------|
| T-C10 | Contrato de la Ola 1 (🟡 RFC) | Agente frontend (Alex) | Issue `contract-change`, rama `contract/ola-1` y redacción de `openapi.yaml`, fixtures, CONVENTIONS y enmiendas a ADR-014/016 (T002, T006–T013). No se mergea sin D-08 y 1 CODEOWNER. |
| T-F12 | App de la Ola 1 | Agente frontend (Alex) | Nada hasta el merge de T-C10; después avanza contra el mock de Prism. |
| T-B34 | `event-service` de la Ola 1 | Sesión de Bernardo | ✅ Todas sus historias: US3, US1, US2, US5 (#258–#265) y US4 y US6 (#273). |
| T-B35 | `auth-service` y gateway de la Ola 1 | Sesión de Bernardo | ✅ HECHA (#262). |
| T-I28 | `INVITE_LINK_BASE_URL` y carga de la Ola 1 | Sesión de Bernardo | T004 en #248; T005 ✅ (2026-11-01); T061 escrito; falta el p95 del RSVP (T-B37). |
| T-B36 | Outbox y AsyncAPI de los eventos de `event-service` | Sesión de Bernardo | 🟢 READY: T-C05 ✅ #336. Es requisito previo del consumidor de la Ola 2b (T028 de la spec 005). |

### Asignación del 2026-11-04 (agente frontend) — 🔥 prioridad alta, release del viernes 2026-11-06

> **Release v0.2.0 publicado (2026-11-06, #275).** Al revisar la app antes del release, las
> pantallas ya respondían por `/rsvp` (`RespondToRSVP`); `respondToInvitation` sigue en el
> datasource, el repositorio y el BLoC, pero ninguna pantalla lo usa, así que retirar
> `invitations/respond` no rompió nada. Su limpieza (paso 3) queda en T-F12. Trivy bloqueaba
> las imágenes Java por `apt` 2.4.14 de la imagen base (corregido en #274) y el Secrets Scan
> del release, por las huellas del squash de #253 (#276).

**Por qué:** #259 (T-B34, US3) borra `POST /api/v1/events/{eventId}/invitations/respond`
(D-01, FR-030): desde la Ola 1, `POST /api/v1/events/{eventId}/rsvp` es la única forma de
responder una invitación. La app todavía llama a la ruta vieja:
`event_remote_datasource.dart` (`respondToInvitation`), `event_repository_impl.dart`,
`event_bloc.dart` y los fakes de prueba. Si el backend sale sin el cambio de la app,
**aceptar una invitación responde 404**. Por eso los dos cambios salen **juntos** en el
release del viernes 2026-11-06.

| ID | Tarea | Asignada a | Qué hacer |
|----|-------|------------|-----------|
| T-F12 (T014 parcial y T032) | App: responder con `respondRsvp` y quitar `invitations/respond` | Agente frontend (Alex) | **P0, obligatorio para el viernes.** Ver los pasos 1 a 4. |
| T-F12 (T033) | UI de RSVP | Agente frontend (Alex) | Deseable para el viernes (paso 5). Si no llega, sale en el release siguiente. |

**Pasos:**
1. `rsvp_model.dart` según `Rsvp` del contrato: `eventId`, `userId`, `status`, `message`,
   `respondedAt` y `waitlistedAt`; sin `guestsCount`, sin QR ni `id`. Es la parte de T014 que
   necesita el RSVP. `event_model.dart` ya tolera `stats` reducido (`?? 0`).
2. T032: `respond_rsvp.dart` y `event_repository_impl.dart` envían `RespondRsvpRequest`
   (`status` = `ACCEPTED | DECLINED | MAYBE`, `message` opcional de hasta 280 caracteres) y
   leen `Rsvp`. Un `ACCEPTED` puede volver como `WAITLISTED` (cupo lleno).
3. Quitar `respondToInvitation` del datasource, el repositorio, el BLoC y los fakes. Aceptar o
   rechazar una invitación llama a `respondRsvp` con `ACCEPTED` o `DECLINED`; el backend
   actualiza la invitación en la misma petición (FR-017).
4. Pruebas contra los fixtures `docs/api/fixtures/events/respondRsvp.*`: `accepted.200`,
   `waitlisted.200`, `400`, `notFound.404`, `private.404` y `409`.
5. T033: botones "Voy", "No voy" y "Tal vez" con el estado actual, aviso "Estás en lista de
   espera" para `WAITLISTED` y botones deshabilitados en eventos cancelados o pasados.

**Coordinación:**
- **Plazo:** PR mergeado en `develop` antes del corte del release del viernes 2026-11-06.
- **Orden de los PR de backend:** #257 (fixture, necesita la aprobación de Alex) → #258 → #259.
  El PR de la app puede mergearse antes que #259. Contra el backend actual `/rsvp` ya
  funciona; solo cambiar de respuesta da `409` ("Ya respondiste a este evento"), y eso lo
  corrige #259.
- **Si la app no llega al viernes:** avisar en #259. Ese release sale sin #259 y los dos pasan
  juntos al siguiente.

### Asignación del 2026-11-09 (Ola 2a)

Reparto de las tareas de la Ola 2a ([`specs/004-ola-2a-social-busqueda`](../../specs/004-ola-2a-social-busqueda/tasks.md)): grafo social y búsqueda de usuarios. La Ola 2 se
divide (decisión de Bernardo, 2026-11-09): el check-in/QR va en una Ola 2b con su propia spec.
Cada bloque es un PR a `develop`; el de contrato va primero y solo se mergea con D-08 de la
Ola 2a aprobada por los dos leads (T001 de la spec, con el PR de la spec).

| ID | Tarea | Asignada a | Qué puede avanzar hoy |
|----|-------|------------|------------------------|
| T-C11 | Contrato de la Ola 2a (✅ HECHA, #320) | Agente frontend (Alex) | D-08 ✅ con #283 (2026-11-10). Mergeado en #320 (2026-11-20): `openapi.yaml`, fixtures, CONVENTIONS §9, inventario y nota en ADR-016 (T002, T005–T010). Absorbe el RFC #277. |
| T-F13 | App de la Ola 2a | Agente frontend (Alex) | T-C11 ✅ #320: avanza contra el mock de Prism. Primero la búsqueda en "¿A quién invitamos?" (Bug-F08). |
| T-B38 | `auth-service` y gateway: búsqueda y datos por lotes | Sesión de Bernardo | T-C11 ✅ #320. Código ✅: `getUsersByIds` (#323) y búsqueda, gateway y retiro de `/social/search` (#337, T021–T033). Quickstart §2.1–2.8 de API ✅ (2026-11-24); falta §2.9 con la app. |
| T-B39 | `social-service`: grafo social | Sesión de Bernardo | T003 ✅ #284; T013–T015 y T020 ✅ #286; T-C11 ✅ #320. Base T016–T019 y US2 ✅ #338; US3 perfil, US4 listas, T055 y T058 ✅ #340. Quickstart de API (§3–§5, §7) ✅ (2026-11-24); falta la parte de la app de T059. |
| T-I30 | `AUTH_SERVICE_URI`, carga y tablero de la Ola 2a | Sesión de Bernardo | T004 ✅ #284; T056–T057 ✅ #342 (en local, corrección verde). Falta desplegar `config.alloy`, reimportar `vito-api-red.json` en Grafana Cloud y medir el p95 de perfil y listas en un entorno representativo. |

### Asignación del 2026-12-11 (Ola 2b)

Reparto de las tareas de la Ola 2b ([`specs/005-ola-2b-checkin-qr`](../../specs/005-ola-2b-checkin-qr/tasks.md)): check-in con QR
dinámico. Cada bloque es un PR a `develop`, sin apilar; primero la enmienda de la constitución
(T002 de la spec) y el contrato. Nada se mergea antes de cortar el release 0.3.0.

| ID | Tarea | Asignada a | Qué puede avanzar hoy |
|----|-------|------------|------------------------|
| T-C12 | Contrato de la Ola 2b (🟡 RFC) | Agente frontend (Alex) | T004, T008–T017 y T084 de la spec. Requiere D-08 (T001, con #359) y la enmienda de la constitución (T002, #360). La rama `contract/ola-2b` se abre después del release 0.3.0. |
| T-F14 | App de la Ola 2b | Agente frontend (Alex) | Nada hasta el merge de T-C12; después avanza contra el mock de Prism y el mock WS. |
| T-B41 | `checkin-service` de la Ola 2b | Sesión de Bernardo | T005 se puede preparar; el resto espera T-C12, y el consumidor (T028) además T-B36. |
| T-B42 | `auth-service`: comprobación de correo y avisos por correo | Sesión de Bernardo | Espera T-C12 y el proveedor SMTP (T007). |
| T-B43 | `event-service`: `my-access` ampliado y retiro de rutas de check-in | Sesión de Bernardo | Espera T-C12. |
| T-I31 | SMTP, variables, gateway, carga y tablero de la Ola 2b | Sesión de Bernardo | T007 (elegir proveedor SMTP) puede avanzar ya; el resto espera T-C12. |

---

## Resumen: qué se puede hacer desde ya

| ID | Tarea | Pista | Prioridad | Estado | Jira |
|----|-------|-------|-----------|--------|------|
| T-C01 | Fixtures de las 15 operaciones existentes | C | P0 | ✅ HECHA (#21) | [VITO-10](https://bernardo-mira.atlassian.net/browse/VITO-10) |
| T-C02 | `package.json` + mock REST con Prism | C | P0 | ✅ HECHA (#27) | [VITO-11](https://bernardo-mira.atlassian.net/browse/VITO-11) |
| T-C03 | Job de CI "contract": Spectral + validación de fixtures | C | P0 | ✅ HECHA (#44) | [VITO-12](https://bernardo-mira.atlassian.net/browse/VITO-12) |
| T-C04 | Tests Dart de serialización contra fixtures | C/F | P0 | ✅ HECHA (#31) | [VITO-13](https://bernardo-mira.atlassian.net/browse/VITO-13) |
| T-C05 | `asyncapi.yaml` v0 con las 4 rutas WS de CONVENTIONS §7 | C | P0 | 🔵 EN CURSO (RFC en `contract/t-c05-asyncapi`, espera 1 CODEOWNER) | [VITO-14](https://bernardo-mira.atlassian.net/browse/VITO-14) |
| T-C06 | `listEvents` con `scope=mine\|upcoming` según ADR-014 | C | P0 | ✅ HECHA (#147) | [VITO-15](https://bernardo-mira.atlassian.net/browse/VITO-15) |
| T-C08 | Alinear `AuthResponse`, `User` de auth y `logoutUser` de openapi/fixtures/tests Dart con ADR-004 | C/F | P0 | ✅ HECHA (#45) | [VITO-17](https://bernardo-mira.atlassian.net/browse/VITO-17) |
| T-C09 | Contrato de las 3 operaciones de media de la Ola 3 (`listEventMedia`, `deleteMedia`, `getMediaPresignedUrl`) | C | P1 | ✅ HECHA (#244) | — |
| T-F01 | AuthBloc real: login/register/logout/refresh sin mocks | F | P0 | ✅ HECHA (#46, #56) | [VITO-18](https://bernardo-mira.atlassian.net/browse/VITO-18) |
| T-F03 | Proveer `CheckInBloc` en raíz y ruta de `ArchiveDetailPage` | F | P1 | ✅ HECHA (#63) | [VITO-20](https://bernardo-mira.atlassian.net/browse/VITO-20) |
| T-F04 | WS clients envían `?token=` (checkin, mosaic, streaming, chat sin `?userId=`) | F | P0 | ✅ HECHA (#60) | [VITO-21](https://bernardo-mira.atlassian.net/browse/VITO-21) |
| T-F06 | Build web falla si faltan `API_BASE_URL`/`WS_BASE_URL` | F | P1 | ✅ HECHA (#64) | [VITO-23](https://bernardo-mira.atlassian.net/browse/VITO-23) |
| T-F07 | Rellenar tests vacíos y subir cobertura de auth | F | P1 | ✅ HECHA (#65) | [VITO-24](https://bernardo-mira.atlassian.net/browse/VITO-24) |
| T-F09 | Probar en dispositivo `mobile_scanner` 7 y `share_plus` 10 (#158) antes del evento | F | P0 | 🟢 READY (manual) | — |
| T-F10 | Moderación del mosaico en la app del organizador (excepción A3) | F | P0 | ✅ HECHA (#185) | — |
| T-F11 | App: consumir las operaciones de media de la Ola 3 | F | P2 | ⚪ DIFERIDA (ninguna pantalla las necesita; vuelve si T-C09 privatiza el bucket) | — |
| T-B01 | Gateway: borrar `X-User-*` entrantes en todas las rutas + rate limit por IP en públicas | B | P0 | ✅ HECHA (#19) | [VITO-26](https://bernardo-mira.atlassian.net/browse/VITO-26) |
| T-B02 | Gateway: 401/fallbacks con envelope ADR-003 | B | P1 | ✅ HECHA (#38) | [VITO-27](https://bernardo-mira.atlassian.net/browse/VITO-27) |
| T-B04 | Gateway: ruta `/ws/**` con validación de `?token=` y cierre 4401 | B | P0 | ✅ HECHA (#22, re-entrega de #20) | [VITO-29](https://bernardo-mira.atlassian.net/browse/VITO-29) |
| T-B05 | `WebSocketConfig` WS crudo en mosaic y streaming | B | P0 | ✅ HECHA (#25) | [VITO-30](https://bernardo-mira.atlassian.net/browse/VITO-30) |
| T-B08 | `hideAddressUntilAccepted` en event-service | B | P1 | ✅ HECHA (#26) | [VITO-33](https://bernardo-mira.atlassian.net/browse/VITO-33) |
| T-B09 | Agregar servicios FastAPI a `docker-compose.yml` | B/I | P1 | ✅ HECHA (#43) | [VITO-34](https://bernardo-mira.atlassian.net/browse/VITO-34) |
| T-B12 | event-service: `settings.isPublic` se serializa como `"public"` y se ignora al recibir | B | P0 | ✅ HECHA (#28) | [VITO-37](https://bernardo-mira.atlassian.net/browse/VITO-37) |
| T-B13 | `boolean is*` serializado sin `is` en archive, mosaic, social y streaming | B | P1 | 🔴 BLOQUEADA (olas 3–5; la parte social se absorbe en T-B39, Ola 2a) | [VITO-38](https://bernardo-mira.atlassian.net/browse/VITO-38) |
| T-B11 | Gateway: rate limiter y circuit breaker inactivos en perfiles `dev`/`docker` | B | P0 | ✅ HECHA (#24) | [VITO-36](https://bernardo-mira.atlassian.net/browse/VITO-36) |
| T-I01 | Higiene: `.gitignore` `backend/out/`, borrar `backend/java/` huérfano | I | P2 | 🟢 READY | [VITO-42](https://bernardo-mira.atlassian.net/browse/VITO-42) |
| T-I02 | `integration-tests/`: darle `pom.xml` o retirarlo | I | P2 | 🟢 READY | [VITO-43](https://bernardo-mira.atlassian.net/browse/VITO-43) |
| T-I03 | `docs/architecture.md` alineado a ADR-001 y al inventario real | I | P2 | 🟢 READY | [VITO-44](https://bernardo-mira.atlassian.net/browse/VITO-44) |
| T-B14 | Actuator + health + métricas Prometheus en todos los servicios | B | P0 | ✅ HECHA (#33) | [VITO-39](https://bernardo-mira.atlassian.net/browse/VITO-39) |
| T-B15 | Códigos y errores de auth-service y `createEvent` según los fixtures | B | P0 | ✅ HECHA (#39) | [VITO-40](https://bernardo-mira.atlassian.net/browse/VITO-40) |
| T-B16 | `expiresIn` en segundos y forma de `AuthResponse` según ADR-004 | B | P0 | ✅ HECHA (#40) | [VITO-41](https://bernardo-mira.atlassian.net/browse/VITO-41) |
| T-B17 | `/events/upcoming` lista eventos privados ajenos (filtro `settings.isPublic`) | B | P0 | ✅ HECHA (#153) | [VITO-56](https://bernardo-mira.atlassian.net/browse/VITO-56) |
| T-B03 | Envelope ADR-003 en los 6 servicios sin handler (copia temporal, ADR-017) | B | P1 | ✅ HECHA (#164) | [VITO-28](https://bernardo-mira.atlassian.net/browse/VITO-28) |
| T-B18 | Parent POM + `backend/shared-web`; borrar copias de filtro JWT y handler (ADR-017) | B/I | P1 | ✅ HECHA (#282) | — |
| T-B19 | media-service: magic bytes, MIME de CONVENTIONS §8 y límite de 10 MB | B | P0 | ✅ HECHA (#155) | — |
| T-B20 | chat-service: orígenes del WS desde configuración (hoy fijos en `localhost`) | B | P0 | ✅ HECHA (#163) | — |
| T-B21 | Revocación inmediata de access tokens (lista negra por `jti` en el gateway) | B | P1 | ✅ HECHA (#168) | — |
| T-B22 | Throttling de login por cuenta | B | P1 | 🟡 RFC | — |
| T-B23 | Rate limit por usuario en las rutas autenticadas | B | P1 | ✅ HECHA (#180) | — |
| T-B24 | Audit log de eventos de seguridad | B | P1 | 🔵 EN CURSO (#305; faltan cambio de contraseña y borrado de cuenta, que aún no existen) | — |
| T-B25 | media-service: re-codificar imágenes y quitar metadatos (excepción A3) | B | P0 | ✅ HECHA (#174) | — |
| T-B26 | Moderación del mosaico por el organizador (excepción A3) | B | P0 | ✅ HECHA (#189) | — |
| T-B27 | Logs en INFO en `prod` en los 9 servicios Java restantes | B | P1 | ✅ HECHA (#175) | — |
| T-B28 | auth, chat y media: 404/405 sin 500 y 401/403 de Spring Security con envelope | B | P1 | ✅ HECHA (#229) | — |
| T-B29 | `createEvent` con `@Valid` (400 del fixture) | B | P1 | ✅ HECHA (#228) | — |
| T-B30 | JWT con firma asimétrica (RS256/ES256 + JWKS) | B | P1 | 🔴 BLOQUEADA (requiere spec) | — |
| T-B31 | Spring Boot con soporte en los 10 servicios Java (excepción A9, vence el 2026-11-07) | B | P0 | ✅ HECHA (#224; A9 cerrada el 2026-11-01) | — |
| T-B32 | Reacciones y mensajes del streaming no llegan en vivo a los espectadores (fan-out sin Redis Pub/Sub ni consumidor Kafka) | B | P1 | 🟡 RFC (contrato de reacciones; T-C05) | — |
| T-B33 | media-service: las 3 operaciones de la Ola 3 según el contrato y retirar `/mosaic/photo` | B | P1 | ✅ HECHA (#287) | — |
| T-I07 | `docker-compose.prod.yml` + Caddy + límites de memoria (ADR-011) | I | P0 | ✅ HECHA (#36) | [VITO-46](https://bernardo-mira.atlassian.net/browse/VITO-46) |
| T-I09 | Backup diario de Mongo a almacenamiento S3 (R2) + restauración | I | P0 | ✅ HECHA (#35) | [VITO-48](https://bernardo-mira.atlassian.net/browse/VITO-48) |
| T-I10 | media-service con endpoint S3 configurable (R2 en prod, SeaweedFS en local) | B | P0 | ✅ HECHA (#34) | [VITO-49](https://bernardo-mira.atlassian.net/browse/VITO-49) |
| T-I12 | CI solo construye y prueba lo que cambió (filtros `paths`) | I | P1 | 🔵 EN CURSO (#306; falta verlo en un PR solo de `frontend/`) | [VITO-51](https://bernardo-mira.atlassian.net/browse/VITO-51) |
| T-I06 | Aprovisionar cuentas y VPS (tarea manual de leads) | I | P0 | ✅ HECHA (manual, 2026-10-24; pendientes menores en ADR-013) | [VITO-45](https://bernardo-mira.atlassian.net/browse/VITO-45) |
| T-I08 | Pipeline de despliegue a producción por SSH | I | P0 | ✅ HECHA (rollback ensayado el 2026-11-01) | [VITO-47](https://bernardo-mira.atlassian.net/browse/VITO-47) |
| T-I11 | Frontend web en Cloudflare Pages, con la CSP/HSTS de la web (antes en T-I18) | I/F | P1 | 🔵 EN CURSO (#179 · falta verificar en prod) | [VITO-50](https://bernardo-mira.atlassian.net/browse/VITO-50) |
| T-I13 | Grafana Cloud: métricas, logs y uptime | I | P1 | 🔵 EN CURSO (T041 ✅ #254; faltan la alerta `backup-missing` y los paneles por contenedor) | [VITO-52](https://bernardo-mira.atlassian.net/browse/VITO-52) |
| T-I14 | Runbook de restauración y de incidentes | I | P1 | 🔵 EN CURSO (#167 · falta el ensayo manual) | [VITO-53](https://bernardo-mira.atlassian.net/browse/VITO-53) |
| T-I15 | Protocolo de bloqueos entre agentes (frontend ↔ backend/infra) | I | P1 | 🔵 EN CURSO (#307; falta el issue de ejemplo) | [VITO-54](https://bernardo-mira.atlassian.net/browse/VITO-54) |
| T-I16 | Protección de rama en `main` y `develop` (tarea manual de leads) | I | P0 | ✅ HECHA (#49, manual) | [VITO-55](https://bernardo-mira.atlassian.net/browse/VITO-55) |
| T-I17 | Gateway en `prod`: rutas de subida cerradas hasta la ola del mosaico (excepción A3) | I/B | P0 | ✅ HECHA (#156) | — |
| T-I18 | Cabeceras de seguridad en Caddy (`api.`, `live.`); la CSP/HSTS de la web pasó a T-I11 | I | P0 | ✅ HECHA (#157) | — |
| T-I19 | Un usuario de Mongo por servicio (sin root) | I/B | P1 | 🔵 EN CURSO (#302; falta desplegar con las 9 `MONGO_<SVC>_PASSWORD`) | — |
| T-I20 | Kafka con TLS y ACL por tópico (excepción A7) | I | P2 | ⚪ DIFERIDA (Fase Crecimiento; revisión 2027-04-22) | — |
| T-I21 | Subida al mosaico en `prod` detrás de una propiedad (excepción A3) | I/B | P0 | ✅ HECHA (#177, #183 · activar tras T-B26) | — |
| T-I22 | `cd.yml`: opción para reconstruir todas las imágenes (VPS vacío) | I | P1 | ✅ HECHA (#230) | — |
| T-I23 | Recomendaciones en `prod` sin `recommendation-service`: fallback y degradación | I/F | P2 | 🟢 READY | — |
| T-I24 | Registro de imágenes para no depender del VPS | I | P2 | ⚪ DIFERIDA (Fase Crecimiento) | — |
| T-I25 | Smoke E2E automático contra producción (post-deploy + cron) | I | P1 | ✅ HECHA (#211) | — |
| T-I26 | CI: las 10 imágenes Java arrancan con el perfil `prod` antes del release | I | P0 | ✅ HECHA (#236) | — |
| T-I27 | Excepciones de Trivy de `mongo-backup` que vencen el 2026-11-23: quitarlas o renovarlas | I | P1 | ✅ HECHA (#278) | — |
| T-I29 | Excepción de Trivy `CVE-2026-78661` de `mongo-backup` que vence el 2026-12-23 | I | P1 | ✅ HECHA (#289; nueva fecha 2027-02-07) | — |
| T-C10 | Contrato de la Ola 1: eventos, invitaciones, enlaces y RSVP (spec 003) | C | P0 | ✅ HECHA (#253) | — |
| T-F12 | App de la Ola 1: RSVP, enlace de invitación, editar y cancelar evento, asistentes | F | P0 | 🔵 EN CURSO (PR 1 `frontend/t-f12-rsvp`: modelos y RSVP; PR 2 `frontend/t-f12-invite-links`: enlaces e invitaciones en el home; PR 3 `frontend/t-f12-edit-event`: editar; PR 4 `frontend/t-f12-organizer`: invitaciones, cancelar y asistentes; PR 5 `frontend/t-f12-auto-login`: auto-login; falta el quickstart, T064) | — |
| T-B34 | `event-service` de la Ola 1: cupo atómico, RSVP, enlaces, editar, cancelar | B | P0 | ✅ HECHA (#258, #259, #261, #264, #265 y #273) | — |
| T-B35 | `auth-service` y gateway de la Ola 1: claim `name`, `X-User-Name`, ruta pública exacta | B | P0 | ✅ HECHA (#262) | — |
| T-B36 | Outbox, sobre versionado y AsyncAPI de los eventos Kafka de `event-service` (requisito de la Ola 2b) | B | P1 | 🟢 READY (T-C05 ✅ #336) | — |
| T-B37 | Concurrencia del gateway y latencia del RSVP (hallazgos de k6) | B | P1 | 🔵 EN CURSO (punto 1 ✅ #281; punto 4 en #304, falta repetir k6; faltan los puntos 2 y 3) | — |
| T-I28 | `INVITE_LINK_BASE_URL` por entorno y escenarios k6 de la Ola 1 | I | P1 | 🔵 EN CURSO | — |
| T-C11 | Contrato de la Ola 2a: grafo social y búsqueda de usuarios (spec 004) | C | P0 | ✅ HECHA (#320, 2026-11-20; RFC #321) | — |
| T-F13 | App de la Ola 2a: búsqueda para invitar, seguir, perfil social y "Mi Gente" | F | P0 | 🔵 EN CURSO (PR 1 `frontend/t-f13-search`: búsqueda para invitar; PR 2 `frontend/t-f13-profile`: seguir y perfil; PR 3 `frontend/t-f13-people`: listas y "Mi Gente"; falta el quickstart, T059) | — |
| T-B38 | `auth-service` y gateway de la Ola 2a: `searchUsers` y `getUsersByIds` | B | P0 | 🔵 EN CURSO (código ✅ #323 y #337; quickstart de API ✅; falta §2.9 con la app, T059) | — |
| T-B39 | `social-service` de la Ola 2a: follow idempotente, perfil, seguidores y seguidos | B | P1 | 🔵 EN CURSO (código ✅: T003 #284, T013–T015 y T020 #286, base y US2 #338, US3–US4 #340; quickstart de API ✅; falta la parte de la app de T059) | — |
| T-I30 | `AUTH_SERVICE_URI`, escenarios k6 y tablero de la Ola 2a | I | P1 | 🔵 EN CURSO (T004 ✅ #284; T056–T057 ✅ #342; falta desplegar `config.alloy`, reimportar el tablero y el p95 en un entorno representativo) | — |
| T-B40 | `chat-service` y `media-service` fuera de `vito_db` (deuda de T-I19) | B/I | P2 | 🔵 EN CURSO (#309 ✅; falta desplegar en el mismo release que T-I19) | — |
| T-C12 | Contrato de la Ola 2b: check-in con QR dinámico (spec 005) | C | P0 | 🟡 RFC (requiere D-08 y la enmienda de la constitución; tras el release 0.3.0) | — |
| T-F14 | App de la Ola 2b: entrada con QR dinámico, escáner, personal y ajustes de puertas | F | P0 | 🔴 BLOQUEADA por T-C12 | — |
| T-B41 | `checkin-service` de la Ola 2b: emisión, validación atómica, puertas y modo sin conexión | B | P0 | 🔴 BLOQUEADA por T-C12 y T-B36 | — |
| T-B42 | `auth-service` de la Ola 2b: `email-match` y avisos por correo (SMTP) | B | P1 | 🔴 BLOQUEADA por T-C12 | — |
| T-B43 | `event-service` de la Ola 2b: `my-access` ampliado y retiro de rutas de check-in | B | P1 | 🔴 BLOQUEADA por T-C12 | — |
| T-I31 | SMTP, variables, gateway, k6 y tablero de la Ola 2b | I | P1 | 🔴 BLOQUEADA por T-C12 (T007, elegir el SMTP, puede avanzar) | — |

**Bloquean el primer release** (triage de seguridad, [T051](../../backend/SECURITY_CHECKLIST.md)): T-B17, T-B19, T-I17, T-I18 y
T-I11 para la web (lleva la CSP que antes era de T-I18), más T048–T050 de [`specs/001-cd-produccion`](../../specs/001-cd-produccion/tasks.md) (Trivy,
gitleaks, Dependabot). Las de P1 del triage bloquean la apertura a usuarios reales.

Bloqueadas (no tomar): T-C07 olas 4–6 (VITO-16; la 2b pasa a T-C12), T-B06 (VITO-31), T-B13 (VITO-38), T-B30.
Desbloqueadas el 2026-10-24: T-C07 Ola 3 (D-08), T-B07 y T-F08 (T-C06 hecha en #147), y T-I11
(Pages, dominio, secretos y variables listos en T-I06).
Reemplazadas por ADR-011: T-I04 (→ T-I08) y T-I05 (Kubernetes → Fase Crecimiento). T-B10 quedó
reemplazada por T-B31 (#224).
Estados al día con los PR mergeados el 2026-11-09: T-C09 (#244) y T-C10 (#253) hechas, lo que
desbloquea T-B33 y Bug-F07 (falta la pantalla, T-F12); T-I27 (#278) hecha, lo que desbloquea
T-I29; T-B18 hecha en #282; Bug-F03 y Bug-F10 hechos y los avisos de Bug-F08 y Bug-F09
hechos en #246; T041 de T-I13 hecha en #254.

---

## Bugs de producción

Triage del 2026-10-26 (release 0.1.0). Causa común: `home_screen.dart` y `people_screen.dart`
leen de `MockApiService` en vez del backend. Los eventos ya tienen contrato
(`GET /events?scope=mine|upcoming`, T-C06/T-F08); amigos, historias y transmisiones en vivo
todavía no (Olas 1–2), así que se muestran vacíos. Esto adelanta la parte de T-F02 que no
depende del contrato.

| ID | Bug | Prioridad | Estado | Jira |
|----|-----|-----------|--------|------|
| Bug-F01 | Eventos mock en producción que dan 404 y Retry no permite volver | P0 | ✅ HECHA (#198, hotfix #199) | [VITO-76](https://bernardo-mira.atlassian.net/browse/VITO-76) |
| Bug-F02 | El nombre del dashboard es fijo, no el del usuario con sesión | P0 | ✅ HECHA (#198, hotfix #199) | [VITO-77](https://bernardo-mira.atlassian.net/browse/VITO-77) |
| Bug-F03 | El evento creado no aparece en próximos eventos ni hay lista de "mis eventos" | P0 | ✅ HECHA (#246) | [VITO-78](https://bernardo-mira.atlassian.net/browse/VITO-78) |
| Bug-F04 | Quitar los datos mock del dashboard y mostrar estados vacíos | P0 | ✅ HECHA (#198, hotfix #199) | [VITO-79](https://bernardo-mira.atlassian.net/browse/VITO-79) |
| Bug-F05 | El buscador solo encuentra eventos mock | P0 | ✅ HECHA (#198, hotfix #199) | [VITO-80](https://bernardo-mira.atlassian.net/browse/VITO-80) |
| Bug-F06 | "Mi Gente" muestra amigos mock a cualquier usuario (privacidad) | P0 | ✅ HECHA (#198, hotfix #199) | [VITO-81](https://bernardo-mira.atlassian.net/browse/VITO-81) |

- **Bug-F04 y Bug-F06:** retirar `MockApiService`. Sin datos reales, mostrar "Aún no tienes
  eventos para asistir", "Aún no tienes amigos", "Aún no hay historias por mostrar" y "No hay
  transmisiones en vivo de tus eventos".
- **Bug-F01:** desaparece con Bug-F04. Además, Retry en el detalle de un evento 404 debe
  permitir volver atrás.
- **Bug-F02:** el saludo toma el nombre del `AuthBloc` (como ya hace `people_screen.dart`).
- **Bug-F03 y Bug-F05:** el home carga `scope=upcoming` y `scope=mine`, y el buscador filtra
  sobre esos datos. Si "mis eventos" necesita una sección propia en el home, se diseña ahí.

### Triage del 2026-10-27: Bug-F07 y la hora de los eventos

| ID | Bug | Prioridad | Estado | Jira |
|----|-----|-----------|--------|------|
| Bug-B01 | Las fechas de los eventos se muestran en UTC: un evento de las 8 pm en Bogotá aparece a la 1 am del día siguiente | P0 | ✅ HECHA (#203) | [VITO-85](https://bernardo-mira.atlassian.net/browse/VITO-85) (reportado junto con VITO-82) |
| Bug-F07 | El organizador no puede editar su evento (fecha, foto, descripción, lugar) | P0 | 🔵 EN REVISIÓN (app en #328, T-F12 PR 3; se cierra al mergear y desplegar) | [VITO-82](https://bernardo-mira.atlassian.net/browse/VITO-82) |
| Bug-B02 | Los eventos se crean en `DRAFT` y no hay forma de publicarlos: nunca salen en "Próximos eventos" | P0 | ✅ HECHA (#227) | [VITO-86](https://bernardo-mira.atlassian.net/browse/VITO-86) |
| Bug-F08 | Al crear un evento, la búsqueda de usuarios para invitar nunca encuentra a nadie | P0 | ✅ aviso HECHO (#246); la búsqueda real: contrato ✅ (#320, RFC #277 cerrado), falta backend (T-B38) y app (T-F13) | [VITO-83](https://bernardo-mira.atlassian.net/browse/VITO-83) |
| Bug-F10 | El detalle del evento está en inglés ("About", "Date & Time", "Statistics", "Draft", "Private") | P0 | ✅ HECHA (#246) | [VITO-87](https://bernardo-mira.atlassian.net/browse/VITO-87) |
| Bug-F09 | "Copiar enlace de invitación" y "Enviar por WhatsApp" prometen un enlace que nunca se genera | P0 | ✅ aviso HECHO (#246); el enlace real: contrato (#253) y backend (#261) en producción desde v0.2.0; app 🔵 EN REVISIÓN (#327, T-F12 PR 2) | [VITO-88](https://bernardo-mira.atlassian.net/browse/VITO-88) |

- **Bug-B01, causa:** la app envía bien la hora. `create_event_screen.dart` toma las 20:00
  locales y `EventDetailsModel.toJson` las manda en UTC (`2026-12-10T01:00:00.000Z`), como pide
  el contrato. Pero `event-service` guarda `details.startDate`/`endDate` como `LocalDateTime`:
  Jackson descarta la `Z` y responde `2026-12-10T01:00:00`, sin zona. La app lo lee con
  `DateTime.parse`, que interpreta un texto sin zona como hora local, y muestra la 1:00 am. La
  diferencia de 5 h es la de Bogotá (UTC−5) con UTC. Coincide con Londres solo porque en
  diciembre Londres está en UTC.
- **Bug-B01, arreglo (sin RFC, el contrato ya dice "ISO-8601 UTC con sufijo Z"):**
  - Backend: `startDate`, `endDate`, `createdAt` y `updatedAt` del evento como `Instant`, y
    `Instant.now()` en el filtro de `/events?scope=upcoming` (`EventMongoAdapter`). Los
    contenedores corren en UTC, así que los documentos guardados ya representan el instante
    correcto y no hace falta migrar datos.
  - Frontend: `EventDetailsModel.fromJson` y `EventModel.fromJson` convierten con `.toLocal()`
    para mostrar la hora del dispositivo.
  - Prueba: crear a las 20:00 en Bogotá, leer `getEvent` y ver `01:00:00Z` en la respuesta y
    8:00 pm en la app.
  - Los eventos ya creados se corrigen solos con el arreglo, porque el dato guardado era correcto.
- **Bug-F07:** procede como defecto (un organizador no puede corregir su propio evento), pero
  `PUT /events/{eventId}` no está en el contrato: el inventario lo marca para publicar en la
  Ola 1. `event-service` ya tiene el `@PutMapping` y la app tiene `UpdateEvent` en el bloc, sin
  pantalla. Requiere el RFC de `updateEvent` (o adelantar esa operación de la Ola 1) antes de
  implementar la pantalla de edición.
- **Notificar a los invitados de los cambios** (pedido en VITO-82) **no procede como bug:** es
  una feature nueva sin contrato de notificaciones. Va al backlog de features, no a esta tabla.
- **Bug-B02:** `EventServiceImpl.createEvent` fija `status(DRAFT)`, pero el contrato responde
  `PUBLISHED` (fixture `createEvent.201.json`) y no existe ninguna operación para publicar
  (`UpdateEventCommand` ni siquiera tiene `status`). `scope=upcoming` solo lista `PUBLISHED` y
  públicos, así que ningún evento creado desde la app aparece ahí; solo se ven en
  `scope=mine`. Gana el contrato (ADR-010): crear en `PUBLISHED`. Los eventos ya creados en
  `DRAFT` necesitan una actualización de una vez en Mongo (`DRAFT` → `PUBLISHED`), que se corre
  con el despliegue. Si los leads quieren borradores de verdad, eso es una feature nueva con RFC.
- **Bug-F08 (VITO-83):** `create_event_screen.dart` busca invitados con `GET /social/search`, pero
  `SocialServiceImpl.searchUsers` es un stub que siempre devuelve una lista vacía ("For now, we'll
  return an empty list"). Además, la operación no está en el contrato: el inventario la marca
  `PUBLICAR` en la Ola 2, sin aprobar por D-08. Procede como defecto, porque la pantalla ofrece
  algo que no funciona.
  - Arreglo inmediato (READY): cuando la búsqueda vuelva vacía, decir que la búsqueda de usuarios
    aún no está disponible en lugar de "no encontramos a nadie", o esconder la caja.
  - Arreglo real: `searchUsers` se sumó al RFC #204 como adelanto de la Ola 2. Implementarlo
    no basta: `social-service` busca en su colección `user_profiles` y nadie la llena
    (`auth-service` publica el registro en `user-events`, pero ningún servicio lo consume). El
    RFC pide consumir ese tópico y hacer una carga inicial de los usuarios que ya existen.
  - **2026-11-07:** la parte de la Ola 1 de #204 entró con la spec 003 y `searchUsers` quedó
    para la Ola 2. En la prueba de v0.2.0 los leads no pudieron encontrarse para invitarse. El
    RFC propio es [#277](https://github.com/AppViTo/ViTo/issues/277): propone que
    `auth-service`, dueño de la identidad (ADR-004), sirva `GET /api/v1/users/search`, porque
    replicar perfiles en `social-service` exige cumplir el Principio V (`UserRegisteredEvent`
    solo lleva `userId` y `email`, sin sobre ni outbox) y depende de T-C05. Mientras tanto, el
    camino para invitar es el enlace (T041–T044 de T-F12; backend en producción desde v0.2.0).
- **Bug-F10** (antes se registró como Bug-F08; se renombró porque VITO-83 ya usaba ese ID):
  la app está en español (`app_localization_test.dart`), pero
  `event_detail_page.dart` tiene los textos en inglés. Pasarlos al español, incluidos los estados
  (`Draft` → "Borrador", `Private` → "Privado") y la fecha, que sale como "Saturday, December 26"
  porque el `DateFormat` no recibe la locale `es`.
- **Bug-F09:** `create_event_screen.dart` muestra "Copiar enlace de invitación" ("Se crea con el
  evento y caduca en 7 días") y "Enviar por WhatsApp", pero `_inviteLink` nunca se asigna: los
  dos botones solo dicen "El enlace se genera al crear el evento". Arreglo inmediato: ocultarlos
  hasta que exista el enlace.
- **Invitar después de crear el evento y compartir su enlace:** no es un bug, es la Ola 1 del
  inventario. `POST /events/{eventId}/invitations` ("app + link externo") y
  `GET /events/{eventId}/invitations` están marcados `PUBLICAR`, pero la Ola 1 no está aprobada
  (D-08 solo aprobó la Ola 3). El backend tiene los endpoints, aunque `Invitation` solo invita a
  usuarios registrados (`inviteeId`): no hay token ni enlace externo. Para adelantarlo: aprobar la
  Ola 1 por D-08 (o solo estas operaciones), RFC `contract-change` con las rutas, el modelo del
  enlace (token, caducidad de 7 días, quién puede usarlo) y sus fixtures, y después backend y
  pantalla.

### Triage del 2026-10-28: recuperar contraseña

| ID | Bug | Prioridad | Estado | Jira |
|----|-----|-----------|--------|------|
| Bug-F11 | "¿Olvidaste tu contraseña?" no hace nada: quien olvida su contraseña pierde la cuenta | P0 | ✅ aviso HECHO (#214); el flujo real, 🟡 RFC [AppViTo/ViTo#213](https://github.com/AppViTo/ViTo/issues/213) | [VITO-89](https://bernardo-mira.atlassian.net/browse/VITO-89) |

- **Causa:** en `login_page.dart`, `_buildForgotPassword` tiene `onPressed: () {}`. Detrás no hay
  nada en ninguna capa: el contrato no tiene operaciones de recuperación, el inventario no las
  lista en ninguna ola, `auth-service` no tiene endpoints ni tokens de restablecimiento, y no hay
  correo transaccional (Resend está elegido en ADR-011, pero su configuración quedó como
  pendiente menor de T-I06 y figura "Por configurar" en ADR-013).
- **Arreglo inmediato (READY, solo frontend):** que el botón abra un aviso con qué hacer mientras
  tanto (escribir al correo de soporte del equipo, sin ponerlo en el repo) en lugar de no
  responder. Sin contrato no se puede más.
- **Arreglo real (RFC [AppViTo/ViTo#213](https://github.com/AppViTo/ViTo/issues/213), fuera de las olas actuales):**
  - `POST /api/v1/auth/password/forgot` `{email}`: siempre `202`, exista o no la cuenta, para no
    revelar qué correos están registrados. Rate limit por IP y por correo.
  - `POST /api/v1/auth/password/reset` `{token, newPassword}`: `204`; token de un solo uso,
    aleatorio, guardado como hash, que caduca en 30–60 min; revoca los refresh tokens del usuario.
  - Las dos rutas, públicas en el gateway (`PUBLIC_PATHS`).
  - Correo con Resend (terminar T-I06), con el enlace `https://<app>/reset-password?token=…`.
  - App: pantallas "Olvidé mi contraseña" y "Nueva contraseña", y la ruta web del enlace.

---

## Pista C — Contrato y tooling

### T-C01 · Fixtures de las 15 operaciones existentes — ✅ HECHA (#21) · P0 · O-01
- **Qué:** crear `docs/api/fixtures/<tag>/<operationId>.<status>.json` (request y
  response) para cada operación de `openapi.yaml`, incluidos los errores 400/401/404/409
  declarados. Añadir `docs/api/fixtures/README.md` con la convención de nombres.
- **Fuente:** los `examples` de `openapi.yaml` + `CONVENTIONS.md` §3–§6 + ADR-001/002/003.
- **No hacer:** cambiar schemas del YAML. Si un ejemplo contradice al schema, se corrige el
  ejemplo; si el schema parece mal, abrir RFC.
- **Cierre:** cada `operationId` tiene al menos un fixture 2xx y uno de error; T-C03
  los valida contra el schema.

### T-C02 · `package.json` + mock REST (Prism) — ✅ HECHA (#27) · P0 · O-04
- **Qué:** `package.json` en la raíz con `@stoplight/prism-cli`, `@stoplight/spectral-cli`,
  `@asyncapi/cli` fijados y scripts `lint:api`, `lint:async`, `mock:api` (Prism en :4010).
  `mock:ws` queda como script que falla con mensaje "pendiente de T-C05".
- **Cierre:** `npm ci && npm run mock:api` sirve las 15 operaciones; Flutter corre contra
  `http://localhost:4010/api/v1` (comando ya documentado en CONTRIBUTING §6).

### T-C03 · Job de CI "contract" — ✅ HECHA (#44) · P0 · Principio I
- **Qué:** job en `.github/workflows/ci.yml` que corre `npm run lint:api` y un script que
  valida cada fixture contra su schema (p. ej. `ajv` sobre los schemas de OpenAPI).
  `lint:async` se activa cuando exista `asyncapi.yaml`.
- **Cierre:** el job es requerido en los PR que tocan `docs/api/**` y está verde.

### T-C04 · Tests Dart contra fixtures — ✅ HECHA (#31) · P0 · Principio IV
- **Qué:** en `frontend/vito_app/test/contract/`, un test por fixture 2xx: carga el JSON
  de `docs/api/fixtures/`, hace `Model.fromJson` y `toJson` y compara campos.
  Modelos: `AuthResponse`/`User`, `EventModel`, chat (`ChatRoom`, `ChatMessage`), `Media`.
- **Cierre:** `flutter test test/contract` verde; un cambio de fixture rompe el test.

### T-C05 · `asyncapi.yaml` v0 — 🔵 EN CURSO (RFC en `contract/t-c05-asyncapi`) · P0 · O-01, ADR-006
- **Qué:** documentar las rutas WS que **ya** fija `CONVENTIONS.md` §7 (checkin, mosaic,
  streaming, chat) con el formato de frame `{type, data}`. Los `type` se toman de los
  handlers existentes (`*WebSocketHandler.java`) y de los repositorios Flutter que los
  consumen; donde difieran, listar la diferencia en el RFC. Mensajes Kafka se agregan por
  ola (no en v0). Fixtures de frames en `docs/api/fixtures/ws/`.
- **Cierre:** `npx @asyncapi/cli validate docs/api/asyncapi.yaml` verde; PR aprobado por
  1 CODEOWNER; `mock:ws` de T-C02 sirve los frames.
- **Avance (2026-11-22, RFC #335 y PR #336 en `contract/t-c05-asyncapi`):**
  - `asyncapi.yaml` con los 4 canales: chat, check-in, mosaico (sin cambios de forma) y
    streaming. El servidor envía `{type, data}` y el cliente frames planos sin identidad
    (ADR-015). El chat del stream queda fuera (ADR-016 §4).
  - 25 fixtures en `docs/api/fixtures/ws/`, validados por `npm run lint:async`, que ahora
    también corre `npm run contract`. Los frames del cliente son objetos cerrados: uno con
    identidad se rechaza con `ERROR` (`WsError` en el chat, `StreamError` en streaming).
  - Diferencias con el código (detalle en el RFC): el chat responde solo a quien envía y con
    otra forma; nadie llama a los broadcasts de check-in; el streaming toma la identidad del
    frame del cliente; y la app espera `ROOM_UPDATE` y `CHAT` del stream, que no entran al
    contrato.
  - `npm run mock:ws` (puerto 4011, `scripts/mock-ws.mjs` con `ws`) sirve los frames de
    `fixtures/ws/`. Pide `?token=`, responde a los frames del cliente según el canal y
    rechaza los que no cumplen el contrato (`VALIDATION_ERROR`) o son de una sala a la que
    no se entró (`FORBIDDEN`). `PING`/`PONG` solo en streaming. Sus pruebas
    (`npm run test:mock-ws`) corren en el job Contract.
  - Pendiente de decidir: ¿latido `PING`/`PONG` también en `/ws/chat`? (revisión de #336).
  - Para cerrar falta solo la aprobación del RFC (#335) y del PR (#336).

### T-C08 · Contrato de auth alineado con ADR-004 — ✅ HECHA (#45) · P0 · ADR-004, Principio I
- **Hallazgo (T-B15/T-B16):** ADR-004 (aceptada) fija la respuesta de `register`/`login`/
  `refresh` con `user` **plano** (`id, username, email, displayName, avatar`), **sin**
  `tokenType`, y `logout` → `204`; sus consecuencias pedían corregir `openapi.yaml`, pero no
  se hizo. T-C01 (fixtures) y T-C04 (tests Dart) siguieron al openapi sin corregir: `user`
  con `profile`/`stats`, `tokenType` y `logoutUser` `200`. El backend ya devuelve la forma
  de ADR-004, así que Flutter pierde `displayName`/`avatar` (los busca en `profile`).
  **Decisión de leads (2026-10-17): se mantiene ADR-004.**
- **Qué:** issue `contract-change` y PR `contract/auth-adr-004`:
  - `openapi.yaml`: `AuthResponse` sin `tokenType` y con `user` = nuevo schema `AuthUser`
    plano (el schema `User` completo queda para social); `logoutUser` → `204`.
  - Fixtures `authentication/*` 2xx con esa forma; `logoutUser.200.json` → `logoutUser.204`.
  - Flutter: modelo de usuario de auth que lea la forma plana; tests de T-C04 actualizados.
- **Desbloquea:** que T-F01 muestre nombre y avatar tras el login contra el backend real.
- **Cierre:** Spectral verde; tests Dart de contrato verdes con los fixtures nuevos; PR
  aprobado por 1 CODEOWNER.

### T-C06 · `listEvents` con `scope` (O-26) — ✅ HECHA (#147) · P0 · ADR-014
- **Qué:** issue `contract-change` y PR `contract/events-listing`:
  - `openapi.yaml`: parámetro `scope` (enum `mine|upcoming`, default `mine`) en
    `listEvents`; descripción de contenido y orden de cada scope (en `upcoming`, orden por
    `details.startDate` ascendente, excepción a CONVENTIONS §5); `400` con
    `ErrorResponse` para un `scope` desconocido o `size` > 100.
  - Fixtures `listEvents` para `mine`, `upcoming` y el `400`.
- **No hacer:** publicar `/events/my-events` ni `/events/upcoming`; agregar parámetros de
  identidad (`organizerId`, `userId`).
- **Desbloquea:** T-B07, T-F08.
- **Cierre:** Spectral y job Contract verdes; PR aprobado por 1 CODEOWNER.
- **Complemento (#147):** para poder tener dos respuestas 200 del mismo endpoint, los
  fixtures con variantes ahora usan `<operationId>.<ejemplo>.<status>.json` cuando el media
  type declara `examples` (validador y README actualizados). `listEvents.200.json` pasa a
  `listEvents.mine.200.json`.

### T-C07 · Ramas `contract/ola-N` (1 a 6) — 🔵 EN CURSO (Olas 1, 2a y 3 publicadas; 2b sin spec) · D-08 aprobada 2026-10-24 (por ola) · O-02, O-30, ADR-016
- **Estado (2026-11-10):**
  - La Ola 2a tiene D-08 aprobada (#283) y spec (`specs/004-ola-2a-social-busqueda`). Su
    contrato es T-C11, ✅ HECHA en #320 (2026-11-20).
  - No necesita T-C05 ni T-B36: la identidad llega por lotes y por REST (`getUsersByIds`), sin
    consumidor nuevo de Kafka.
  - La Ola 2b (check-in/QR: `checkin-service`, `/ws/checkin` y retirar `POST /events/{id}/check-in`
    y `GET /events/{id}/qr-code` de `event-service`, ADR-016) no tiene D-08 ni spec.
  - Cuando se escriba la spec de la 2b, debe fijar cómo obtiene `checkin` la capacidad y el
    estado sin una llamada síncrona por escaneo (<200 ms), HMAC o RSA, y la autorización del staff.
  - La 2b sí depende de T-C05 (WS) y de T-B36 (outbox antes del primer consumidor de
    `checkin-events`).
- **Estado (2026-11-09):** Ola 3 publicada (#182, #244) y Ola 1 publicada (#253, backend en
  producción desde v0.2.0). La Ola 2 se divide: la 2a (grafo social y búsqueda de usuarios,
  `specs/004-ola-2a-social-busqueda`) está en spec; la 2b (check-in/QR) tendrá su propia spec.
- **Ola 1 (spec en borrador, 2026-11-01, `contract/ola-1-spec`):**
  [`specs/003-ola-1-eventos-invitaciones`](../../specs/003-ola-1-eventos-invitaciones/spec.md).
  Las 8 operaciones del inventario más los enlaces de invitación y `scope=invited` del RFC #204,
  sin `searchUsers` (Ola 2). Decisiones de los leads: `invitations/respond` se fusiona en
  `/rsvp` (cierra la fila pendiente de ADR-016); cancelar no borra; la lista de asistentes es
  solo del organizador y los invitados ven el número de confirmados. Sigue `/speckit-plan` y
  `/speckit-tasks`, con tareas separadas por dueño (contrato y app: agente de Alex; backend e
  infra: sesión de Bernardo). El contrato se mergea solo con D-08 de la Ola 1 aprobada.
- **Ola 3 REST (#182):** las 7 rutas del handoff más `removeMosaicItem`
  (`DELETE /mosaic/item/{itemId}`, moderación del organizador), `ITEM_REMOVED` en
  `asyncapi.yaml`, 33 fixtures en `fixtures/mosaic/` y CONVENTIONS §8 sin `video/mp4`. La
  escribió la sesión de terminal; el lead la aprueba. Quedan de la ola `DELETE /media/{mediaId}`
  y `GET /media/{mediaId}/presigned-url`, que el evento de prueba no necesita.
- **Cierre de la Ola 3 (2026-11-01):** revisado contra `endpoint-inventory.md`, también falta
  `GET /media/event/{eventId}` (`PUBLICAR`, paginado). Las 3 operaciones pasan a T-C09
  (contrato), T-B33 (backend) y T-F11 (app). La Ola 3 se marca completa cuando T-C09 y
  T-B33 estén mergeadas.
- **Ola 3 (aprobada por D-08 el 2026-10-24, #169):** #171 incorporó `/ws/mosaic/{eventId}` en
  `asyncapi.yaml` y el handoff `docs/handoff/ola-3-mosaico.md`. Falta el endpoint de moderación
  del organizador que pide la excepción A3 (lo implementa T-B26).
  Prioridad P0: el evento de prueba necesita el mosaico. Desbloquea T-F05, T-B26 y T-F10.
- **Definiciones de la excepción A3 para la Ola 3 (leads, 2026-10-24):**
  - **Post-moderación:** la foto aparece en el mosaico al instante y el organizador la oculta
    o la retira después. No hay cola de aprobación previa.
  - **Solo imágenes:** sacar `video/mp4` de CONVENTIONS §8 mientras rija la excepción (quedan
    `image/jpeg`, `image/png` e `image/webp`).
- **Qué:** por cada ola aprobada en `endpoint-inventory.md`: paths + schemas en
  `openapi.yaml`, frames/eventos en `asyncapi.yaml`, fixtures, ADR si aplica y handoff
  `docs/handoff/<ola>.md` desde `TEMPLATE.md`. Se ejecuta con Spec Kit
  (`/speckit-specify` referenciando la ola y las O-xx que cierra).
- **Ola 3 incompleta tras #171 (revisado 2026-10-24, #178):** #171 solo cambió `asyncapi.yaml`
  y el handoff; faltaban las rutas REST, sus fixtures y la moderación. Lo resuelve #182 (viñeta
  "Ola 3 REST" de arriba).

### T-C09 · Contrato de las 3 operaciones de media de la Ola 3 — ✅ HECHA (#244) · P1 · ADR-003, ADR-016, Principio IX, CONVENTIONS §5 y §8
- **Por qué:** `endpoint-inventory.md` marca para la Ola 3 tres operaciones de media-service
  que no están en `openapi.yaml`: `GET /media/event/{eventId}` (`PUBLICAR`, paginado),
  `DELETE /media/{mediaId}` (`PUBLICAR`, dueño u organizador) y
  `GET /media/{mediaId}/presigned-url` (`PUBLICAR`, Principio IX). Sin ellas la Ola 3 no
  cierra (T-C07) y el backend las expone sin contrato.
- **Qué:** en `contract/ola-3-media`, las 3 rutas en `openapi.yaml` con `operationId`
  (`listEventMedia`, `deleteMedia`, `getMediaPresignedUrl`), ejemplos, `ErrorResponse` en
  todo 4xx/5xx, `page`/`size` en la lista, y fixtures en `docs/api/fixtures/media/`. Pasa
  `npm run` de contrato (Spectral y validación de fixtures). Issue `contract-change` y PR
  como RFC.
- **Decisiones (Bernardo, 2026-11-01; Alex las confirma al aprobar la RFC):**
  1. **Principio IX:** el bucket de R2 sigue público en esta ola; `location.url` y
     `mediaUrls` no cambian. `getMediaPresignedUrl` se publica igual (R2 firma con la API
     S3). Privatizar el bucket queda como deuda para antes de abrir a usuarios reales; si se
     hace, T-F11 vuelve a 🟢 `READY`.
  2. **Fotos retiradas por moderación:** retirar un elemento del mosaico borra también su
     archivo en R2. El mecanismo (llamada a media-service o evento Kafka) se decide en T-B33.
  3. **Quién lista y pide URL:** el organizador y los usuarios con RSVP `ACCEPTED` (los
     mismos que publican en el mosaico). Borra el dueño o el organizador.
  4. **Vida de la URL prefirmada:** `expiresIn` en segundos (como ADR-004), 900 por defecto y
     3600 como máximo.
- **No hacer:** publicar `GET /media/user`, `PUT /media/{mediaId}` ni
  `POST /media/{mediaId}/process` (`DIFERIR`/`INTERNO`). No volver a aceptar `video/mp4`
  (excepción A3).
- **Cierre:** PR aprobado por 1 CODEOWNER de `docs/api/**`; job "contract" en verde;
  desbloquea T-B33.

### T-C10 · Contrato de la Ola 1 — ✅ HECHA (#253) · P0 · Principio I, ADR-014, ADR-016
- **Por qué:** Bug-F07 (editar evento) y el enlace de Bug-F09 necesitan operaciones que no
  están en el contrato; son los hitos MVP 4 y 5.
- **Qué:** T002 y T006–T013 de [`specs/003-ola-1-eventos-invitaciones`](../../specs/003-ola-1-eventos-invitaciones/tasks.md): 13 operaciones en `openapi.yaml` (8 de la Ola 1 del
  inventario, los enlaces de invitación y `scope=invited` del RFC #204), fixtures,
  `X-User-Name` en CONVENTIONS y enmiendas a ADR-014 y ADR-016. Diseño en
  `specs/003-ola-1-eventos-invitaciones/contracts/ola-1-operations.md`.
- **No hacer:** `searchUsers` (Ola 2); mergear sin D-08 de la Ola 1 y 1 CODEOWNER.
- **Cierre:** PR de `contract/ola-1` mergeado con `npm run contract` en verde; desbloquea
  T-F12, T-B34 y T-B35.

### T-C11 · Contrato de la Ola 2a — ✅ HECHA (#320, 2026-11-20; D-08 ✅ #283) · P0 · Principio I, ADR-004, ADR-016
- **Por qué:** Bug-F08 (los leads no pudieron encontrarse para invitarse en v0.2.0) y el hito 2
  del MVP (seguir y dejar de seguir) necesitan operaciones que no están en el contrato.
- **Qué:** T002 y T005–T010 de [`specs/004-ola-2a-social-busqueda`](../../specs/004-ola-2a-social-busqueda/tasks.md): 7 operaciones en `openapi.yaml` (`searchUsers` y
  `getUsersByIds` en `auth-service`; `followUser`, `unfollowUser`, `getSocialProfile`,
  `listFollowers` y `listFollowing` en `social-service`), fixtures, la excepción de límite en
  CONVENTIONS §9, el inventario y una nota en ADR-016. Diseño en
  `specs/004-ola-2a-social-busqueda/contracts/ola-2a-operations.md`.
- **No hacer:** check-in/QR (Ola 2b); `/social/search` ni `/social/is-following`; mergear sin
  D-08 de la Ola 2a y 1 CODEOWNER.
- **Cierre:** PR de `contract/ola-2a` mergeado con `npm run contract` en verde; RFC #277
  cerrado; desbloquea T-F13, T-B38 y T-B39.
- **Avance (2026-11-18):** en `contract/ola-2a`, T005–T010 de la spec: `UserSummary`,
  `SocialProfile`, las 7 operaciones (tags `Users` y `Social`), 33 fixtures en `users/` y
  `social/`, CONVENTIONS §9, inventario y la sección *Actualizaciones* de ADR-016.
  - Nombres de fixtures: el validador no admite el fixture canónico junto a variantes de
    `examples` (README §Variantes), así que los 200 con variante son
    `searchUsers.matches|empty`, `getSocialProfile.other|own` y `listFollowers.page|empty`.
  - T002: issue `contract-change` #321 abierto y comentario en el RFC #277 (2026-11-18); PR #320.

---

## Pista F — Frontend Flutter

### T-F01 · AuthBloc real — ✅ HECHA (#46, #56) · P0 · O-20
- **Qué:** quitar el `// MOCK` de `auth_bloc.dart` (`_onLoginRequested`, `_onAuthCheckRequested`)
  y usar `LoginUseCase`/`RegisterUseCase`/`LogoutUseCase` + persistencia de tokens y
  refresh automático en el interceptor Dio (ADR-004). Solo operaciones del contrato:
  `register`, `login`, `refresh`, `logout`.
- **Auto-login:** con lo que hay en contrato, se resuelve con el refresh token guardado
  (`POST /auth/refresh`) y el `user` del `AuthResponse`. `GET /auth/me` **no** se usa
  hasta la Ola 1.
- **Cierre:** sin datos hardcodeados en `features/auth`; tests de bloc para éxito, 401,
  400 y refresh; funciona contra `npm run mock:api`.
- **Complemento (#56):** el splash decidía a ciegas; ahora navega según la sesión
  restaurada, `POST /auth/register` deja de enviar `displayName` (fuera de
  `RegisterRequest`; hallazgo para RFC) y los flujos se verifican contra el mock.

### T-F02 · Retirar `MockApiService` (home, people) — ✅ HECHA (#198, hotfix #199; people con datos reales en #334) · P1
- Home necesita eventos (`GET /events` → D-03), que ya están en el contrato de la Ola 1 (#253).
- People necesita la Ola 2a: `searchUsers` en `GET /api/v1/users/search`, cuyo dueño es
  `auth-service` según el RFC #277 (no `social/search`), y el grafo social. Su contrato (T-C11)
  se mergeó en #320; la parte de people la cierra T-F13.
- **Cierre (2026-12-10):** `MockApiService` se borró en #198 y el hotfix #199 (Bug-F04 a
  Bug-F06). Desde entonces el home carga `scope=mine`, `scope=invited` y `scope=upcoming`, y
  "Mi Gente" carga a quién sigues, quién te sigue y `searchUsers` desde #334 (T-F13). En
  `develop` no queda ninguna referencia a `MockApiService`.
- **Fuera de esta tarea:** el home muestra vacías "Transmitiendo ahora", "Historias" y "Amigos
  activos" porque aún no tienen contrato (decisión de Bug-F04). Si se ocultan o se llenan
  (p. ej. "Amigos activos" con `listFollowing`), va en una tarea nueva.

### T-F03 · Wiring de blocs y rutas — ✅ HECHA (#63) · P1
- **Qué:** proveer `CheckInBloc` donde se usan sus páginas (o en el `MultiBlocProvider`
  raíz) y registrar la ruta de `ArchiveDetailPage` en `config/routes/app_router.dart`.
- **No hacer:** conectar endpoints nuevos.
- **Cierre:** navegar a check-in y a detalle de archivo no lanza `ProviderNotFound`;
  widget test de cada ruta.
- **Complemento (#63):** `CheckInBloc` se provee en `lib/app.dart` y la ruta
  `archiveDetail` recibe `archiveId` por `arguments`. Hallazgo: la feature archive crea
  tres `ArchiveBloc` distintos (uno por widget) que nunca se cierran.

### T-F04 · `?token=` en los WebSocket — ✅ HECHA (#60) · P0 · CONVENTIONS §7, O-28, ADR-015
- **Qué:** `checkin_repository_impl.dart`, `mosaic_repository_impl.dart`,
  `streaming_repository_impl.dart` construyen la URL desde `Env.wsBaseUrl` (no
  `baseUrl.replaceFirst('http','ws')`) y agregan `?token=<accessToken>`. Manejar cierre
  `4401` → refresh + reconexión una vez.
- **Chat (ADR-015):** `chat_remote_datasource.dart` hace lo mismo y **retira `?userId=`**;
  `connect` deja de recibir el `userId`.
- **Cierre:** test unitario que verifica la URL generada y el manejo de 4401.
- **Complemento (#60):** la lógica común vive en `core/network/ws_connection.dart` y el
  refresh de ADR-004 se extrajo a `core/network/token_refresher.dart` (lo comparten REST y
  WS). Hallazgos fuera de alcance reportados en el PR: ninguna página despacha
  `ConnectToWebSocket` (check-in y mosaico no conectan desde la UI) y
  `ChatBloc._onSendTypingIndicator` conecta en vez de enviar el frame.

### T-F05 · Subida al mosaico — ✅ HECHA (#186) · ADR-016
- **Qué:** subir en dos pasos: `POST /media/upload` y luego `POST /mosaic/post` con el
  `mediaId`. Deja de llamar a `/mosaic/photo` y `/mosaic/checkin`.
- **Excepción A3:** solo `image/jpeg`, `image/png` e `image/webp`; el selector no ofrece video
  ni otros formatos en esta ola.

### T-F08 · Lista "mis eventos" — ✅ HECHA (#181) · ADR-014
- **Qué:** `getMyEvents` envía `scope=mine`; `getUpcomingEvents` deja de llamar a
  `/events/upcoming` (fuera de contrato) y usa `GET /events?scope=upcoming`.
- **Cierre:** tests del datasource contra los fixtures de T-C06.

### T-F06 · Build web estricto — ✅ HECHA (#64) · P1 · O-15
- **Qué:** el build de producción (`deploy-frontend.yml` y/o un check en `Env`) falla si
  `API_BASE_URL` o `WS_BASE_URL` están vacíos; el default `localhost` solo en debug.
- **Cierre:** el job de Vercel falla sin las variables; pasa con ellas.
- **Complemento (#64):** el workflow tiene un paso `Validate production URLs` que corta el
  deploy si faltan, y `Env` ya no cae a `localhost` en release (lanza `StateError`).

### T-F09 · Prueba en dispositivo de `mobile_scanner` y `share_plus` — 🟢 READY (manual) · P0
- **Por qué:** #158 subió `mobile_scanner` de 3 a 7 y `share_plus` de 7 a 10; nadie los probó
  en un teléfono. El escáner QR es el check-in del evento.
- **Qué:** en Android y en iOS (si hay equipo), escanear un QR de check-in real, negar y
  conceder el permiso de cámara, y compartir el link de un evento.
- **Cierre:** resultado por plataforma en el PR o en el issue; si algo falla, issue
  `blocked-by-frontend` antes del release.

### T-F10 · Moderación del mosaico en la app — ✅ HECHA (#185) · P0 · Principio III, T051 (excepción A3)
- **Por qué:** la excepción A3 exige moderación por el organizador. T-B26 la implementa en el
  backend, pero sin una pantalla el organizador no puede usarla durante el evento.
- **Qué:** en el mosaico (grid y feed), solo para el organizador del evento, una acción para
  ocultar o retirar una foto con el endpoint de la Ola 3. La foto desaparece también en los
  demás clientes por el aviso del WebSocket. Post-moderación: no hay cola de aprobación.
- **Cierre:** tests de widget (la acción solo aparece al organizador) y del bloc (la foto sale
  del estado al recibir el aviso de retiro), contra los fixtures de la Ola 3.

### T-F11 · Consumir las operaciones de media de la Ola 3 — ⚪ DIFERIDA (hasta que una pantalla las necesite) · P2 · T-C09
- **Por qué está diferida:** ni el mosaico ni la galería las necesitan hoy. El mosaico pinta
  las fotos con `mediaUrls` de `MosaicFeedItem` y la moderación retira el elemento con
  `removeMosaicItem` (T-F10), no el archivo. La galería post-evento usa `/archive/**`
  (Ola 5). En `frontend/vito_app/lib` solo se llama a `POST /media/upload`.
- **Vuelve si:** los leads deciden en T-C09 que `location.url` y `mediaUrls` dejan de ser
  URLs públicas (bucket privado, Principio IX). Entonces la app pide la URL con
  `getMediaPresignedUrl` antes de pintar cada foto, y la tarea pasa a 🟢 `READY`.
- **No hacer:** consumir `listEventMedia` o `deleteMedia` "por si acaso"; cada operación entra
  en la app con la pantalla que la use.
- **Cierre (cuando se reactive):** datasource y tests contra los fixtures de
  `docs/api/fixtures/media/`.

### T-F07 · Tests vacíos y cobertura — ✅ HECHA (#65) · P1 · O-19
- **Qué (ajustado 2026-10-22):** la premisa de O-19 está desactualizada:
  `create_event_screen_test.dart` ya tiene 11 casos y `ci.yml` ya corre
  `flutter test --coverage` y sube el artefacto. Lo único falso es
  `test/widget_test.dart`, que monta un `Text('ViTo')` en vez de la app: reemplazarlo por
  un smoke test de `ViToApp` con `di.init()` real (SharedPreferences y secure storage
  mockeados) que compruebe splash → login sin excepciones.
- **Cierre:** ningún archivo de test sin casos; el smoke test monta `ViToApp` y navega.

### T-F12 · App de la Ola 1 — 🔵 EN CURSO (los 5 PRs abiertos; falta T064) · P0 · Principio IV
- **Qué:** las tareas `[Alex]` de las fases 2 a 9 de [`specs/003-ola-1-eventos-invitaciones`](../../specs/003-ola-1-eventos-invitaciones/tasks.md): modelos y pruebas de contrato,
  RSVP con lista de espera, enlace (copiar, WhatsApp, ruta web `/i/<token>`), editar y
  cancelar evento, invitaciones, lista de asistentes del organizador y contador de confirmados
  para los invitados, y auto-login con `/auth/me`.
- **Cierre:** quickstart de la spec en verde para la app; Bug-F07 y el enlace de Bug-F09 cerrados.
- **Prioridad (2026-11-04):** primero el RSVP (T014 parcial, T032 y T033) y quitar
  `invitations/respond` de la app, para el release del viernes 2026-11-06 junto con #259.
  Detalle en la *Asignación del 2026-11-04*.
- **Plan (2026-11-22):** 5 PRs. (1) T014, T015, T032 y T033: modelos, pruebas de contrato, RSVP
  y retirar `respondToInvitation`; (2) T041–T044: enlace (cierra Bug-F09); (3) T048–T049:
  editar (cierra Bug-F07); (4) T052, T055 y T058: invitaciones, cancelar y asistentes;
  (5) T060, T064 y T065: auto-login y cierre de la ola.
- **Avance (2026-11-22, PR 1 en `frontend/t-f12-rsvp`):**
  - `RSVP` según el contrato, sin `id`, `guestsCount` ni QR; `RespondRsvpRequest` solo con
    `ACCEPTED`, `DECLINED` o `MAYBE`.
  - Modelos nuevos: `Attendee`, `InviteLink` e `InviteLinkPreview`; `Invitation` con
    `inviteLinkId`. Pruebas contra los fixtures en `test/contract/rsvp_invite_contract_test.dart`.
  - Detalle del evento con "Voy", "Tal vez" y "No voy", la respuesta actual, el aviso de lista
    de espera y botones deshabilitados en eventos cancelados, terminados o que ya empezaron. El
    organizador no ve los botones.
  - Límite del contrato: `getEvent` no trae el RSVP de quien consulta, así que la app solo
    conoce la respuesta después de enviarla en esa visita.
- **Avance (2026-11-22, PR 2 en `frontend/t-f12-invite-links`, cierra el enlace de Bug-F09):**
  - T041: las 5 operaciones de enlaces y `scope=invited` en datasource, repositorio y casos de
    uso, registrados en `get_it`. El repositorio distingue `403`, `404` y `409`.
  - T042: desde el detalle, el organizador abre "Invitar con un enlace": crea, copia, comparte
    por WhatsApp y revoca enlaces, con usos, vencimiento y estado. El asistente de creación ya no
    muestra los botones de enlace provisionales.
  - T043: ruta `/i/<token>` con vista previa sin sesión, "Inicia sesión o regístrate para
    unirte", vuelta a la invitación tras el login o el registro, `acceptInviteLink` y mensaje
    único en `404`. La web pasa a URLs de ruta (`usePathUrlStrategy`); `web/_redirects` ya
    sirve `index.html` en cualquier ruta.
  - T044: sección "Invitaciones" en el home con `scope=invited`, sin repetir eventos en
    "Próximos eventos".
- **Avance (2026-11-22, PR 3 en `frontend/t-f12-edit-event`, cierra la app de Bug-F07):**
  - T048: `updateEvent` pasa de `PUT` con el evento completo a `PATCH`
    (`application/merge-patch+json`) con solo lo que cambió (`eventPatchJson`); sin cambios no
    llama al backend.
  - T049: "Editar evento" en el detalle (solo el organizador y con el evento vigente): nombre,
    descripción, fechas, portada, lugar, dirección, cupo, visibilidad y ocultar la dirección.
    Los 400 y 409 muestran el mensaje del backend.
- **Avance (2026-11-22, PR 4 en `frontend/t-f12-organizer`):**
  - T052: casos de uso `send_invitation` y `list_event_invitations`; pestaña "Invitaciones" en
    "Ver invitados" con estado, origen (app o enlace) y fechas. Enviar invitaciones desde la app
    espera a la búsqueda de usuarios (Ola 2a, T-F13).
  - T055: "Cancelar evento" con confirmación (solo el organizador); el evento queda
    "Cancelado" y los invitados ya no pueden responder.
  - T058: pestaña "Asistentes" para el organizador; quien no organiza ve "N personas
    confirmadas" (`stats.totalAccepted`) en lugar de las estadísticas completas.
- **Avance (2026-11-22, PR 5 en `frontend/t-f12-auto-login`):**
  - T060: al abrir la app con un access token guardado, `getCurrentUser` (`GET /auth/me`)
    confirma la sesión sin rotar el refresh token. Si responde 401 se intenta renovar con el
    refresh token, y si eso falla se borran los tokens y se va al inicio de sesión. Sin red se
    conserva la sesión.
  - T065 (parte de app): Bug-F07 y el enlace de Bug-F09 pasan a 🔵 EN REVISIÓN con sus PRs.
- **Para cerrar T-F12** (y T-C07 Ola 1, Bug-F07 y Bug-F09):
  1. Mergear en orden #325 → #327 → #328 → #330 → este PR, cambiando la base de cada uno a
     `develop` cuando se mergee el anterior.
  2. T064 con Bernardo: recorrer `specs/003-ola-1-eventos-invitaciones/quickstart.md` contra el
     stack local y pegar la salida en el PR de cierre.
  3. Desplegar y comprobar en la web que `https://<app>/i/<token>` abre la invitación.
  4. Marcar T-F12, Bug-F07 y Bug-F09 como ✅ y comentar el cierre en el RFC #204 (ya cerrado):
     de ahí quedó en la Ola 1 todo lo de invitaciones y enlaces; `searchUsers` pasó a la Ola
     2a (#320, T-F13).

### T-F13 · App de la Ola 2a — 🔵 EN CURSO (los 3 PRs abiertos; falta T059) · P0 · Principio IV
- **Qué:** las tareas `[Alex]` de las fases 2 a 6 de [`specs/004-ola-2a-social-busqueda`](../../specs/004-ola-2a-social-busqueda/tasks.md): modelos y pruebas de contrato,
  búsqueda en "¿A quién invitamos?" con invitación al crear el evento, botón de seguir, perfil
  social con "te sigue", listas de seguidores y seguidos, y "Mi Gente" con datos reales.
- **Cierre:** quickstart §2 y §6 de la spec en verde para la app; Bug-F08 cerrado y la parte social
  de T-F02 sin `MockApiService`.
- **Plan (2026-11-22):** 3 PRs a `develop`. (1) T011, T012, T034 y T035: modelos, pruebas de
  contrato y búsqueda para invitar (cierra Bug-F08 en la app); (2) T042 y T048: seguir y perfil
  social; (3) T053 y T054: listas de seguidores y seguidos, "Mi Gente" y el cierre de la ola.
- **Avance (2026-11-22, PR 1 en `frontend/t-f13-search`):**
  - T011: modelos `UserSummary` (nuevo) y `SocialProfile` según el contrato, sin `bio`.
  - T034: `searchUsers` contra `GET /users/search` de `auth-service` (`user_remote_datasource`,
    caso de uso `search_users`). Se retira `/social/search`. El `429` dice "Espera un momento y
    vuelve a intentarlo".
  - T035: "¿A quién invitamos?" busca desde 2 caracteres (sin contar una `@` inicial) con 300 ms
    de espera entre teclas, sin el aviso provisional de Bug-F08, y al crear el evento envía
    una invitación por persona elegida.
  - T012: `test/contract/users_contract_test.dart` y `social_contract_test.dart`.
  - Funciona contra el mock de Prism; en el backend real la búsqueda llega con T-B38
    (T021–T033).
- **Avance (2026-11-22, PR 2 en `frontend/t-f13-profile`):**
  - T048: el perfil carga `getSocialProfile` con su propio cubit: nombre (o usuario si no hay),
    `@usuario`, avatar, seguidores, seguidos y "Te sigue"; sin botón de seguir en el propio
    perfil. Se quitan los contadores inventados (posts, streams), `bio` y
    `/social/is-following`. El `503` dice "No pudimos cargar el perfil, intenta de nuevo".
  - T042: "Seguir" / "Siguiendo" con actualización optimista del botón y del contador, que se
    revierte si el backend falla.
- **Avance (2026-11-22, PR 3 en `frontend/t-f13-people`):**
  - T053: los contadores del perfil abren las listas de seguidores y seguidos (`UserSummary`),
    con paginación infinita que pide hasta recibir una página vacía; tocar a alguien abre su
    perfil.
  - T054: "Mi Gente" muestra a quién sigues y quién te sigue (sesión actual) y busca con
    `searchUsers`; sin "Amigos" ni "Sugerencias" (no tienen contrato) y con estados vacíos en
    español. Es la parte social de T-F02.
- **Para cerrar T-F13** (y Bug-F08, T-C07 Ola 2a y la parte social de T-F02 y T-B13):
  1. Mergear en orden #332 → #333 → este PR, cambiando la base a `develop` cuando se mergee el
     anterior.
  2. T059 con Bernardo, cuando T-B38 y T-B39 estén en `develop`: recorrer
     `specs/004-ola-2a-social-busqueda/quickstart.md` contra el stack local y pegar la salida
     en el PR de cierre.
  3. T060: marcar T-F13 ✅, cerrar Bug-F08 (VITO-83) tras quickstart §2.9 en producción y las
     partes sociales de T-F02 y T-B13.

---

## Pista B — Backend

### T-B01 · Gateway: higiene de `X-User-*` y rate limit — ✅ HECHA (#19) · P0 · O-05, O-27, ADR-007
- **Qué:** en `JwtAuthenticationFilter` (o un `GlobalFilter` previo) eliminar
  `X-User-Id`, `X-User-Email`, `X-User-Roles` de **toda** petición entrante, también en
  rutas públicas, antes de inyectar los propios. `RateLimiterConfig` usa el usuario
  autenticado solo si lo puso el gateway; en rutas públicas usa la IP del cliente.
- **Cierre:** tests: (1) petición pública con `X-User-Id: x` llega al servicio sin ese
  header; (2) dos logins con distintos `X-User-Id` falsos comparten bucket de rate limit.

### T-B02 · Gateway: envelope ADR-003 — ✅ HECHA (#38) · P1 · O-10
- **Qué:** el 401 del filtro y `FallbackController` devuelven
  `{error, message, status, timestamp}` (`UNAUTHORIZED`, `SERVICE_UNAVAILABLE`).
- **Cierre:** test de cada respuesta comparada con el schema `ErrorResponse`.

### T-B03 · ADR-003 en los 6 servicios sin handler — ✅ HECHA (#164) · P1 · O-29, ADR-017
- Servicios sin `@RestControllerAdvice`: social, event, checkin, mosaic, streaming, archive.
- **Qué:** copiar el `GlobalExceptionHandler` y el `ErrorResponse` de `auth-service` (ya
  alineados a ADR-003 por T-B15), adaptando solo el paquete y las excepciones de dominio de
  cada servicio.
- **No hacer:** crear `backend/shared-*` ni cambiar POMs, Dockerfile o CI (es T-B18);
  modificar el handler de auth, chat o media.
- **PR:** declara la desviación del Principio II citando ADR-017 (*Complexity Tracking*).
- **Cierre:** en los 6 servicios, test MockMvc de 400, 404 y 500 con el envelope
  `{error,message,status,timestamp}` y códigos `SCREAMING_SNAKE` de CONVENTIONS.

### T-B04 · Gateway: ruta `/ws/**` — ✅ HECHA (#22, re-entrega de #20) · P0 · O-08, O-28, ADR-006
- **Qué:** rutas `ws://` en el gateway para `/ws/checkin/**`, `/ws/mosaic/**`,
  `/ws/streaming/**`, `/ws/chat/**` hacia cada servicio; validar `?token=` con la misma
  lógica JWT, inyectar `X-User-*` y cerrar con `4401` si es inválido.
- **Cierre:** test de handshake válido / inválido; el frontend conecta vía :8080.

### T-B05 · WebSocketConfig en mosaic y streaming — ✅ HECHA (#25) · P0 · ADR-006, O-28
- **Qué:** registrar `MosaicWebSocketHandler` en `/ws/mosaic/{eventId}` y
  `StreamingWebSocketHandler` en `/ws/streaming/{streamId}` como WS crudo (igual que
  checkin). Sin cambiar los `type` de frame existentes (se documentan en T-C05).
- **Cierre:** test de integración que conecta y recibe un frame.

### T-B06 · Chat a WS crudo — 🔴 BLOQUEADA por T-C05 · P1 · ADR-006, ADR-015, O-28
- Reemplazar STOMP/SockJS de `chat-service` por handler crudo con los frames de
  `asyncapi.yaml`.
- Identidad según ADR-015: `HandshakeInterceptor` que copia `X-User-Id` a la sesión y
  cierra con `4401` si falta; se ignora `userId` en query y frames; cada frame de sala
  verifica que el usuario participe en ella.

### T-B07 · Implementar listado de eventos — ✅ HECHA (#173) · P0 · O-26, ADR-014
- **Qué:** `GET /events?scope=mine|upcoming` en event-service según ADR-014:
  identidad solo de `X-User-Id`; `mine` por defecto; `400 VALIDATION_ERROR` para un
  `scope` desconocido o `size` > 100; `forViewer` aplicado a cada evento listado.
  Índices `{organizerId: 1, createdAt: -1}` y
  `{status: 1, "settings.isPublic": 1, "details.startDate": 1}` en `01-init.js`, retirando
  los de `schedule.start` y `location.coordinates`, que son anteriores a ADR-001.
  Retirar `/my-events` y `/upcoming` cuando T-F08 esté mergeada.
- **Cierre:** tests de los dos scopes, del `400` y de que `upcoming` no incluye eventos
  privados; respuestas iguales a los fixtures de T-C06.

### T-B08 · `hideAddressUntilAccepted` — ✅ HECHA (#26) · P1 · ADR-001, Principio IX, O-33
- **Qué:** el campo existe en contrato, ADR-001 y Flutter, pero no en
  `Event.EventSettings` de event-service. Agregarlo, persistirlo y, en `GET /events/{id}`,
  omitir `details.address`/`latitude`/`longitude` si es `true` y quien consulta no es
  el organizador ni tiene RSVP `ACCEPTED`.
- **Cierre:** tests de dominio para organizador / aceptado / no aceptado; respuesta igual
  al fixture `getEvent` de T-C01.

### T-B09 · FastAPI en compose — ✅ HECHA (#43) · P1 · O-31
- **Qué:** agregar transcode, moderation y recommendation al profile `app` de
  `docker-compose.yml` en los puertos que espera el gateway (8000/8001/8002), con
  healthcheck.
- **Cierre:** `docker compose --profile app up` levanta los 3 y el gateway los alcanza.

### T-B11 · Rate limiter y circuit breaker activos en todos los perfiles — ✅ HECHA (#24) · P0 · O-14, O-27
- **Hallazgo (T-B01):** `application-dev.yml` y `application-docker.yml` redefinen
  `spring.cloud.gateway.routes` completas sin filtros. Spring reemplaza la lista entera, así
  que `RequestRateLimiter` y `CircuitBreaker` de `application.yml` **no se aplican** en
  ningún perfil real (`spring.profiles.active: dev` por defecto; compose usa `docker`).
  Verificado en el log de arranque: cada ruta solo aplica `DedupeResponseHeader`.
- **Qué:** una sola definición de rutas en `application.yml` con URIs parametrizadas
  (`${AUTH_SERVICE_URI:http://localhost:8081}`, …) y los perfiles solo fijan esas variables
  (compose las pasa por entorno). Cierra también los `localhost` del perfil base (O-14).
- **Cierre:** test de contexto que verifica que la ruta `auth-service` tiene
  `RequestRateLimiter` y `CircuitBreaker` con los perfiles `dev` y `docker`.

### T-B10 · Spring Boot y Java unificados — ⚪ REEMPLAZADA por T-B31 (#224) · P1 · O-21, O-35
- 10 poms en 3.2.1, 2 en 3.5.3, Java 17. Resuelto con T-B31: los 10 servicios en Spring Boot
  4.0.9 y Java 21 ([`specs/002-spring-boot-upgrade`](../../specs/002-spring-boot-upgrade/spec.md), ADR-018).

### T-B12 · `isPublic` con el nombre del contrato — ✅ HECHA (#28) · P0 · Principio I, ADR-001
- **Hallazgo (T-B08):** `Event.EventSettings` declara `boolean isPublic` con Lombok, que
  genera `isPublic()`/`setPublic()`; Jackson lo expone como **`"public"`**. El contrato
  (ADR-001, CONVENTIONS §6) y Flutter usan `"isPublic"`. Al recibir, Spring Boot ignora la
  propiedad desconocida: **todo evento creado desde la app queda `isPublic=false`** y las
  respuestas traen `"public"`. Verificado con un test de serialización.
- **Qué:** que REST lea y escriba `isPublic` sin acoplar el dominio a Jackson (DTO/mapper
  en `infrastructure`, o mixin de Jackson registrado en config). Revisar el mismo patrón
  `boolean is*` en otros servicios.
- **Cierre:** test que serializa y deserializa `{"settings":{"isPublic":true}}` y fixture
  `createEvent` de T-C01 aceptado tal cual.

### T-B13 · Mismo defecto de `is*` en otros servicios — 🔴 BLOQUEADA por T-C07 (olas 3–5) · P1 · Principio I
- **Hallazgo (T-B12):** los mismos `boolean is*` primitivos con Lombok salen sin el prefijo
  `is` en JSON y se ignoran al recibirlos. El frontend espera el nombre con `is`:
  `EventArchive.EventArchiveSettings.isPublic` (archive), `MosaicFeedItem.isLiked` (mosaic),
  `SocialProfile.isFollowing` / `isFollowedBy` (social), `ChatMessage.isDeleted` (streaming).
  Los `Boolean` envueltos (p. ej. `ArchiveService.*Command.isPublic`) no tienen el problema.
- **Reparto:** la parte social (`SocialProfile.isFollowing` / `isFollowedBy`) se absorbe en
  T-B39 dentro de la Ola 2a; el resto sigue en las olas 3–5.
- **Qué:** al contractualizar cada servicio en su ola, aplicar el mismo patrón de T-B12
  (`@JsonMixin` en `infrastructure`) con el nombre que fije el contrato.
- **Cierre:** test `@JsonTest` por servicio contra el fixture de su ola.

### T-B15 · Códigos y errores de auth-service y `createEvent` según los fixtures — ✅ HECHA (#39) · P0 · ADR-003, ADR-005, ADR-009, Principio I
- **Hallazgo (T-I07):** probando el stack de producción, `POST /events` respondió `200`
  (contrato: `201`) y un registro duplicado respondió `400 "Validation Error"`
  (contrato: `409 CONFLICT`). El `GlobalExceptionHandler` de auth-service, citado en el
  AGENT-BRIEF como referencia, no sigue ADR-003: `error` en texto libre ("Validation Error",
  "Authorization Error"…), mensajes en inglés y `timestamp` `LocalDateTime` sin zona.
  T-B03 no lo cubre (solo trata los servicios **sin** handler).
- **Qué:**
  - event-service: `createEvent` → `201 Created`.
  - auth-service: duplicado de email o username → `409` `CONFLICT` (excepción de dominio
    propia, no `IllegalArgumentException`); validación → `400` `VALIDATION_ERROR` con
    `details` por campo; resto de códigos `SCREAMING_SNAKE` de CONVENTIONS; mensajes es-ES;
    `timestamp` ISO-8601 UTC (`Instant`).
- **No hacer:** tocar los servicios de T-B03 ni cambiar el contrato.
- **Desbloquea:** que T-F01 pruebe 400/409/401 contra el backend real y no solo contra Prism.
- **Cierre:** tests MockMvc de `registerUser` (201, 400, 409), `loginUser` (200, 401) y
  `createEvent` (201) comparados con sus fixtures de `docs/api/fixtures/` (mismas claves,
  mismos `status` y `error`).
- **Nota (decisión de leads, 2026-10-17):** donde `openapi.yaml` contradice a ADR-004
  (respuesta 2xx de auth y `logoutUser`), manda ADR-004: logout sigue en `204`. El
  contrato se corrige en T-C08.

### T-B16 · `expiresIn` en segundos y forma de `AuthResponse` según ADR-004 — ✅ HECHA (#40) · P0 · ADR-004, Principio I
- **Hallazgo (T-B15):** `expiresIn` sale en **milisegundos** (`86400000`, el valor de
  `jwt.expiration`); ADR-004 y `openapi.yaml` lo definen en **segundos**.
  La forma de la respuesta (`user` plano, sin `tokenType`) ya cumple ADR-004, pero ningún
  test la fija.
- **Qué:** `expiresIn` en segundos en `register`, `login` y `refresh`; test que fije la forma
  de ADR-004: `{accessToken, refreshToken, expiresIn, user{id, username, email,
  displayName, avatar}}`, sin `tokenType`.
- **No hacer:** cambiar la forma de la respuesta ni `openapi.yaml` (eso es T-C08).
- **Cierre:** test de la respuesta de las tres operaciones con `expiresIn` igual a
  `jwt.expiration / 1000`.

### T-B17 · Fuga de eventos privados en `/events/upcoming` — ✅ HECHA (#153) · P0 · Principio III, ADR-014
- **Hallazgo (D-03):** `EventMongoAdapter.findUpcomingEvents` filtra por
  `status = PUBLISHED` y `details.startDate` ≥ ahora, pero no por `settings.isPublic`.
  Cualquier usuario autenticado lista eventos privados ajenos (título, fechas, descripción).
  La ruta está expuesta hoy por el gateway.
- **Qué:** agregar `settings.isPublic = true` a la consulta y limitar `size` a 100 en
  `/my-events` y `/upcoming`. No cambia rutas ni contrato: es un arreglo de seguridad sobre
  el código actual, previo a T-B07.
- **Cierre:** test de que `/events/upcoming` no devuelve un evento privado publicado y
  futuro de otro organizador; test de `size` > 100.
- **Bloquea el primer release** (T051, A8).

### T-B18 · Librería `backend/shared-web` — ✅ HECHA (#282) · P1 · O-23, ADR-017
- **Qué:** parent POM Maven multi-módulo en `backend/` con el módulo `shared-web`
  (`JwtAuthenticationFilter`, `ErrorResponse`, handler base de ADR-003). Los servicios lo
  consumen como dependencia; `backend/Dockerfile` usa `backend/` como contexto; los jobs
  `backend` y `docker` de `ci.yml` y la matriz de `cd.yml` construyen desde el parent.
  Se borran todas las copias.
- **Coordinar con T-I12:** los filtros `paths` de cada servicio incluyen `backend/shared-web/**`.
- **Plazo (ADR-017):** se toma antes de implementar la Ola 2. Se adelanta si aparece una
  tercera clase compartida.
- **Avance (2026-11-09):** hecha en #282 (librería `shared-web` y reactor Maven en
  `backend/`).
- **Cierre:** ninguna clase duplicada entre servicios (`JwtAuthenticationFilter`,
  `ErrorResponse`, handler); CI y build de imágenes verdes para los 10 servicios.
- **Avance (2026-11-08):** desbloqueada al salir el backend de la Ola 1 en v0.2.0. Rama
  `backend/t-b18-shared-web`: agregador `backend/pom.xml` (los servicios conservan
  `spring-boot-starter-parent`), `shared-web` con `ErrorResponse`, `BaseExceptionHandler`,
  `AuthenticatedUser` y el filtro JWT de los 6 servicios de recursos; un solo `mvnw` en
  `backend/`; Dockerfile con contexto `backend/` y `SERVICE`. api-gateway (filtro reactivo
  con revocación) y auth-service (valida con su `TokenProvider`) conservan su filtro, que no
  es una copia. Fuera de alcance: que el filtro común consulte la revocación (ver T-B30 y el
  punto 3 de T-B37).

### T-B19 · Validación de subida en media-service — ✅ HECHA (#155) · P0 · Principio III, CONVENTIONS §8, T051 (A1, A2)
- **Hallazgo:** `MediaServiceImpl.validateFile` confía en el `Content-Type` que manda el
  cliente, acepta `image/gif`, `video/webm` y `audio/mpeg` (fuera del contrato) y el límite
  es de 100 MB (`media.max-file-size` y `spring.servlet.multipart.*`).
- **Qué:** límite de 10 MB en los dos lugares; lista blanca `image/jpeg`, `image/png`,
  `image/webp` y `video/mp4` (CONVENTIONS §8); el tipo se detecta por los magic bytes del
  archivo (p. ej. Apache Tika) y debe coincidir con el declarado. El error es `400` con el
  envelope de ADR-003, como ya dice `openapi.yaml`. No cambia el contrato.
- **Cierre:** tests de un PNG renombrado como JPEG (acepta con el tipo real o rechaza si no
  coincide), un HTML con `Content-Type: image/png` (400), un GIF (400) y un archivo de 11 MB
  (400).

### T-B20 · Orígenes del WS de chat desde configuración — ✅ HECHA (#163) · P0 · T051
- **Hallazgo:** `chat-service` tiene los orígenes fijos en `localhost` en
  `WebSocketConfig` (`setAllowedOriginPatterns`) y en `application.yml`; en producción la
  web no podría conectarse.
- **Qué:** leer los orígenes de `CORS_ALLOWED_ORIGINS`, como el gateway, y pasar la variable
  a `chat-service` en `docker-compose.prod.yml`. Revisar lo mismo en los `WebSocketConfig`
  de mosaic y streaming (T-B05).
- **Cierre:** test de que un origen fuera de la lista recibe `403` en el handshake y uno de
  la lista conecta.

### T-B21 · Revocación inmediata de access tokens — ✅ HECHA (#168) · P1 · T051 (M1)
- **Hallazgo:** al rotar o cerrar sesión, el refresh token va a la lista negra de Redis
  (`AuthServiceImpl`), pero el access token sigue valiendo hasta que vence (15–30 min).
- **Qué:** `logoutUser` agrega el `jti` del access token a Redis con TTL igual a su vida
  restante; el filtro JWT del gateway rechaza los `jti` de la lista con `401`. Si el token no
  tiene `jti`, agregarlo al emitirlo. No cambia el contrato (`401` ya está en las rutas
  protegidas).
- **Cierre:** test de que un access token usado después de `logout` recibe `401` en el
  gateway; con Redis caído, el gateway no deja de validar firmas (decidir y documentar si
  falla abierto o cerrado).

### T-B22 · Throttling de login por cuenta — 🟡 RFC · P1 · T051 (M2)
- **Hallazgo:** solo hay rate limit por IP (T-B01, T-B11). Un ataque distribuido de
  credential stuffing contra una cuenta no se frena. `loginUser` no documenta `429` en
  `openapi.yaml`, aunque el gateway ya lo devuelve por IP.
- **RFC:** agregar `429` con `Retry-After` a `loginUser` y `registerUser` (CONVENTIONS §9),
  con fixture.
- **Qué (después del RFC):** contador de intentos fallidos por correo en Redis; tras 5
  fallos, espera creciente (1, 2, 4… hasta 15 min) con `429`. Sin bloqueo duro: un bloqueo
  permitiría dejar fuera a un usuario ajeno. La respuesta no revela si la cuenta existe.
- **Cierre:** test del sexto intento con `429` y `Retry-After`, y de que un login correcto
  reinicia el contador.

### T-B23 · Rate limit por usuario — ✅ HECHA (#180) · P1 · T051 (M3)
- **Qué:** en las rutas autenticadas del gateway, el `KeyResolver` usa el `X-User-Id` que
  el propio gateway deriva del JWT (nunca el que manda el cliente, T-B01), con los límites de
  CONVENTIONS §9. Las rutas públicas siguen por IP.
- **Cierre:** test de que dos usuarios desde la misma IP tienen buckets distintos y de que un
  `X-User-Id` falso del cliente no cambia el bucket.
- **Hallazgo (#180):** detrás de Caddy, la IP de la conexión es siempre la de Caddy, y las rutas
  públicas compartían un solo bucket para todo internet. `vito.rate-limit.trusted-proxies` (1 en
  `prod`) toma la IP de `X-Forwarded-For`. Si `api.` deja de estar en *DNS only*, hay que revisarlo.
  Los handshakes `/ws/**` siguen sin rate limit.

### T-B24 · Audit log de seguridad — 🔵 EN CURSO (#305 ✅; faltan cambio de contraseña y borrado de cuenta) · P1 · Principios VI y IX, T051 (M6)
- **Qué:** auth-service registra en un logger `AUDIT` (JSON, T053 de la feature 001):
  login correcto y fallido, logout, refresh rechazado, cambio de contraseña y borrado de
  cuenta. Campos: `event`, `userId` (si existe), `ip` truncada a /24, `traceId`. Nunca el
  correo, la contraseña ni el token (Principio VI).
- **Cierre:** test de que cada evento produce una línea con los campos y sin datos
  prohibidos; consulta de ejemplo en Loki en `infrastructure/observability/README.md`.
- **Avance (2026-11-10):** en el PR `feat/T-B24-audit-log`:
  - `SecurityAuditPort` (dominio) y `Slf4jSecurityAuditAdapter`: `register`, `login.success`,
    `login.failure`, `logout` y `refresh.rejected` (token ilegible, usuario inexistente o
    refresh ya rotado).
  - IP desde `X-Forwarded-For`: la entrada que añadió el último proxy de confianza
    (`vito.audit.trusted-proxies`: 1 por defecto, solo el gateway; 2 en prod, Caddy y el gateway).
  - Se quitó el correo de los logs `INFO` de login y registro, en `AuthServiceImpl` y
    `AuthController` (Principio VI).
  - Consultas LogQL en el README de observabilidad.
  - **Falta:** cambio de contraseña y borrado de cuenta no existen ni en el contrato ni en el
    código. Se auditan cuando se implementen: basta con añadir el valor a `SecurityEvent`.

### T-B25 · Re-codificar las imágenes subidas — ✅ HECHA (#174) · P0 · Principio III, T051 (excepción A3)
- **Por qué:** la excepción A3 (aprobada en #169) publica la subida al mosaico sin antimalware
  a cambio de re-codificar cada imagen en el servidor antes de servirla.
- **Qué:** en `POST /media/upload` (ya en el contrato), después de la validación de T-B19:
  decodificar `jpeg`/`png`/`webp`, rechazar lo que no decodifica o supera un tope de píxeles
  (bomba de descompresión) con `400 VALIDATION_ERROR`, re-codificar y guardar solo la versión
  re-codificada, sin metadatos (EXIF, GPS incluido: Principio IX). No cambia el contrato.
- **Sin video (excepción A3):** rechazar `video/mp4` con `400 VALIDATION_ERROR` aunque
  CONVENTIONS §8 todavía lo liste. Sacarlo de §8 le toca a `contract/ola-3` (T-C07).
- **Cierre:** tests con una imagen con EXIF/GPS (la salida no los tiene), un `video/mp4`
  (`400`), un políglota
  (imagen válida con datos anexados: se eliminan), una imagen corrupta y una bomba de
  descompresión (las dos `400`); límite de memoria del servicio respetado
  (`docker-compose.prod.yml`).

### T-B26 · Moderación por el organizador — ✅ HECHA (#189) · P0 · Principio III, T051 (excepción A3)
- **Qué:** el organizador del evento oculta o retira un elemento del mosaico; deja de
  aparecer en feed, grid y WebSocket. Solo el organizador (autorización por recurso). El
  endpoint lo define la rama `contract/ola-3`.
- **Post-moderación (leads, 2026-10-24):** los elementos se publican al instante; no hay
  estado "pendiente de aprobación". La pantalla del organizador es T-F10.
- **Cierre:** tests de autorización (`403` a quien no organiza), de que el elemento no sale
  en feed ni grid y de que el WS avisa el retiro.

### T-B27 · Logs en INFO en producción — ✅ HECHA (#175) · P1 · Principio VI
- **Por qué:** los 9 servicios Java (todos menos el gateway, que lo resolvió #170) fijan
  `com.vito` y casi todos `org.springframework.security` en DEBUG en `application.yml`, sin un
  perfil `prod` que lo baje. Con el tope de logs por contenedor, el log rota en minutos.
- **Qué:** `application-prod.yml` por servicio con esos loggers en INFO (el patrón de #170).
- **Cierre:** un test por servicio con los perfiles de `docker-compose.prod.yml` que verifique
  que no hay DEBUG.

### T-B28 · Errores de Spring con envelope en auth, chat y media — ✅ HECHA (#229) · P1 · ADR-003, ADR-017
- **Por qué (hallazgo de T-B03, #164):** el handler de esos tres servicios convierte en `500`
  una ruta inexistente o un método no soportado; las copias de los otros 6 conservan el
  status de Spring. ADR-017 pide que las copias no diverjan. Además, los `401`/`403` que
  genera Spring Security no pasan por el handler en ningún servicio.
- **Qué:** llevar a auth, chat y media la rama de T-B03 que respeta el status de las
  `ErrorResponse` 4xx de Spring, y un `AuthenticationEntryPoint`/`AccessDeniedHandler` que
  responda con el envelope de ADR-003.
- **Cierre:** tests de ruta inexistente (`404`), método no soportado (`405`) y petición sin
  token (`401`) con envelope en los tres servicios.

### T-B29 · Validación del cuerpo en `createEvent` — ✅ HECHA (#228) · P1 · CONVENTIONS §3.3
- **Por qué (hallazgo de T-B03):** `createEvent` no tiene `@Valid`, así que nunca produce el
  `400` "El campo title es obligatorio" del fixture `createEvent.400`.
- **Cierre:** test que reproduce el fixture.

### T-B30 · Firma asimétrica de JWT — 🔴 BLOQUEADA: requiere spec propio (Principio X) · P1 · Principio III
- **Por qué (hallazgo de T-B21, #168):** los tokens se firman con HS256 y un secreto que
  comparten los 10 servicios; la constitución pide firma asimétrica y JWKS. Comprometer un
  servicio permite emitir tokens.
- **Qué (a especificar):** RS256 o ES256, JWKS publicado por auth, rotación de claves y
  convivencia con los tokens vigentes. Relacionado: el refresh no revoca el access token
  anterior (el request no lo trae; requiere RFC al contrato) y las copias de
  `JwtAuthenticationFilter` no consultan la revocación (con T-B18 el filtro es uno solo, en
  `shared-web`: el cambio se hace ahí, después de decidir el fail-open de T-B37).

### T-B31 · Spring Boot con soporte en los 10 servicios Java — ✅ HECHA (#224; A9 cerrada el 2026-11-01) · P0 · Principio III, excepción A9
- **Por qué:** el primer escaneo real de Trivy (release 0.1.0) encontró de 39 a 57 CVE
  HIGH/CRITICAL con arreglo por imagen Java: Spring Boot 3.2.12 ya no tiene soporte. Algunos
  CRITICAL (`spring-webmvc`, `spring-webflux`) solo tienen arreglo en Spring Framework 7. La
  excepción A9 deja Trivy en modo informe **hasta el 2026-11-07**; desde el 2026-11-08
  vuelve a bloquear todo despliegue.
- **Qué:** spec corta con Spec Kit (absorbe T-B10, versiones unificadas): versión destino
  (Spring Boot 4.0.x con Spring Cloud compatible para el gateway, o la 3.5.x más reciente si
  cubre los CRITICAL), pasos de migración por servicio y riesgos (Jackson 3, Jakarta, Spring
  Security 7, propiedades del gateway). Luego la migración, con un parent POM si T-B18 ya
  existe.
- **Cierre:** los 10 servicios en la versión destino, CI verde y un `cd.yml` con Trivy
  bloqueante sin CVE HIGH/CRITICAL con arreglo fuera de `.trivyignore`. Se cierran la
  excepción A9 y T-B10.
- **Cerrada (2026-11-01):** Spring Boot 4.0.9 y Java 21 en los 10 servicios (#224, ADR-018),
  en producción desde v0.1.3 (hotfix v0.1.4). Trivy da 0 CVE HIGH/CRITICAL en las 13 imágenes
  (run 41169636050) y `cd.yml` bloquea sin la ventana de A9.

### T-B32 · Fan-out en vivo de reacciones y mensajes del streaming — 🟡 RFC · P1 · Principio III, ADR-006, O-28
- **Por qué:** una reacción enviada por REST no llega en vivo a ningún espectador. Revisado
  contra el código: `StreamingServiceImpl.addReaction` guarda en Mongo y publica
  `STREAM_REACTION` en Kafka, pero no hay ningún `@KafkaListener` en `backend/`, así que nadie
  lo consume. Por WS, `StreamingWebSocketHandler` guarda las sesiones en un `ConcurrentHashMap`
  en memoria y reenvía el frame `REACTION` solo a las sesiones de esa misma instancia. Con más
  de una réplica, o en un cruce REST→WS, la reacción se pierde. `publishChatMessage` y
  `publishViewerCount` parecen tener el mismo problema (por revisar en esta tarea).
- **Qué:** un único canal de fan-out para todas las rutas de entrada (REST y WS), con Redis
  Pub/Sub, como indica el diseño de la Fase 6 de AGENTS.md. Usar `chat-service`
  (`RedisCacheAdapter`) como referencia. Revisar en la misma tarea los eventos `chat` y
  `viewerCount`.
- **Contrato (bloqueante):** `docs/api/openapi.yaml` no tiene ruta REST de reacciones; solo
  aparece `REACTION` como valor de enum. `asyncapi.yaml` sigue en RFC por T-C05. Antes de
  implementar hay que abrir un issue `contract-change` que defina la ruta y el frame.
- **Cierre:** una reacción enviada por REST o por WS llega a todos los espectadores del stream
  en menos de 1 s, aunque estén en otra instancia. Hay un test de integración que lo prueba con
  dos instancias o con dos sesiones en réplicas distintas. Se cumple el KPI "Latencia
  reacciones stream < 1 s" y el criterio MVP n.º 9.

### T-B33 · media-service: las 3 operaciones de la Ola 3 según el contrato — ✅ HECHA (#287) · P1 · ADR-003, ADR-010, ADR-016, Principio IX
- **Desbloqueada (2026-11-09):** T-C09 se mergeó en #244 con `listEventMedia`, `deleteMedia` y
  `getMediaPresignedUrl` en `openapi.yaml`. El código de `MediaController` sigue sin alinear.
- **Por qué:** `MediaController` ya expone `GET /media/event/{eventId}`,
  `DELETE /media/{mediaId}` y `GET /media/{mediaId}/presigned-url`, pero fuera del contrato:
  la lista no pagina, cualquiera con token lista las fotos de cualquier evento, el borrado
  solo deja al dueño (no al organizador), la URL prefirmada acepta cualquier
  `expirationMinutes` y no comprueba quién la pide. Ante la diferencia gana el contrato
  (ADR-010).
- **Qué:** alinear las 3 operaciones con lo que apruebe T-C09: autorización (dueño u
  organizador del evento, con el mismo lookup a event-service que usa mosaic-service en
  T-B26), `page`/`size` según CONVENTIONS §5, errores con envelope ADR-003 y borrado del
  objeto y su miniatura en R2. `removeMosaicItem` borra también el archivo del elemento
  (decisión 2 de T-C09). Retirar `POST /mosaic/photo` de mosaic-service si sigue enrutado
  (`FUSIONAR`, ADR-016: CONVENTIONS §8 dice que no existe).
- **No hacer:** publicar ni tocar `GET /media/user`, `PUT /media/{mediaId}` (`DIFERIR`) ni
  `POST /media/{mediaId}/process` (`INTERNO`); dejarlos como están o cerrarlos en el gateway,
  pero no documentarlos. No cambiar el bucket ni la forma de `Media` si T-C09 no lo decide.
- **Cierre:** tests de controlador y servicio por cada código de respuesta del contrato
  (incluido 403 para quien no es dueño ni organizador), comparados con los fixtures de
  `docs/api/fixtures/media/`; un test de que retirar un elemento del mosaico borra su archivo;
  salida real de `./mvnw test` en el PR; `/mosaic/photo` devuelve 404.

### T-B34 · `event-service` de la Ola 1 — ✅ HECHA · P0 · Principios III, IV y VII
- **Qué:** las tareas `[Bernardo]` de `event-service` en [`specs/003-ola-1-eventos-invitaciones`](../../specs/003-ola-1-eventos-invitaciones/tasks.md): Testcontainers MongoDB,
  cupo con `$inc` condicional y lista de espera con promoción automática (TDD), RSVP como
  upsert que también responde la invitación (se retira `invitations/respond`), enlaces de
  invitación, `scope=invited`, editar con `PATCH`, cancelar sin borrar, asistentes solo para
  el organizador y `stats` reducido para los demás.
- **Cierre:** prueba de concurrencia (50 respuestas, cupo 20 → 20 y 30) y pruebas de contrato en verde.
- **Avance (2026-11-02):** base de la ola: modelo (T020), migración de datos (T066), índices
  (T021), cupo con `$inc` condicional y `AttendanceService` con lista de espera y promoción
  (T022–T024). La prueba de concurrencia pasa 10 de 10 (20 confirmados y 30 en espera); la
  lógica anterior confirmaba entre 40 y 50 con cupo 20 (#256).
- **Avance (2026-11-04):** nombre visible desde el token o `X-User-Name` (T025), resultado de
  cada envío a Kafka en el log (T026) y `stats` con solo `totalAccepted` para quien no organiza
  (T027; el fixture de `upcoming` se corrige en #257). T067 (token del enlace fuera de trazas y
  logs) va con las rutas de enlaces (T034–T040) y con T-B35 en el gateway.
- **Avance (2026-11-04, US3):** `respondRsvp` como upsert con el acceso de R3, la invitación
  que sigue a la respuesta (FR-017), sin QR y con la respuesta `Rsvp` del contrato; se retira
  `invitations/respond` (T028–T031). La app aún llama a esa ruta: no se despliega antes de que
  T-F12 la migre a `/rsvp`.
- **Avance (2026-11-04, US1):** enlaces de invitación (T034–T040): crear, listar con los
  vigentes primero, revocar, vista previa pública sin dirección y unión idempotente con `$inc`
  condicional de usos (20 uniones a la vez con `maxUses` 5 → 5); `scope=invited`. T067 hecho
  en `event-service` (trazas y logs de error con `/api/v1/invite-links/{token}`); falta el
  gateway con T-B35. Siguen US2 (editar, T045–T047), US4, US5 y US6.
- **Avance (2026-11-04, US2):** `PATCH` con JSON Merge Patch (T045–T047). Solo se escriben
  los campos enviados con un `$set` condicional que no toca `stats` (el `PUT` anterior
  reescribía el documento y podía pisar un RSVP concurrente); el cupo por debajo de los
  confirmados se rechaza en la misma operación; subir el cupo promueve la lista de espera. Se
  retira el `PUT`: ninguna pantalla de la app lo usa. La pantalla de edición es T-F (T048–T049).
- **Avance (2026-11-04, US5):** cancelar (T053–T054) con un `$set` condicional que no toca
  `stats`, invitaciones, RSVP ni enlaces; idempotente (`204` sin volver a publicar) y `409` si
  ya terminó. Tras cancelar, RSVP, unión por enlace, invitar y `PATCH` responden `409`.
  Siguen US4 (invitaciones desde la app) y US6 (asistentes).
- **Avance (2026-11-06, US4 y US6, cierre):** invitar y ver las invitaciones (T050–T051) y la
  lista de asistentes (T056–T057) son solo del organizador; antes cualquier usuario veía los
  invitados y los asistentes de cualquier evento (hallazgo del #204). `sendInvitation`
  responde `201`, valida `inviteeId` y el mensaje de hasta 280 caracteres, y da `409` si la
  persona ya está invitada, también si el índice único gana una carrera, sin contarla dos
  veces. Las invitaciones `PENDING` vencidas se leen como `EXPIRED`. La lista de asistentes
  usa `Attendee` (sin correo, teléfono ni QR) y admite el filtro `status`. `event-service` no
  comprueba que el invitado exista (no conoce usuarios, R6): el `404` es solo del evento hasta
  que haya búsqueda de usuarios (Ola 2). T067 cerrada con #261 y #262.

### T-B35 · `auth-service` y gateway de la Ola 1 — ✅ HECHA (#262) · P0 · Principio III
- **Qué:** T016–T019, T059 y T062 de [`specs/003-ola-1-eventos-invitaciones`](../../specs/003-ola-1-eventos-invitaciones/tasks.md): claim `name` en el access token; `X-User-Name`
  en el gateway con la higiene de T-B01; rutas públicas por método y patrón exacto (hoy
  `startsWith` haría pública también `accept`); ruta `/api/v1/invite-links/**` con límite por
  IP; `/auth/me` alineado a `AuthUser`; panel de `429` en el tablero de T-I13.
- **Cierre:** un `X-User-Name` del cliente nunca llega a un servicio; `accept` sin token → 401.
- **Avance (2026-11-04):** T016–T019, T059 y T062 hechos en la rama
  `backend/t-b35-auth-gateway-ola-1`, más la parte del gateway de T067 (trazas, logs y una
  etapa de Alloy con `/api/v1/invite-links/{token}`). El 429 del gateway lleva ahora
  `Retry-After` en todas las rutas.

### T-B36 · Outbox y AsyncAPI de los eventos de `event-service` — 🔴 BLOQUEADA por T-C05 · P1 · Principio V
- **Por qué:** desviación registrada en el plan de la Ola 1: `event-service` publica eventos
  sin sobre versionado, sin outbox y sin declarar en `asyncapi.yaml`.
- **Qué:** sobre común, Transactional Outbox y declaración en AsyncAPI de los eventos de
  `event-service`, antes de que exista el primer consumidor (ticket QR de la Ola 2).
- **Ampliación (Ola 2a, T058 de la spec 004):** `social-service` tiene la misma desviación del
  Principio V. Publica `USER_FOLLOWED`/`USER_UNFOLLOWED` en `social-events` sin sobre versionado,
  sin outbox y sin declarar en `asyncapi.yaml` (plan de la spec 004, "Complexity Tracking"). Hoy no
  hay consumidor. Entra en esta tarea, con la misma dependencia de T-C05 y la misma condición:
  resolverlo **antes del primer consumidor** de `social-events`.

### T-B37 · Concurrencia del gateway y latencia del RSVP — 🔵 EN CURSO (punto 1 ✅ #281; punto 4 en #304, falta repetir k6; faltan los puntos 2 y 3) · P1 · Principio VIII
- **Por qué:** hallazgos de los escenarios k6 de la Ola 1 (T061, 2026-11-07) en el stack local.
  1. El CircuitBreaker de Spring Cloud Gateway trae un **bulkhead por defecto de 25 llamadas
     concurrentes por ruta**. Con 150 RSVP a la vez, ~120 reciben `503 SERVICE_UNAVAILABLE` al
     instante; el breaker las cuenta como fallos y se abre. Pasa igual en producción (misma
     configuración) y en cualquier ruta, no solo en eventos.
  2. Sin el bulkhead, el cupo se respeta, pero el p95 del RSVP queda por encima de 1 s: con 20
     simultáneos `event-service` tarda 0,77 s de media (111 ms con uno solo) y el gateway suma
     otro tanto. El RSVP hace 6–7 operaciones en Mongo, varias sobre el mismo documento del evento.
     El portátil (4 CPU compartidas) exagera la cifra; no se sabe cuánto.
  3. Bajo carga, la consulta de revocación del JWT en Redis supera sus 250 ms y el gateway
     **acepta el token sin comprobar la revocación** (fail-open, se registra como aviso).
  4. Con el punto 1 resuelto (#281), en la corrida de k6 **1 de 150 RSVP quedó colgado 60 s**
     hasta el timeout de k6: el gateway lo enrutó, pero nunca llegó a `event-service` ni al filtro
     CircuitBreaker (los 154 conteos del breaker cuadran sin él). Se quedó en un filtro global
     anterior, donde no aplica ningún timeout. Además, 121 consultas de revocación a Redis
     superaron los 250 ms con Redis en reposo: apunta a congestión de la conexión del gateway a
     Redis, y puede ser la misma causa del punto 3.
- **Avance:** punto 1 en #281: bulkhead de 200 en `configs.default` y `BulkheadFullException`
  ignorada por el breaker, que ahora tiene una configuración común para todas las rutas. k6 sin
  `503` (antes ~120). El p95 sigue en ~4,5 s en local.
- **Avance (2026-11-10, punto 4):** en el PR `fix/T-B37-gateway-timeouts`:
  - `RoutingDeadlineFilter`: plazo de 3 s (`GATEWAY_ROUTING_DEADLINE`) desde que entra la
    petición hasta que llega al enrutado. Si vence, responde `503 SERVICE_UNAVAILABLE` con el
    envelope y cuenta en `vito.gateway.routing.deadline.exceeded`. No corta la llamada al servicio
    (para eso están el TimeLimiter y `response-timeout`) ni los WebSocket.
  - Redis: Lettuce esperaba **60 s por comando** (sin `spring.data.redis.timeout`), y el
    `RequestRateLimiter` no tiene timeout propio. Ahora `timeout` y `connect-timeout` son de 2 s;
    al vencer, el rate limiter deja pasar como con Redis caído.
  - `RedisConnectionWarmUp`: abre la conexión compartida al arrancar. Antes la abría, de forma
    bloqueante y en un hilo de Netty, la primera petición con token o con rate limit.
  - Se mantiene la conexión compartida de Lettuce, sin pool: los comandos son no bloqueantes y
    un pool no los acelera.
  - Falta repetir `ola-1-rsvp.js` para confirmar que no queda ninguna petición colgada y si
    bajan las consultas de revocación de más de 250 ms.
- **Qué:** (1) configurar el bulkhead (`max-concurrent-calls` por ruta o desactivarlo, con
  justificación) y que su rechazo no abra el breaker; (2) medir el RSVP en un entorno con los
  recursos del VPS y, si sigue lento, reducir viajes a Mongo; (3) decidir con los dos leads si
  el fail-open de la revocación es aceptable o necesita métrica y alerta; (4) timeout en los
  filtros globales del gateway y revisar el pool de conexiones a Redis.
- **Cierre:** `ola-1-rsvp.js` con 150 asistentes sin `503` y con p95 < 1 s en el entorno
  representativo, ninguna petición colgada más que el timeout del gateway y la decisión del punto 3
  registrada.

### T-B38 · `auth-service` y gateway de la Ola 2a — 🔵 EN CURSO (código en revisión: #323 y la búsqueda; falta quickstart §2) · P0 · Principios II, III y IX
- **Qué:** T021–T033 y T061–T062 de [`specs/004-ola-2a-social-busqueda`](../../specs/004-ola-2a-social-busqueda/tasks.md): búsqueda por prefijo sin tildes con campos
  normalizados, índices y migración de los usuarios existentes; sin correo, sin privados y sin
  quien busca; `getUsersByIds` para `social-service`; rutas `users-search` (1/s, ráfaga 10) y
  `users` en el gateway; retirar `/social/search`.
- **Cierre:** quickstart §2 de la spec en verde; se puede liberar sola para cerrar Bug-F08.

### T-B39 · `social-service` de la Ola 2a — 🔵 EN CURSO (código completo en revisión; falta quickstart T059) · P1 · Principios II, IV y VII
- **Qué:** T003, T013–T020, T036–T041, T043–T047, T049–T052, T055 y T058 de [`specs/004-ola-2a-social-busqueda`](../../specs/004-ola-2a-social-busqueda/tasks.md): solo el
  grafo (identidad por lotes desde `auth-service`, sin `user_profiles`), follow atómico e
  idempotente con índice único, contadores calculados, paginación en la base, `503` si
  `auth-service` no responde, `isFollowing`/`isFollowedBy` con su nombre (parte social de T-B13) y
  retirar `/social/is-following`.
- **Cierre:** quickstart §3–§5 de la spec en verde; T-B13 sin la parte social.

### T-B40 · `chat-service` y `media-service` fuera de `vito_db` — 🔵 EN CURSO (#309 ✅; falta desplegar con T-I19) · P2 · Principio II (deuda de T-I19)
- **Hallazgo (T-I19, #302):** `auth-service`, `chat-service` y `media-service` comparten
  `vito_db`. Con un usuario por servicio, `vito_chat` y `vito_media` igual tienen `readWrite`
  sobre `users`, que es de auth. Ningún código de chat o media lee esa colección, pero tampoco
  hay nada que lo impida.
- **Qué:**
  - `chat-service` pasa a `vito_chat` (`chat_messages`, `chat_rooms`) y `media-service` a
    `vito_media` (`media`), en su `application.yml`.
  - Migración de datos con root, idempotente y antes del `up`: `renameCollection` de
    `vito_db.<col>` a la base nueva, que en el Mongo standalone de producción es instantáneo.
    Si la colección ya está en la base nueva, no hace nada. Va como paso de operación junto a
    `ensure-service-users.sh`, porque el usuario de cada servicio no tiene permisos sobre la
    otra base.
  - `service-users.js`, las URIs de `docker-compose.prod.yml` y `docker-compose.yml` apuntan
    a las bases nuevas.
  - `service-users-mongo.bats` comprueba que `vito_chat` y `vito_media` no pueden leer
    `vito_db.users`.
- **Ojo:**
  - Un rollback a un SHA anterior deja a chat y media mirando `vito_db` vacía. El paso
    inverso, o un rollback que lo bloquee, va en el mismo PR.
  - Desplegar fuera de evento.
  - Hacer un backup manual antes (`docs/runbooks/restore.md`, paso 2).
- **Cierre:**
  - Solo `auth-service` usa `vito_db`.
  - El bats de T-I19 cubre a chat y media.
  - Mensajes y archivos existentes siguen visibles después del despliegue.
- **Avance (2026-11-11):** en el PR `feat/T-B40-chat-media-db`:
  - `chat-service` usa `vito_chat` y `media-service` `vito_media` (`application.yml`,
    `docker-compose.prod.yml` y `service-users.js`).
  - `remote/service-dbs.js` + `migrate-service-dbs.sh split|shared`: planifica todo antes de
    mover. Si las dos bases tienen documentos, falla sin tocar nada. Si hay algo que mover, para
    chat y media y usa `renameCollection`, que conserva los índices.
  - `deploy.sh` migra antes de cada `up` según el bundle que activa: `split` si trae
    `service-dbs.js`, `shared` si no. Así un `rollback` a un release anterior, o la vuelta
    automática tras una salud fallida, devuelve las colecciones a `vito_db`. Nuevo código de
    salida 8 si la migración falla: no activa el release.
  - `restore.md`: un backup anterior a T-B40 se mueve con `migrate-service-dbs.sh split`.
  - Tests: 4 casos nuevos en `deploy.bats` (docker falso) y `service-dbs-mongo.bats` contra
    `mongo:7.0.14` (mover, índices, idempotencia, vuelta, destino vacío, conflicto).
  - **Liberar en el mismo release que T-I19.** Un release con T-I19 y sin T-B40 dejaría a
    `vito_chat` y `vito_media` con permisos en `vito_db`, y un rollback a él, ya con los
    roles nuevos, no podría leer sus colecciones. Ninguno de los dos está desplegado aún.

---

## Pista I — Infra, CI/CD e higiene

### T-I01 · Higiene del repo — 🟢 READY · P2 · O-23, O-25, O-34
- **Qué:** agregar `backend/out/` al `.gitignore`; borrar `backend/java/` (copia huérfana
  de `com/vito/gateway`) tras confirmar que ningún pom/Dockerfile lo referencia.
  Listar en el PR qué hacer con `serve.js`, `Creación`, `img/` y el `.docx` de la raíz
  (mover a `docs/` o eliminar) y esperar OK del lead antes de borrarlos.
- **Cierre:** `git status` limpio tras un build. (La cola UTF-16 del README raíz ya se corrigió en el PR de la constitución v1.1.0.)

### T-I02 · `integration-tests/` — 🟢 READY · P2 · O-19
- **Qué:** hoy solo tiene `src/` sin `pom.xml`. Darle `pom.xml` con Testcontainers y un
  job de CI manual, o retirarlo. Proponer en el PR.
- **Ojo (hallazgo de T-B21):** usa campos anteriores a ADR-004 (`token` en vez de
  `accessToken`).

### T-I03 · `architecture.md` coherente — 🟢 READY · P2 · O-36
- **Qué:** el esquema `events` usa la forma plana (`name`, `date`, `isPublic`…) que
  ADR-001 eliminó; faltan checkin/mosaic/archive en los diagramas. Alinearlo con ADR-001,
  `endpoint-inventory.md` y marcar Dragonfly/Eureka/S3 como "en revisión (D-02)".

### T-I04 · CD por servicio — ⚪ REEMPLAZADA por T-I08 (ADR-011)
- `cd.yml` construye auth sin `file: backend/Dockerfile`, con el mismo nombre de imagen que
  transcode, y los deploy son `echo`. ADR-011 elimina el registro de imágenes: se rehace
  completo en T-I08.

### T-I05 · Kubernetes / despliegue — ⚪ DIFERIDA a Fase Crecimiento (ADR-011)
- Los manifiestos de `infrastructure/kubernetes/` no se mantienen en Fase Tracción. No
  borrarlos: se retoman al cumplir el disparador de ADR-011.

### T-B14 · Actuator, health y métricas en todos los servicios — ✅ HECHA (#33) · P0 · O-11, Principio VI
- **Qué:** `spring-boot-starter-actuator` + `micrometer-registry-prometheus` en los 10
  servicios Java, con `/actuator/health/liveness`, `/actuator/health/readiness` y
  `/actuator/prometheus` (no expuestos por el gateway). En transcode y moderation, endpoint
  `/health` y métricas con `prometheus-client`.
- **Por qué ahora:** los healthchecks de `docker-compose.prod.yml` (T-I07) y Grafana Cloud
  (T-I13) dependen de esto.
- **Cierre:** test por servicio que verifica `200` en liveness/readiness y que
  `/actuator/prometheus` responde.

### T-I06 · Aprovisionar cuentas y VPS — ✅ HECHA (manual, 2026-10-24) · P0 · ADR-011, ADR-013
- **Avance (2026-10-22):** listos el VPS Contabo 12 GB, los buckets R2, Grafana Cloud y el
  correo de equipo (Gmail). Faltan la llave SSH, el Environment `production`, el
  dominio/DNS/Pages y Resend (ADR-013, actualización del 2026-10-22).
- **Avance (2026-10-24):** listos los Environments `production`, `production-hotfix` (con
  revisores) y `production-preflight`, los secretos SSH y de Cloudflare, las variables
  `VITO_*` y `PAGES_PROJECT`, y el DNS de `api.`, `live.` y `media.`.
- **Cierre (2026-10-24):** `bootstrap.sh --check-only` con todo OK (llave SSH, sin
  contraseñas, `docker compose` instalado); los tres Environments con los 10 secretos y las 4
  variables; secretos de Telegram en el repo; CORS de `vito-media` verificado con `curl`;
  Secret scanning y Push protection activos; rama por defecto `develop`; gastos en la hoja.
  La huella SSH se verificó desde dos redes distintas, no por la consola de Contabo.
  **Pendientes menores (no bloquean el release):** Alex como administrador en Cloudflare y
  en Grafana Cloud, Email Routing `infra@<dominio>` y Resend (ADR-013, actualización del
  2026-10-24).
- **Tarea manual de los leads** (no la ejecuta un agente):
  0. En GitHub, cambiar la rama por defecto a `develop` (ADR-012).
  1. Correo de equipo, gestor de contraseñas con 2FA, tarjeta y hoja de gastos (ADR-013).
  2. Contabo Cloud VPS 12 GB en EE. UU.; acceso solo por llave SSH, sin login de root por
     contraseña; firewall con 22 (restringido), 80, 443, 1935 (RTMP) y los puertos UDP de
     WebRTC de SRS.
  3. Cloudflare: dominio, DNS, bucket R2 (`vito-media`, `vito-backups`) y token de API
     limitado a esos buckets.
  4. GitHub Environment `production` **con revisores obligatorios (los leads)**, `SSH_HOST`,
     `SSH_USER`, `SSH_KEY`, `SSH_KNOWN_HOSTS` y los secretos de `.env.prod.example`.
  5. Completar el inventario de cuentas de ADR-013.
- **Cierre:** `ssh` con llave funciona, `docker compose version` en el VPS, buckets creados
  y secretos cargados en GitHub. Registrar el gasto en la hoja de D-09.

### T-I07 · `docker-compose.prod.yml` — ✅ HECHA (#36) · P0 · O-13, ADR-011
- **Qué:** archivo Compose de producción, separado del de desarrollo:
  - los servicios de ADR-011 (10 Java, transcode, moderation, Mongo, Redis, Kafka KRaft de un
    broker, SRS, Caddy); **sin** recommendation ni SeaweedFS;
  - `mem_limit` por servicio y `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=75` (o equivalente)
    para que el total quepa en 12 GB con margen; documentar la tabla de memoria;
  - imágenes con tag `${IMAGE_TAG}` (SHA), nunca `:latest`;
  - solo Caddy (80/443) y SRS publican puertos; Mongo, Redis y Kafka con autenticación y
    sin puertos en el host;
  - `Caddyfile`: TLS automático, `api.<dominio>` → gateway (incluido WebSocket);
  - healthchecks usando T-B14.
- **Cierre:** `docker compose -f docker-compose.prod.yml config` válido;
  `docker compose ... up` en local con un `.env` de prueba levanta todo dentro de 12 GB
  (`docker stats` en el PR).

### T-I08 · Pipeline de despliegue — ✅ HECHA (rollback ensayado el 2026-11-01) · P0 · O-12, ADR-011, ADR-012
- **Qué:** rehacer `cd.yml`: al entrar un commit a `main`, construir solo las imágenes de
  los servicios cambiados (tag = SHA), copiarlas al VPS con `docker save | ssh docker load`,
  ejecutar `docker compose up -d` con el nuevo `IMAGE_TAG` y verificar los healthchecks.
  Rollback manual con `workflow_dispatch` indicando un SHA anterior.
- **Avance (verificado en GitHub, 2026-10-28):** preflight con `mode=preflight` en
  `production-preflight` (run 40146636934, `success`, 2026-10-25). Despliegues a `production-hotfix`
  exitosos: run 40159629811 (#194, tag `v0.1.0`, 2026-10-25) y run 40438818788 (#199, 0.1.1,
  2026-10-27). Pendiente: el hotfix #201 (cabeceras de la web) no salió; su aprobación venció
  (`Expire Approvals`) y el despliegue quedó en `error`.
- **Cierre:** un merge a `main` despliega sin intervención (cumplido); el rollback a un SHA anterior
  funciona y queda documentado en el runbook (cumplido).
- **Ensayo del rollback (2026-11-01):** v0.1.4 → v0.1.1 (run 41352214076, ~51 s) y de vuelta a
  v0.1.4 (run 41352453129, ~36 s), con el smoke de producción en verde después de cada uno
  (runs 41352420837 y 41352898753). Un primer intento con un SHA de un hotfix solo de la web
  salió con código 4 sin tocar nada (run 41351472623); el runbook ya advierte no tomar el SHA
  de *Deployments*. Detalle en `docs/runbooks/despliegue.md`, sección Rollback.
- **Diseño y tareas:** [`specs/001-cd-produccion`](../../specs/001-cd-produccion/tasks.md).
  El triage de seguridad (T051) exige Trivy, gitleaks y Dependabot (T048–T050) antes del
  primer release.

### T-I09 · Backup de Mongo a R2 — ✅ HECHA (#35) · P0 · Principio IX, ADR-011
- **Qué:** contenedor o cron que corre `mongodump --gzip` diario y sube el archivo a un
  bucket S3 (R2 en producción) con retención de 14 días. Script de restauración.
- **Verificación local:** contra SeaweedFS (API S3) en el compose de desarrollo.
- **Cierre:** el backup se genera y sube; la restauración en una base vacía recupera los
  datos (pasos y salida en el PR).

### T-I10 · media-service con endpoint S3 configurable — ✅ HECHA (#34) · P0 · O-32, ADR-011
- **Qué:** endpoint, región, bucket y credenciales S3 por variables de entorno, con
  path-style configurable. Sin cambios de contrato. Igual para transcode y archive si
  acceden al almacenamiento.
- **Cierre:** test de integración contra SeaweedFS local; documentación de las variables
  para R2 en `.env.example`.

### T-I11 · Frontend web en Cloudflare Pages — 🔵 EN CURSO (#179 · falta verificar en prod) · P1 · ADR-011
- **Desbloqueo (2026-10-24):** T-I06 dejó listos el proyecto de Pages `vito-web` con el dominio
  `app.`, `CLOUDFLARE_API_TOKEN` y `CLOUDFLARE_ACCOUNT_ID`, y las variables `VITO_API_BASE_URL`,
  `VITO_WS_BASE_URL`, `PAGES_PROJECT` y `VITO_MEDIA_ORIGIN` (origen de `img-src` en la CSP) en
  los tres Environments.
- **Avance (#179, en `develop`):** T030–T032 de la feature 001: `web/_redirects`,
  `web/_headers`, `infrastructure/deploy/render-web-headers.sh` (con tests bats), verificación
  del build web en CI y `deploy-frontend.yml` a Pages; `VITO_MEDIA_ORIGIN` agregada al contrato
  de workflows. Fuentes de respaldo: se permite `fonts.gstatic.com` en `font-src` y
  `connect-src`. Queda después del merge a `main`: el cierre de abajo y T033 (retirar Vercel).
- **Requisito de infraestructura (lead):** política CORS de `vito-media` con el origen de la
  web (runbook de aprovisionamiento, paso 5). Sin ella, la web no carga las imágenes.
- **Qué:** reemplazar el deploy a Vercel de `deploy-frontend.yml` por Cloudflare Pages
  (`wrangler pages deploy`), con las mismas puertas de calidad y el build estricto de T-F06.
- **Cabeceras de la web (separadas de T-I18 el 2026-10-23):** van en el `_headers` de T031 de
  la feature 001 (despliegue de T032): `Strict-Transport-Security` y una CSP compatible con
  Flutter: `default-src 'self'`, `script-src 'self' 'wasm-unsafe-eval'`, `connect-src` con la
  API y el WS, `img-src` con `media.`, `frame-ancestors 'none'`. CanvasKit y las fuentes se
  sirven desde el propio sitio (`flutter build web --no-web-resources-cdn`). Como el dominio no
  va en el repo, `deploy-frontend.yml` completa los orígenes de la CSP desde `vars.*` al generar
  `_headers`. Ojo: el motor web de Flutter descarga las fuentes de respaldo (Noto) de
  `fonts.gstatic.com` aunque se use `--no-web-resources-cdn`; o se permite ese origen en
  `font-src`/`connect-src` o se sirve desde el sitio con `fontFallbackBaseUrl`.
- **Cierre:** un merge a `main` publica la web en Pages con `API_BASE_URL`/`WS_BASE_URL` de
  producción; `curl -I` muestra HSTS y la CSP en la web, que carga sin violaciones de CSP en la
  consola del navegador (quickstart, paso 6).

### T-I12 · CI incremental — 🔵 EN CURSO (#306 ✅; falta verlo en un PR solo de `frontend/`) · P1 · ADR-011
- **Qué:** que `ci.yml` construya y pruebe solo los servicios cuyos archivos cambiaron
  (filtros `paths` o `dorny/paths-filter`), más un job semanal completo. El repo es público y
  Actions no tiene cuota de minutos (ADR-011, actualización del 2026-10-22): el objetivo es
  feedback rápido.
- **Cierre:** un PR que solo toca `frontend/` no ejecuta jobs de backend, y viceversa.
- **Avance (2026-11-10):** en el PR `ci/T-I12-incremental`:
  - Job `Changes` y `.github/scripts/ci-changes.sh`: leen los archivos del PR y deciden qué
    servicios Java y Python, qué imágenes, Flutter, Deploy Scripts y Prod Startup corren.
  - Los checks requeridos por la protección de rama (las matrices Backend y Docker Build,
    Python y Flutter) corren siempre y **saltan sus pasos**: un job saltado entero no publica
    el check con el nombre de la matriz y dejaría el PR bloqueado.
  - Deploy Scripts y Prod Startup sí se saltan enteros. Prod Startup necesita las 10 imágenes
    Java, así que se construyen todas si cambia cualquiera.
  - Corre todo en el push a `develop`/`main`, el lunes a las 06:00 UTC (`schedule`), a mano
    (`workflow_dispatch`) y cuando cambia el propio CI. `docs/api/**` dispara todos los Java y
    Flutter, porque sus pruebas leen los fixtures.
  - 13 tests bats en `infrastructure/deploy/tests/ci-changes.bats`.
  - **Falta:** ver en el primer PR que solo toque `frontend/` que los jobs de backend terminan
    en segundos. Este PR toca `ci.yml` y, por eso, corre todo.

### T-I13 · Observabilidad con Grafana Cloud — 🔵 EN CURSO (T041 ✅ #254; faltan `backup-missing` y los paneles por contenedor) · P1 · Principio VI
- **Avance (2026-10-29):** `https://api.<dominio>/healthz` (T037 de la feature 001, hotfix #192)
  expone solo la readiness del gateway para el check de uptime. Implementados Alloy, OTel,
  logs JSON, tableros y plantilla de alertas (T034–T036, T038–T040, T053). Falta crear el
  contact point, las alertas, el check sintético y el tablero en Grafana Cloud, y probar
  `api-down` (T041).
- **Avance (2026-11-02):** en producción llegan las métricas de los 12 servicios, pero ningún
  log: `docker-socket-proxy` respondía 403 a `/networks` y `discovery.docker` no descubría
  contenedores. Se habilita `NETWORKS=1` (sigue sin `POST`) y se corrige `service-unhealthy`,
  que con `== 0` y `noDataState: Alerting` se disparaba con todos los servicios sanos (#251).
  Además, Alloy buscaba los 9 servicios Java en el `8080` y escuchan en `8081`–`8089`:
  solo gateway, transcode y moderation tenían `up = 1` (#251).
- **Avance (2026-11-02, T041):** en Grafana Cloud están el contact point `leads` (correo y
  Telegram), el check sintético de `/healthz` (London y Ohio), los dos tableros y 6 de las 7
  alertas (`alerts/apply_alerts.py`). Prueba de `api-down` deteniendo `api-gateway`: las
  sondas bajan a 0 al primer minuto y llegan el aviso y el *Resolved* por los dos canales.
  Dos fallos de configuración encontrados y documentados en el README: el check apuntaba al
  frontend (siempre `200`) y la política por defecto enviaba a un contact point vacío.
  **Falta:** desplegar #251 y cargar `backup-missing` cuando haya logs en Loki
  (`apply_alerts.py --with-backup`), y los paneles de contenedor: cAdvisor solo ve el
  cgroup de Alloy (sin montar `/sys/fs/cgroup` del host no hay métricas por contenedor).
- **Qué:** Grafana Alloy (u OTel Collector) en el VPS que envía métricas, logs y trazas a
  Grafana Cloud free; dashboard RED del gateway; alertas de caída y de disco/RAM > 80 % a
  ambos leads; monitor de uptime externo. Alertas de picos de `401` y `429` en el gateway
  (T051, M7).
- **Incluir (hallazgos de #167 y #168):** alerta si falta el backup diario (hoy un fallo
  solo queda en el log) y alerta sobre `vito.gateway.revocation.check.errors` (el gateway
  falla abierto si Redis no responde).
- **Pendiente (disco del host, revisión de #212):** la alerta `host-disk-high` y el colector
  `filesystem` se quitaron porque necesitaban montar `/` del host en Alloy (acceso a `.env` y
  certificados). Restaurar el uso de disco con una vía de menor privilegio (p. ej. un
  temporizador en el host que escriba `df` en el textfile de Alloy, o un exporter que solo
  vea el volumen de datos). Hasta entonces, `df -h /` manual (incident.md §3.6).
- **Cierre:** dashboard con datos reales y una alerta de prueba recibida.

### T-I14 · Runbooks — 🔵 EN CURSO (#167 · falta el ensayo manual) · P1 · Principio IX
- **Qué:** `docs/runbooks/restore.md` (reconstruir el VPS desde cero con Compose + `.env` +
  backup de R2) y `docs/runbooks/incident.md` (qué mirar, cómo hacer rollback, a quién avisar).
- **Cierre:** un ensayo de restauración completo en una máquina limpia, con tiempos medidos
  (RTO ≤ 4 h).
- **Avance:**
  - Runbooks: ✅ #167 ([restore.md](../runbooks/restore.md), [incident.md](../runbooks/incident.md)).
  - Prueba C.1 (último backup restaurado en un Mongo temporal del VPS): ✅ 2026-11-01,
    coincide con producción ([restore.md, C.1](../runbooks/restore.md#c1-prueba-mensual-de-restauración-adr-011)).
  - Ensayo completo C.2 en una máquina limpia (tarea manual de un lead, requiere SSH y
    secretos): pendiente, en un VPS por horas. Sus tiempos se anotan en el PR o issue que lo cierre.

### T-I15 · Protocolo de bloqueos entre agentes — 🔵 EN CURSO (#307 ✅; falta el issue de ejemplo) · P1 · CONTRIBUTING (cadencia)
- **Por qué:** el agente frontend y el backend/infra trabajan en paralelo. Ya existen las
  etiquetas `blocked-by-backend` / `blocked-by-frontend` y el sync de los miércoles, pero
  ningún documento le dice a un agente cuándo y cómo usarlas, ni cómo pedir que se adelante
  una tarea de la otra pista.
- **Qué:**
  - AGENT-BRIEF §9: si una tarea depende de otra pista, el agente abre un issue con la
    etiqueta `blocked-by-<pista>` que cita la tarea bloqueada y la que propone adelantar
    (T-xx), el impacto y si hay un rodeo temporal (p. ej. Prism). No implementa la otra pista.
  - Plantilla de issue `.github/ISSUE_TEMPLATE/blocked.md` con esos campos.
  - AGENT-BRIEF §7: al tomar una tarea, revisar primero los issues `blocked-by-<mi pista>`
    abiertos; atenderlos tiene prioridad sobre las tareas P1/P2 de la propia pista.
  - Los leads repriorizan en `tasks.md` en el sync del miércoles; el agente no cambia la
    prioridad de tareas ajenas.
- **Cierre:** la plantilla aparece al crear un issue en GitHub; AGENT-BRIEF y CONTRIBUTING
  enlazan el flujo; un issue de ejemplo (T-F01 ← T-B02/T-B15) creado con la plantilla.
- **Avance (2026-11-10):** en el PR `docs/T-I15-bloqueos`:
  - Plantilla `.github/ISSUE_TEMPLATE/blocked.md`.
  - AGENT-BRIEF: §7 (revisar primero los `blocked-by-<mi pista>`) y §9.1 (flujo completo).
  - CONTRIBUTING §7 enlaza el flujo.
  - Las etiquetas quedan definidas por pista: `blocked-by-backend` cuando se necesita una T-B o
    T-I, y `blocked-by-frontend` cuando se necesita una T-C o T-F.
  - El ejemplo previsto (T-F01 ← T-B02/T-B15) ya no sirve: las tres están ✅. Se propone uno
    real, **T-B38/T-B39 ← T-C11**, que se crea con la plantilla tras el merge (la plantilla solo
    aparece en GitHub cuando llega a la rama por defecto).

### T-I16 · Protección de rama en `main` y `develop` — ✅ HECHA (#49, manual) · P0 · ADR-012, CONTRIBUTING §1
- **Tarea manual de los leads** (requiere admin del repo; no la ejecuta un agente).
- **Por qué:** el repo pasó a ser público el 2026-10-19 y el plan Free ya permite la
  protección de rama. Hasta ahora, "sin push directo" y "1 aprobación de CODEOWNER" se
  cumplían solo por acuerdo, y #20 y #46 terminaron mergeados fuera de `develop`.
- **Qué:** aplicar en las dos ramas las reglas de CONTRIBUTING §1: PR obligatorio también
  para admins, 1 aprobación de CODEOWNER, los 25 checks de `ViTo CI`, sin force push ni
  borrado.
  - `develop`: ✅ aplicada el 2026-10-19.
  - `main`: ✅ aplicada el 2026-10-19; reglas idénticas a las de `develop`.
  - Documentación: ✅ #49.
- **Cierre:** `gh api repos/AppViTo/ViTo/branches/main --jq .protected` devuelve `true` y
  las reglas de `main` coinciden con las de `develop`.

### T-I17 · Rutas de subida cerradas en producción — ✅ HECHA (#156) · P0 · Principio III, T051 (A3)
- **Por qué:** la constitución exige antimalware y moderación antes de publicar en el
  mosaico, y no existen. La excepción A3 del triage cierra la subida en producción hasta la
  ola del mosaico (Ola 3).
- **Qué:** en el perfil `prod` del gateway, `POST /api/v1/media/**` y los métodos de
  escritura de `/api/v1/mosaic/**` responden `404` con el envelope de ADR-003, sin llegar a
  los servicios. En `dev` y `docker` siguen abiertas.
- **Cierre:** test de perfil (como `RouteFiltersProfileTest`) que compruebe el `404` en
  `prod` y el enrutamiento en `docker`. Se revierte en la Ola 3, junto con el antimalware y
  la moderación, y se cierra la excepción A3.

### T-I18 · Cabeceras de seguridad — ✅ HECHA (#157) · P0 · Principio III, T051 (A4)
- **Qué:** `infrastructure/caddy/Caddyfile`: en `api.` y `live.`,
  `Strict-Transport-Security: max-age=31536000; includeSubDomains`,
  `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer` y quitar `Server`.
- **Alcance (2026-10-23):** la parte web (CSP y HSTS en Pages) pasó a T-I11. La web sigue en
  Vercel, que ignora `_headers`, y el cierre en el navegador requiere Pages (bloqueada por T-I06).
- **Cierre:** `infrastructure/caddy/tests/security-headers.sh` (job Deploy Scripts de CI)
  levanta el Caddyfile real con backends falsos y comprueba con `curl` las cabeceras en
  `api.` y `live.`, también en lo que llega por `reverse_proxy`.

### T-I19 · Un usuario de Mongo por servicio — 🔵 EN CURSO (#302 ✅; falta desplegar) · P1 · Principios II y III, T051 (M12)
- **Hallazgo:** los 10 servicios Java usan el usuario root (`MONGODB_URI` en
  `x-java-service` de `docker-compose.prod.yml`). Si se compromete uno, quedan expuestas
  todas las bases, y nada hace cumplir el Principio II.
- **Qué:** script idempotente `infrastructure/deploy/remote/ensure-service-users.sh` (mismo
  patrón que `ensure-ro-user.sh` de la feature 001) que crea `vito_<svc>` con `readWrite`
  solo en la base del servicio; contraseñas `MONGO_<SVC>_PASSWORD` en el `.env`; un
  `MONGODB_URI` por servicio en el compose. Root queda solo para `mongo-backup` y los
  scripts de operación.
- **Cierre:** cada servicio arranca sano con su usuario; un test de integración comprueba
  que el usuario de event-service no puede leer la base de auth (`vito_db`). Si algún servicio lee la base de otro, se
  registra como deuda del Principio II.
- **Hecho en el PR:** `service-users.js` (lista y lógica, una sola vez) +
  `ensure-service-users.sh` en `cd.yml` y `rollback.yml`, junto a `ensure-ro-user.sh`. El
  mismo `.js` corre en el initdb de `mongodb`, así un volumen vacío (VPS nuevo o
  restauración en otra máquina) ya tiene los usuarios antes del primer `up`. El gateway
  ya no recibe `MONGODB_URI`, y transcode y moderation lo reciben sin credenciales porque hoy
  no usan Mongo. Prueba: `tests/service-users-mongo.bats` contra `mongo:7.0.14`.
- **Antes de desplegar:** agregar las 9 `MONGO_<SVC>_PASSWORD` al secreto `DOTENV_PRODUCTION`.
  Sin ellas, `config -q` falla con código 2 y no se toca nada. El primer despliegue recrea
  `mongodb`, porque cambian su entorno y sus montajes, así que hay que desplegar fuera de evento.
- **Deuda del Principio II:** `chat-service` y `media-service` comparten `vito_db` con
  `auth-service`, así que `vito_chat` y `vito_media` pueden leer `users`. Para cerrarla hay que
  mover cada uno a su propia base (`vito_chat`, `vito_media`) con una migración de datos:
  T-B40.


### T-I20 · Kafka con TLS y ACL por tópico — ⚪ DIFERIDA (Fase Crecimiento) · P2 · Principio III, T051 (A7)
- **Excepción A7:** Kafka usa `SASL_PLAINTEXT` con un solo usuario y sin ACL. Se acepta
  mientras broker y clientes estén en el mismo host, en la red interna de Compose y sin
  puertos publicados (ADR-011 b).
- **Vuelve cuando:** Kafka salga del host (Fase Crecimiento) o el 2027-04-22, lo que pase
  primero.
- **Qué:** listener `SASL_SSL`, un usuario por servicio y ACL por tópico según los
  productores y consumidores de `asyncapi.yaml`.

### T-I21 · Subida al mosaico en producción detrás de una propiedad — ✅ HECHA (#177, #183) · P0 · Principio III, T051 (excepción A3)
- **Por qué:** T-I17 cierra la subida en `prod` por perfil. La excepción A3 la abre solo para
  imágenes re-codificadas y moderables.
- **Qué:** `ClosedUploadRoutesFilter` pasa a depender de una propiedad (cerrada por defecto),
  que se activa con una variable de `.env.prod.example`. Con la propiedad activa: abre
  `POST /api/v1/media/upload` y las escrituras del mosaico que estén en el contrato de la
  Ola 3; lo demás sigue cerrado.
- **Activación en producción:** solo cuando T-B25 y T-B26 estén desplegadas.
- **Cierre:** tests con la propiedad apagada (lo de T-I17 sigue igual) y encendida.

### T-I22 · Reconstruir todas las imágenes desde el CD — ✅ HECHA (#230) · P1 · ADR-011, Principio IX
- **Por qué (hallazgo de T-I14, #167):** `cd.yml` construye solo lo que cambió desde el
  último despliegue exitoso. En un VPS vacío o reconstruido, `deploy.sh` sale con código 4
  por imágenes faltantes; hoy el rodeo de `docs/runbooks/restore.md` compila en el VPS, sin
  Trivy.
- **Qué:** input de `workflow_dispatch` (p. ej. `rebuild_all`) que fuerza la matriz completa
  sin cambiar el flujo normal. Actualizar `restore.md` y `contracts/workflows.md` de la
  feature 001.
- **Cierre:** test de `changed-services.sh` (o del paso de la matriz) con la opción activa;
  actionlint verde.

### T-I23 · Recomendaciones sin servicio en producción — 🟢 READY · P2 · ADR-011
- **Por qué (hallazgo de T-I14):** el contrato publica `GET /recommendations/events` y el
  gateway tiene la ruta, pero ADR-011 deja `recommendation-service` fuera de
  `docker-compose.prod.yml`. En `prod` la llamada cae siempre en el fallback.
- **Qué:** verificar que el fallback responde con el envelope de ADR-003 y que la app degrada
  sin error visible (sección oculta o vacía).
- **Cierre:** test del fallback en el gateway y prueba en la app.

### T-I24 · Registro de imágenes — ⚪ DIFERIDA (Fase Crecimiento) · P2 · ADR-011
- **Por qué (hallazgo de T-I14):** las imágenes viajan como artifacts y solo existen en el
  VPS. Perderlo obliga a recompilar las 13, y eso es lo que más pesa en el RTO.
- **Revisión:** con la Fase Crecimiento o si el ensayo de T-I14 supera el RTO.

### T-I25 · Smoke E2E automático contra producción — ✅ HECHA (#211) · P1 · Principio VI, T-I13
- **Por qué:** el runbook de incidentes pide una prueba de punta a punta manual antes de
  cada evento, y no hay ninguna comprobación automática que detecte una caída del gateway,
  de auth o de la revocación de tokens entre despliegues.
- **Qué:**
  - `scripts/smoke-e2e.mjs`: login → `GET /events?scope=mine|upcoming` → detalle →
    refresh → logout → comprobar que el token revocado da `401`. Valida el envelope de
    ADR-003, la forma de `AuthResponse` (ADR-004) y el array plano (ADR-002).
  - `.github/workflows/smoke.yml`: cron cada 15 min, `workflow_dispatch` y
    `workflow_call`; si faltan los secretos `E2E_*` avisa y se salta.
  - `cd.yml`: job `smoke` tras un despliegue correcto. No bloquea el tag: avisa por
    Telegram/correo (los fallos se tratan en `docs/runbooks/incident.md`).
  - `scripts/smoke-e2e.test.mjs` + paso en el job Contract de `ci.yml`.
- **Alcance:** solo operaciones publicadas en `docs/api/openapi.yaml`. Sin escrituras (no
  hay `DELETE /events` en el contrato y `POST /media/**` está cerrado en `prod` por T-I17).
  WebSocket y QR quedan para cuando exista `asyncapi.yaml` (T-C05).
- **Hallazgo:** `GET /events?scope=` sigue sin implementarse en event-service (el
  controller solo tiene `/my-events` y `/upcoming`); hasta que la Ola 1 lo implemente, el
  smoke lo reporta como `WARN` y no falla. Con `E2E_STRICT=1` sí falla. `GET /events` con
  `size > 100` se recorta en vez de devolver `400` (ADR-008): no se comprueba todavía.
- **Cierre:** un run verde en Actions contra producción con los secretos cargados
  (`docs/runbooks/aprovisionamiento.md`, paso 12) y el job `smoke` de `cd.yml` en verde.

### T-I26 · Arranque de las imágenes Java con el perfil `prod` en CI — ✅ HECHA (#236) · P0 · ADR-011, Principio VI
- **Por qué (incidente del release 2026-10-30, #234):** `mosaic-service` no arrancó en
  producción porque `spring-boot-restclient` estaba en scope `test` y `RestClient.Builder`
  no existía en runtime. Los tests de contexto pasaban (usan el classpath de test) y
  `deploy.sh` hizo rollback (código 5). Sin staging (ADR-011), un error de runtime solo
  aparecía en el VPS. El arreglo es el hotfix #235.
- **Qué:** job `Prod Startup` en `ci.yml`, después de `Docker Build`: carga las 10 imágenes
  Java construidas y las levanta con `docker-compose.prod.yml` (perfil `prod`, Mongo, Redis
  y Kafka con SASL) y los valores ficticios de `infrastructure/deploy/tests/fixtures/`;
  `docker compose up --wait` falla si alguna no llega a `healthy` en
  `/actuator/health/readiness`. Sin Caddy, Alloy, backup ni servicios Python.
- **No hacer:** secretos reales; publicar puertos; tocar el compose de producción.
- **Cierre:** el job falla con `spring-boot-restclient` en scope `test` en
  `backend/mosaic-service/pom.xml` y pasa con el pom de #235; duración razonable frente al
  resto del CI.
- **Verificado:** en #236 (base `develop`, pom roto) el job falló en `mosaic-service` con
  el mismo `RestClient$Builder` de producción y los otros 9 llegaron a `healthy` en ~80 s;
  con el pom de #235 (#237, rama de prueba) pasó. El job dura ~2 min, en paralelo con el
  final de `Docker Build`.

### T-I27 · Vencimiento de las excepciones de Trivy de `mongo-backup` — ✅ HECHA (#278) · P1 · Principio III
- **Por qué:** `.trivyignore` tiene 4 excepciones de la imagen `mongo-backup` (hotfix #192),
  aprobadas por los dos leads con vencimiento el **2026-11-23**: `CVE-2026-78667`,
  `CVE-2026-78669` y `CVE-2026-97031` (Go stdlib y `golang.org/x/net` en
  mongodump/mongorestore de `mongo:7.0`) y `CVE-2026-111943` (`crypto/x509` en esas tools y en
  rclone 1.75.2). La fecha `Vence` es solo un comentario: Trivy no la aplica, así que, si nadie
  la revisa, las excepciones siguen activas sin aprobación vigente. Desde el cierre de A9
  (T-B31) Trivy bloquea siempre, y estas son las únicas excepciones que quedan.
- **Qué:** antes del 2026-11-23, revisar si ya hay arreglo:
  - MongoDB publicó las database tools compiladas con Go >= 1.27.3 y `x/net` >= 0.60.0, y
    rclone tiene una versión compilada con Go >= 1.27.3.
  - **Si lo hay:** subir la imagen base o la versión en `infrastructure/backup/Dockerfile`,
    quitar las excepciones correspondientes de `.trivyignore` y comprobar que el escaneo de
    CI (`Docker Build (mongo-backup)`) da 0 HIGH/CRITICAL.
  - **Si no lo hay:** renovarlas en un PR con la aprobación de los dos leads y una nueva
    fecha, después de confirmar que el motivo sigue siendo válido (red interna sin TLS hacia
    Mongo, rclone solo hacia R2).
  - Opcional: usar la sintaxis `exp:AAAA-MM-DD` de `.trivyignore` para que Trivy deje de
    ignorar el CVE solo cuando vence, en lugar de depender del comentario.
- **No hacer:** quitar las excepciones sin arreglo (bloquearía todo release que reconstruya
  `mongo-backup`) ni extender la fecha sin la aprobación de los dos leads.
- **Cierre:** ninguna excepción de `.trivyignore` con fecha vencida; las que queden, con la
  aprobación de los dos leads vigente; el runbook de despliegue (sección *Si Trivy bloquea el
  release*) sigue siendo correcto.
- **Avance (2026-11-07):** hay arreglo para las 4. `mongo:7.0` trae ahora las database tools
  100.20.0 compiladas con Go 1.27.3 y rclone 1.76.0 (2026-11-06) también; se sube rclone y se
  quitan las 4 excepciones. El escaneo encontró dos hallazgos nuevos que también bloquearían
  cualquier reconstrucción de la imagen: `apt` 2.4.14 (CVE-2026-109518, se parchea con
  `apt-get upgrade` solo desde las fuentes de Ubuntu, como la imagen Java) y CVE-2026-78661 en
  `golang.org/x/net/html` de mongodump/mongorestore, sin tools publicadas con el arreglo. Ese
  queda como única excepción, con `exp:2026-12-23` para que Trivy la deje de ignorar sola
  (T-I29). Trivy 0 HIGH/CRITICAL con `.trivyignore`; dump, copia con rclone y restore probados
  contra un Mongo 7.0 local.

### T-I29 · Vencimiento de la excepción `CVE-2026-78661` de `mongo-backup` — ✅ HECHA (#289; nueva fecha 2027-02-07) · P1 · Principio III
- **Por qué:** `golang.org/x/net/html` (denegación de servicio con HTML armado) en mongodump y
  mongorestore 100.20.0; no aplica porque esos binarios solo hablan BSON con Mongo por la red
  interna. Excepción aprobada por los dos leads en el PR de T-I27 (#278), con `exp:2026-12-23`:
  ese día Trivy vuelve a bloquear cualquier release que reconstruya `mongo-backup`.
- **Qué:** antes del 2026-12-23, ver si MongoDB publicó las tools con `x/net` >= 0.62.0. Si
  sí, reconstruir con la imagen base nueva y quitar la excepción; si no, renovarla con la
  aprobación de los dos leads.
- **Cierre:** `.trivyignore` sin excepciones vencidas y `Docker Build (mongo-backup)` sin
  HIGH/CRITICAL.

### T-I28 · `INVITE_LINK_BASE_URL` y carga de la Ola 1 — 🔵 EN CURSO (T061 ✅ #280; falta el p95, T-B37) · P1 · Principios VII y VIII
- **Qué:** T004, T005 👤 y T061 de [`specs/003-ola-1-eventos-invitaciones`](../../specs/003-ola-1-eventos-invitaciones/tasks.md): la variable en `application.yml` (sin default en
  `prod`), `.env.example`, los dos Compose y los fixtures de Prod Startup; un lead la agrega a
  `DOTENV_PRODUCTION` antes del release; escenarios k6 de RSVP concurrente y de vista previa.
- **Avance:** T004 en #248 (con T003 de T-B34). T005 ✅ 2026-11-01: la variable está en
  `DOTENV_PRODUCTION` de los tres Environments y en la copia del gestor. T061 (2026-11-07): los
  escenarios `ola-1-rsvp.js` y `ola-1-preview.js` corren contra el stack local. Cupo nunca
  superado (20, 50 y 150 asistentes); vista previa con p95 de 159 ms y límite del gateway
  correcto. El p95 del RSVP no se cumple en local y destapó T-B37. Falta medirlo en un entorno
  representativo después de T-B37.
- **Cierre:** Prod Startup en verde con la variable; k6 sin cupos superados y dentro de los SLO.

### T-I30 · `AUTH_SERVICE_URI`, carga y tablero de la Ola 2a — 🔴 BLOQUEADA por T-B39 (T004 ✅ #284) · P1 · Principios VI, VII y VIII
- **Qué:** T004, T056 y T057 de [`specs/004-ola-2a-social-busqueda`](../../specs/004-ola-2a-social-busqueda/tasks.md): `AUTH_SERVICE_URI` para `social-service` en
  `application.yml` y los dos Compose (sin `.env.example` ni fixtures de Prod Startup: tiene
  default y en Compose va fija, como `EVENT_SERVICE_URI`); escenario k6
  `ola-2a-social.js`; paneles de `429` de la búsqueda y de la llamada `social` → `auth` en Grafana.
- **Cierre:** Prod Startup en verde con la variable; k6 dentro de los SLO en un entorno
  representativo.
