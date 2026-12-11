---

description: "Tareas de la Ola 2b del contrato: check-in con QR dinámico"
---

# Tasks: Ola 2b del contrato — check-in con QR dinámico

**Input**: Design documents from `/specs/005-ola-2b-checkin-qr/`

**Prerequisites**: plan.md, spec.md, research.md (R1–R19), data-model.md,
contracts/ola-2b-operations.md, quickstart.md

**Tests**: obligatorios (Principio IV). TDD en la lógica crítica: formato y firma del QR, ventana de
tiempo, validación atómica, ingreso manual y sincronización sin conexión. La prueba se escribe primero
y se ve fallar.

**Organization**: por historia de usuario. Cada tarea lleva su **dueño** al inicio de la descripción,
según CODEOWNERS:

- **[Alex]** = agente de Alex Villa: contrato (`docs/api/**`, inventario) y app Flutter (`frontend/**`),
  incluido el canal nativo de llaves.
- **[Bernardo]** = sesión de backend de Bernardo: `backend/**`, infraestructura y CI.
- 👤 = tarea manual de un lead (aprobaciones, secretos, pruebas en dispositivo). El agente la prepara y
  verifica, pero no ejecuta ni ve secretos.

**Rutas abreviadas:** `CS/` = `backend/checkin-service/src/main/java/com/vito/checkin/`,
`CS-test/` = `backend/checkin-service/src/test/java/com/vito/checkin/`,
`ES/` = `backend/event-service/src/main/java/com/vito/event/`,
`ES-test/` = `backend/event-service/src/test/java/com/vito/event/`,
`AS/` = `backend/auth-service/src/main/java/com/vito/auth/`,
`AS-test/` = `backend/auth-service/src/test/java/com/vito/auth/`, `GW/` = `backend/api-gateway/`,
`APP/` = `frontend/vito_app/lib/`, `APP-test/` = `frontend/vito_app/test/`,
`AND/` = `frontend/vito_app/android/app/src/main/kotlin/com/vito/vito_app/`,
`IOS/` = `frontend/vito_app/ios/Runner/`, `FX/` = `docs/api/fixtures/`. Fixtures con el nombre
`<operationId>[.<variante>].<status>.json` (convención de `FX/README.md`).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: se puede hacer en paralelo (otros archivos, sin dependencias pendientes)
- **[Story]**: historia de la spec (US1–US8)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: aprobaciones, requisitos previos y preparación que no cambian comportamiento.

- [ ] T001 👤 [Bernardo] y [Alex] Aprobar D-08 de la Ola 2b con el alcance de `spec.md` y ratificar las decisiones R6, R7 y R14 de `research.md`. Registrarlo en `docs/roadmap/decisions-pending.md` (fila D-08: "Olas 1, 2a, 2b y 3 aprobadas") y en el encabezado de `docs/roadmap/endpoint-inventory.md`
- [ ] T002 👤 [Alex] y [Bernardo] PR aparte de la enmienda de la constitución (R14): en `.specify/memory/constitution.md`, Principio III, "Los tokens QR DEBEN usar un par de claves distinto (RSA) del de sesión" pasa a "Los códigos QR DEBEN firmarse con un par de claves asimétricas distinto del de sesión (RSA o ECDSA P-256)"; versión 1.4.0 → 1.5.0 y Sync Impact Report. Aprobación de los dos leads (Governance). Bloquea T008
- [ ] T003 [Bernardo] Requisito previo T-B36: outbox y sobre versionado de `event-events` en `event-service` (`RSVP_CHANGED`, `EVENT_CANCELLED`, `EVENT_UPDATED`), declarados en `docs/api/asyncapi.yaml`. Es una tarea propia del backlog; esta ola solo depende de ella (bloquea T028)
- [ ] T004 [Alex] Abrir el issue `contract-change` de la Ola 2b enlazando la spec y crear la rama `contract/ola-2b` desde `develop` (después de cortar el release 0.3.0)
- [ ] T005 [P] [Bernardo] Testcontainers MongoDB y Kafka (`testcontainers-mongodb`, `testcontainers-kafka`, scope `test`, versión del BOM de Spring Boot) en `backend/checkin-service/pom.xml`, y la clase base `CS-test/support/ContainersTest.java` con `@ServiceConnection`, siguiendo `backend/social-service`
- [ ] T006 [P] [Bernardo] Variables por entorno: `EVENT_SERVICE_URI` y `AUTH_SERVICE_URI` para `checkin-service` (`backend/checkin-service/src/main/resources/application.yml`), y `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `MAIL_FROM` para `auth-service`; en `.env.example`, `docker-compose.yml`, `docker-compose.prod.yml` (DNS de Compose) y `infrastructure/deploy/tests/fixtures/` para el job Prod Startup. El servicio falla al arrancar si falta un secreto (Principio III)
- [ ] T007 👤 [Bernardo] Elegir el proveedor SMTP (R7) con plan gratis para el volumen de Tracción, crear las credenciales y cargarlas en `DOTENV_PRODUCTION` de los 3 Environments y en el gestor de contraseñas

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: el contrato completo de la ola (Principio I), los vectores de prueba compartidos y las
piezas que usan varias historias.

**⚠️ CRITICAL**: ninguna historia se implementa en backend ni en la app hasta que el PR de contrato
(T008–T017) esté mergeado.

### Contrato (un solo PR en `contract/ola-2b`, dueño Alex; requiere T001 y T002)

- [ ] T008 [Alex] Requiere T002 mergeada: sin la enmienda, la constitución vigente prohíbe ES256 para los QR. Schemas en `docs/api/openapi.yaml` según `contracts/ola-2b-operations.md`: `IssueTicketRequest`, `RebindTicketRequest`, `Ticket` (`status` enum `ACTIVE`, `USED`, `REVOKED`; `windowSeconds` 15; `moves` 0–3; `serverTime` y `maxEndAt` en date-time), `ValidateRequest`, `ManualCheckInRequest`, `ValidationResult` (`result` enum de R16 con `MANUAL_LOCKED`), `GateSettings` (`opensMinutesBefore` 0–1440 múltiplo de 15, por defecto 180; `closurePolicy` enum `ON_CONFIRM`, `AUTOMATIC`, por defecto `ON_CONFIRM`; `maxDurationMinutes` 60–10080 o null), `CheckInStats`, `CheckInEntry`, `GateList`, `OfflineSyncRequest` (máx. 200 ítems) y `OfflineSyncResult`. Descripción en cada uno: "Nunca correo, teléfono ni ubicación"
- [ ] T009 [Alex] Paths de emisión en `docs/api/openapi.yaml`, tag `Check-in`: `issueTicket`, `getMyTicket` y `rebindTicket` (`401 REAUTH_REQUIRED` si el token tiene más de 5 minutos, R17), con `operationId`, ejemplos y `ErrorResponse` en cada 4xx según la tabla de `contracts/ola-2b-operations.md`
- [ ] T010 [Alex] Paths de la puerta: `validateCheckIn`, `searchPendingGuests` (`query` de 3 a 50 caracteres, máximo 10 resultados), `manualCheckIn`, `getCheckInStats`, `listRecentCheckIns` y `getCheckInReport` (filtros `method` y `outcome`), en `docs/api/openapi.yaml`
- [ ] T011 [Alex] Paths de puertas y personal: `addGateStaff` (`409` con más de 20), `removeGateStaff`, `listGateStaff`, `getGateSettings`, `updateGateSettings` (merge-patch; `409` si el evento está finalizado; `closesAt` no puede pasar de `maxEndAt`), `confirmGateClosure` y `finishEventCheckIn`, en `docs/api/openapi.yaml`
- [ ] T012 [Alex] Paths P2: `getGateList` (`since` como cursor opaco) y `syncOfflineCheckIns`, en `docs/api/openapi.yaml`
- [ ] T013 [Alex] Frames nuevos en `/ws/checkin/{eventId}` de `docs/api/asyncapi.yaml`: `GATE_SETTINGS_UPDATED`, `SCANNER_CLOSED`, `GATES_REOPENED`, `EVENT_FINISHED`, `STAFF_REMOVED` y `TICKET_REVOKED`, con su fixture en `FX/ws/` y el canal limitado al organizador y al personal; el mock WS (`scripts/mock-ws.mjs` y `scripts/mock-ws.test.mjs`) sirve los frames nuevos para que la app pruebe sin backend
- [ ] T014 [Alex] Fixtures 2xx y de error de las 18 operaciones en `FX/checkin/`, sin datos personales más allá de nombre y usuario de ejemplo
- [ ] T015 [Alex] Vectores de prueba compartidos en `docs/api/test-vectors/qr-vectors.json` (fuera de `FX/`, porque `npm run contract` rechaza archivos que no son de una operación): llave P-256 de prueba, códigos `VT1.…` válidos, vencidos, con firma alterada, de otro evento y con versión de llave vieja, cada uno con su resultado esperado (R1). Los usan T019 (Dart) y T026 (Java)
- [ ] T016 [Alex] `docs/api/CONVENTIONS.md` §9: límites de tasa de check-in (FR-030a) y del ingreso manual (30 búsquedas por minuto y 10 correos fallidos por hora por persona de puerta; 3 fallos por invitado, FR-021h)
- [ ] T017 [Alex] `docs/roadmap/endpoint-inventory.md`: check-in pasa a `CONTRATO (Ola 2b)`; las 3 operaciones internas (`my-access` ampliado, `email-match`, `notifications/ticket-moved`) como `INTERNO`; las 9 rutas retiradas como `RETIRAR`

### App: base común (tras el merge del contrato, dueño Alex)

- [ ] T018 [P] [Alex] Modelos y pruebas de contrato Dart de los schemas de T008 en `APP/features/checkin/data/models/` y `APP-test/contract/checkin_contract_test.dart` contra `FX/checkin/`
- [ ] T019 [P] [Alex] TDD: `QrCodec` en `APP/features/checkin/domain/qr_codec.dart` (armar `VT1.<base64url>` con versión, `ticketId`, `eventId`, versión de llave, ventana `floor(epoch/15)` y firma `r‖s` sobre `vito-checkin-v1` + campos; parsear y validar formato y ventana ±1). Prueba con los vectores de T015 en `APP-test/features/checkin/qr_codec_test.dart`
- [ ] T020 [P] [Alex] `ServerClock` en `APP/features/checkin/domain/server_clock.dart`: desfase con `serverTime` y detección de cambio de reloj con el reloj monotónico (más de 60 s de diferencia, R4); pruebas en `APP-test/features/checkin/server_clock_test.dart`
- [ ] T021 [P] [Alex] Canal `vito/ticket_keys` en Android, `AND/TicketKeysPlugin.kt`: crear llave EC P-256 en `AndroidKeyStore` (StrongBox si existe, si no TEE), firmar `SHA256withECDSA` devolviendo `r‖s`, borrar, e informar `isInsideSecureHardware` (R2). Alias `vito-ticket-<ticketId>-<keyVersion>`
- [ ] T022 [P] [Alex] Canal `vito/ticket_keys` en iOS, `IOS/TicketKeysPlugin.swift`: llave P-256 en Secure Enclave con `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`; sin enclave, en el Keychain; mismas operaciones que T021
- [ ] T023 [Alex] Envoltorio Dart `APP/features/checkin/data/ticket_keys.dart` del canal, con una implementación falsa para pruebas en `APP-test/features/checkin/fakes.dart`. La llave privada nunca cruza al código Dart (FR-003)

### Backend: base común (tras el merge del contrato, dueño Bernardo)

- [ ] T024 [Bernardo] Retirar de `checkin-service` el `CheckInController` actual, `QRCodeServiceImpl` (HMAC y `qr.secret`), la geolocalización del ticket, las 7 rutas sin contrato y la publicación de `checkin-events` (`KafkaCheckInEventPublisher`, sin outbox; R19) (FR-031, FR-028, FR-032), en `CS/`
- [ ] T025 [Bernardo] Modelos y adaptadores Mongo de `data-model.md` en `CS/domain/model/` y `CS/infrastructure/adapter/outbound/persistence/`: `tickets` (índice único `{eventId, userId}`, `{eventId, updatedAt}`, TTL `{expireAt}`), `check_in_records` (`{eventId, scannedAt: -1}`, único parcial `{clientScanId}`, TTL), `event_snapshots`, `accepted_guests` (único `{eventId, userId}`), `gate_settings` y `gate_staff` (único `{eventId, userId}`), con los índices declarados en código (Principio VII)
- [ ] T026 [Bernardo] TDD: `QrCode` en `CS/domain/qr/QrCode.java` (parseo de `VT1.…`, ventana ±1 de 15 s contra la hora del servidor, verificación ES256 con `java.security` sobre `vito-checkin-v1` + campos). Prueba con los vectores de T015 en `CS-test/domain/qr/QrCodeTest.java`
- [ ] T027 [Bernardo] `my-access` ampliado en `ES/domain/model/EventAccess.java` y `ES/infrastructure/adapter/inbound/rest/InternalEventController.java` con `status`, `startDate` y `endDate` (R6), con prueba en `ES-test/`; y el adaptador `CS/infrastructure/adapter/outbound/event/EventDirectoryAdapter.java` (`RestClient` reenviando el Bearer, timeout corto, `503` con envelope si falla)
- [ ] T028 [Bernardo] Consumidor de `event-events` (requiere T003) en `CS/infrastructure/adapter/inbound/messaging/EventEventsListener.java`: actualiza `event_snapshots` y `accepted_guests`; con `EVENT_UPDATED` refresca fechas con `my-access` (R6). Cumple el Principio V: deduplica por el `eventId` del sobre, 3 reintentos con espera creciente y Dead Letter Topic `event-events.checkin.dlt`. Prueba con Testcontainers Kafka en `CS-test/` (mensaje repetido, error transitorio y mensaje que va al DLT)
- [ ] T029 [P] [Bernardo] Adaptador `CS/infrastructure/adapter/outbound/directory/AuthUserDirectoryAdapter.java` con `getUsersByIds` (Ola 2a) para nombres y avatares (R9)
- [ ] T030 [Bernardo] Autorización por recurso en `CS/application/service/EventRoleResolver.java`: organizador (de `event_snapshots`) y personal activo (de `gate_staff`); `403` con envelope en cualquier otro caso (FR-011, FR-021)
- [ ] T031 [P] [Bernardo] Límites de tasa por ruta de check-in en `GW/src/main/resources/application.yml` según CONVENTIONS §9 (FR-030a), con `Retry-After`
- [ ] T032 [P] [Bernardo] Retirar `POST /events/{id}/check-in` y `GET /events/{id}/qr-code` de `event-service` (`ES/infrastructure/adapter/inbound/rest/`) y `publishCheckIn` de `ES/infrastructure/adapter/outbound/messaging/KafkaEventPublisher.java`, con sus pruebas (FR-031, FR-032)

- [ ] T033 [Bernardo] Carga inicial en `CS/application/service/EventBootstrapService.java` (R18): al abrir la gestión de puertas o emitir la primera entrada, si no hay copia, carga el evento con `my-access`, los aceptados con `listEventAttendees` (Bearer del organizador) y sus nombres con `getUsersByIds` (T029) en `event_snapshots` y `accepted_guests`; idempotente. Prueba en `CS-test/application/service/EventBootstrapTest.java` con aceptados anteriores a la ola
**Checkpoint**: contrato mergeado, vectores compartidos, modelos y piezas comunes listos.

---

## Phase 3: User Story 1 - El invitado acepta y recibe su entrada (Priority: P1) 🎯 MVP

**Goal**: quien acepta la invitación obtiene una entrada ligada a una llave de su teléfono.

**Independent Test**: un invitado acepta y en menos de 5 s ve "Tu entrada"; el servidor tiene la entrada
con la llave pública de su teléfono (spec US1).

### Tests for User Story 1

- [ ] T034 [P] [US1] [Bernardo] Prueba de controlador de `issueTicket` y `getMyTicket` contra `FX/checkin/` en `CS-test/infrastructure/adapter/inbound/rest/TicketControllerTest.java`
- [ ] T035 [P] [US1] [Bernardo] TDD del servicio en `CS-test/application/service/TicketIssuanceTest.java`: solo `ACCEPTED` (FR-001), idempotente (FR-002), reactivación de una entrada `REVOKED` con `keyVersion` + 1, aceptados de antes de la ola (FR-006), `hardwareBacked` guardado (FR-003a)

### Implementation for User Story 1

- [ ] T036 [US1] [Bernardo] Emisión en `CS/application/service/TicketService.java`: comprueba el RSVP con `my-access` (una llamada por emisión), crea o devuelve la entrada, guarda la llave pública y responde `serverTime` y `maxEndAt`
- [ ] T037 [US1] [Bernardo] `TicketController` en `CS/infrastructure/adapter/inbound/rest/TicketController.java` con `issueTicket` y `getMyTicket`
- [ ] T038 [P] [US1] [Alex] Datasource y repositorio de entradas en `APP/features/checkin/data/` (`issueTicket`, `getMyTicket`) y almacenamiento seguro de la entrada (`ticketId`, `eventId`, `keyVersion`, desfase, `maxEndAt`) con `flutter_secure_storage`
- [ ] T039 [US1] [Alex] Flujo de emisión en `APP/features/checkin/presentation/bloc/ticket_cubit.dart`: al aceptar el RSVP (pantalla de detalle de la Ola 1) y al abrir un evento aceptado sin entrada, crear la llave (T023) y pedir la entrada; pruebas en `APP-test/features/checkin/ticket_cubit_test.dart`

**Checkpoint**: US1 funciona y se prueba sola.

---

## Phase 4: User Story 2 - El invitado muestra su QR dinámico, incluso sin conexión (Priority: P1)

**Goal**: el QR cambia cada 15 s, se genera sin red y no se puede capturar donde el sistema lo permite.

**Independent Test**: en modo avión, "Tu entrada" muestra un QR que cambia cada 15 s y un escáner en
línea lo acepta (spec US2).

### Tests for User Story 2

- [ ] T040 [P] [US2] [Alex] Pruebas de widget en `APP-test/features/checkin/ticket_page_test.dart`: el QR cambia en cada ventana con el reloj falso, se genera sin red, la cuenta regresiva y el mensaje "Abre la app para ver tu entrada" en web

### Implementation for User Story 2

- [ ] T041 [US2] [Alex] `TicketPage` en `APP/features/checkin/presentation/pages/ticket_page.dart`: firma con la llave (T023), codifica con `QrCodec` (T019) usando `ServerClock` (T020), renueva cada 15 s con cuenta regresiva, `qr_flutter` (ya está)
- [ ] T042 [US2] [Alex] Protección de la pantalla: `screen_protector` 1.5 (Android `FLAG_SECURE`; iOS oculta el QR al grabar o duplicar y avisa tras una captura), `screen_brightness` 2.1 y `wakelock_plus` 1.8 al entrar, restaurando al salir (FR-009, FR-009a), en `APP/features/checkin/presentation/pages/ticket_page.dart` y `frontend/vito_app/pubspec.yaml`
- [ ] T043 [US2] [Alex] En web, `TicketPage` muestra solo "Abre la app para ver tu entrada" (FR-010); aviso "conéctate para corregir la hora" si `ServerClock` detecta un cambio de reloj

**Checkpoint**: US1 y US2 entregan una entrada usable en la puerta.

---

## Phase 5: User Story 3 - El personal de puerta valida el ingreso en línea (Priority: P1)

**Goal**: validación atómica en menos de 200 ms p99 e ingreso manual con correo.

**Independent Test**: el organizador escanea a un invitado y ve "Bienvenido" con nombre y foto; el
mismo QR otra vez da "ya se usó" (spec US3).

### Tests for User Story 3

- [ ] T044 [P] [US3] [Bernardo] TDD de `ValidationService` en `CS-test/application/service/ValidationServiceTest.java`: un caso por resultado de R16 (admitido, ya usada, vencido, no válido, anulada, llave vieja, otro evento, puertas sin abrir y cerradas por política, evento cancelado), nombre de usuario cuando falta el nombre visible, marca `unprotectedDevice`
- [ ] T045 [P] [US3] [Bernardo] Prueba de concurrencia en `CS-test/application/service/DoubleCheckInTest.java`: 1 000 validaciones simultáneas de la misma entrada, mezclando QR e ingreso manual, admiten exactamente una (FR-013, SC-005)
- [ ] T046 [P] [US3] [Bernardo] TDD del ingreso manual en `CS-test/application/service/ManualCheckInTest.java`: búsqueda de 3 caracteres y 10 resultados entre aceptados sin entrar; correo que coincide y que no; `MANUAL_LOCKED` tras 3 fallos por invitado (solo el organizador sigue); límites por persona de puerta de 30 búsquedas por minuto y 10 fallos por hora (FR-021c, FR-021h); el correo nunca se registra

### Implementation for User Story 3

- [ ] T047 [US3] [Bernardo] `ValidationService` en `CS/application/service/ValidationService.java`: formato, ventana y firma en memoria, luego `findOneAndUpdate({_id, eventId, status: ACTIVE, keyVersion}, {$set: {status: USED, …}})` y registro en `check_in_records`; ajustes de puertas desde una caché en memoria por evento (R5); nombre, usuario y foto de la respuesta desde `accepted_guests` (FR-015). Sin llamadas a otros servicios (FR-014)
- [ ] T048 [US3] [Bernardo] `ValidationController` en `CS/infrastructure/adapter/inbound/rest/ValidationController.java` con `validateCheckIn` (`200` con `result`, R16) y emisión de `CHECK_IN` y `STATS_UPDATE` por el canal en vivo
- [ ] T049 [P] [US3] [Bernardo] Operación interna `POST /internal/v1/users/{userId}/email-match` en `AS/infrastructure/adapter/inbound/rest/InternalUserController.java`: normaliza (recorte y minúsculas), compara en tiempo constante, responde `{match}`, nunca devuelve ni registra el correo (R8); prueba en `AS-test/`. Sin ruta en el gateway
- [ ] T050 [US3] [Bernardo] Ingreso manual en `CS/application/service/ManualCheckInService.java` y su controlador: `searchPendingGuests` sobre `accepted_guests`, `manualCheckIn` con `email-match`, contadores en Redis (`manual:fail:{eventId}:{userId}`, `manual:fail:staff:{userId}`, `manual:search:staff:{userId}`) y entrada `USED` sin llave para quien no tenía (R8, R9)
- [ ] T051 [US3] [Alex] `ScannerPage` en `APP/features/checkin/presentation/pages/scanner_page.dart` con `mobile_scanner` (ya está): revisión local de formato y ventana (y de firma si hay lista, FR-012a), llamada a `validateCheckIn`, pantalla de resultado con nombre, foto de perfil y aviso de "dispositivo sin protección"; `scannerId` generado y guardado en el almacenamiento seguro (R11). Pruebas de bloc en `APP-test/features/checkin/scanner_cubit_test.dart`
- [ ] T052 [US3] [Alex] Ingreso manual en `APP/features/checkin/presentation/pages/manual_check_in_page.dart`: búsqueda de 3 letras, campo de correo, resultados `EMAIL_MISMATCH` y `MANUAL_LOCKED`, sin mostrar nunca un correo

**Checkpoint**: la P1 de la puerta funciona con QR y manual.

---

## Phase 6: User Story 4 - "No voy a asistir" anula la entrada (Priority: P1)

**Goal**: un cambio de RSVP o una cancelación anulan la entrada sin intervención manual.

**Independent Test**: un invitado cambia a "No voy" y su último QR se rechaza como anulada en menos de
1 minuto (spec US4, SC-006).

### Tests for User Story 4

- [ ] T053 [P] [US4] [Bernardo] Prueba en `CS-test/infrastructure/adapter/inbound/messaging/RevocationTest.java`: `RSVP_CHANGED` a `DECLINED` o `MAYBE` anula; `EVENT_CANCELLED` anula todas; volver a aceptar reactiva con llave nueva; mensajes repetidos no duplican

### Implementation for User Story 4

- [ ] T054 [US4] [Bernardo] Anulación en `CS/application/service/RevocationService.java` llamada por el consumidor de T028: `status: REVOKED`, `revokedReason`, `updatedAt`, y frame `TICKET_REVOKED` por el canal en vivo
- [ ] T055 [US4] [Alex] En la app, al sincronizar (abrir el evento o volver la red), si la entrada está `REVOKED`, borrar la entrada y su llave (FR-018) y quitar "Tu entrada", en `APP/features/checkin/presentation/bloc/ticket_cubit.dart`; prueba en `APP-test/features/checkin/ticket_cubit_test.dart`. Sin ninguna opción de transferir (FR-016)

**Checkpoint**: P1 segura ante cambios de respuesta y cancelaciones.

---

## Phase 7: User Story 5 - El organizador designa personal de puerta (Priority: P1)

**Goal**: personal de puerta, apertura y cierre de puertas con su política, y finalización del evento.

**Independent Test**: el organizador designa a alguien que puede escanear; al quitarlo, sus validaciones
se rechazan; el cierre sigue la política elegida (spec US5).

### Tests for User Story 5

- [ ] T056 [P] [US5] [Bernardo] Pruebas en `CS-test/application/service/GateStaffTest.java`: designar es idempotente, máximo 20 (`409`), quitar rechaza validaciones desde ese momento y emite `STAFF_REMOVED` (FR-020, FR-020a)
- [ ] T057 [P] [US5] [Bernardo] Pruebas en `CS-test/application/service/GateSettingsTest.java`: apertura por defecto 3 h; `closesAt` ≤ `maxEndAt`; política `ON_CONFIRM` (cada escáner sigue hasta confirmar) y `AUTOMATIC` (todos cierran a la hora); reapertura al mover el cierre; sin hora de cierre, hasta finalizar o `maxEndAt`; duración máxima por defecto (fin del evento o inicio + 24 h); finalizar es irreversible (FR-021a, FR-021e, FR-021f, FR-021g)

### Implementation for User Story 5

- [ ] T058 [US5] [Bernardo] Personal de puerta en `CS/application/service/GateStaffService.java` y su controlador (`addGateStaff`, `removeGateStaff`, `listGateStaff` con `UserSummary` de T029)
- [ ] T059 [US5] [Bernardo] Ajustes y cierre en `CS/application/service/GateSettingsService.java` y su controlador (`getGateSettings`, `updateGateSettings`, `confirmGateClosure`, `finishEventCheckIn`), con los frames `GATE_SETTINGS_UPDATED`, `SCANNER_CLOSED`, `GATES_REOPENED` y `EVENT_FINISHED`, e invalidación de la caché de T047
- [ ] T060 [US5] [Bernardo] Fin del evento en `CS/infrastructure/scheduling/EventEndJob.java` (R13): al finalizar o al cumplirse `maxEndAt`, borra las llaves públicas, fija `expireAt` = fin + 90 días y guarda los totales (FR-028a)
- [ ] T061 [US5] [Alex] Pantalla "Puertas" del organizador en `APP/features/checkin/presentation/pages/gates_page.dart`: buscar y designar personal con `searchUsers` (Ola 2a), apertura, hora y política de cierre, duración máxima, qué escáneres confirmaron, y "Finalizar el evento" con confirmación explícita de lo que se borra (FR-021e)
- [ ] T062 [US5] [Alex] En `ScannerPage`, aviso de cierre según la política (confirmar o "Las puertas cerraron"), con `confirmGateClosure`, y reacción a los frames de T059
- [ ] T063 [US5] [Alex] Fin del evento en el teléfono del invitado (FR-018a) en `APP/features/checkin/data/ticket_cleanup.dart`: al recibir el fin o al abrir la app pasado `maxEndAt`, borra la llave y la entrada, aun sin red; el evento muestra "Asististe" o "No asististe"

**Checkpoint**: varias puertas, cierre configurable y fin de evento con borrado.

---

## Phase 8: User Story 6 - Mover mi entrada a otro teléfono (Priority: P1)

**Goal**: mover la entrada con reautenticación, aviso por correo y límite de 3.

**Independent Test**: el QR del teléfono nuevo se acepta y el del viejo da "anulada" (spec US6).

### Tests for User Story 6

- [ ] T064 [P] [US6] [Bernardo] TDD en `CS-test/application/service/RebindTest.java`: token con más de 5 minutos da `401 REAUTH_REQUIRED` (R17); llave nueva con `keyVersion` + 1; código con la versión vieja da `REVOKED`; cuarto movimiento `403`; entrada usada `409`; se pide el correo de aviso

### Implementation for User Story 6

- [ ] T065 [US6] [Bernardo] `rebindTicket` en `CS/application/service/TicketService.java` y `TicketController`, con el claim `iat` del token y la llamada a `notifications/ticket-moved` (sin bloquear la respuesta si el correo falla; se registra el fallo)
- [ ] T066 [P] [US6] [Bernardo] Correo en `auth-service`: puerto `AS/domain/port/outbound/MailSender.java`, adaptador SMTP con Spring Mail en `AS/infrastructure/adapter/outbound/mail/`, y la operación interna `POST /internal/v1/users/{userId}/notifications/ticket-moved` (R7), con prueba usando un servidor SMTP de prueba en `AS-test/`
- [ ] T067 [US6] [Alex] Flujo "Mover mi entrada a este teléfono" en `APP/features/checkin/presentation/pages/ticket_page.dart`: pide la contraseña con `loginUser`, crea la llave nueva y llama a `rebindTicket`; en el teléfono viejo, al conectarse, muestra "Tu entrada se movió a otro teléfono" y borra la llave

**Checkpoint**: P1 completa sin perder entradas por cambio de teléfono.

---

## Phase 9: User Story 7 - El organizador sigue el ingreso en vivo (Priority: P1)

**Goal**: estadísticas, últimos en entrar y reporte, actualizados en vivo.

**Independent Test**: con el tablero abierto, una validación en otra puerta sube el contador en menos
de 3 s (spec US7).

### Tests for User Story 7

- [ ] T068 [P] [US7] [Bernardo] Pruebas del canal en `CS-test/infrastructure/websocket/CheckInWebSocketTest.java`: solo organizador y personal se conectan (otro usuario: cierre); los frames de esta ola llegan a quien corresponde (`STAFF_REMOVED` solo a esa persona)

### Implementation for User Story 7

- [ ] T069 [US7] [Bernardo] `getCheckInStats`, `listRecentCheckIns` (paginado, más reciente primero) y `getCheckInReport` (filtros por forma y resultado) en `CS/application/service/CheckInQueryService.java` y su controlador (FR-022, FR-022a)
- [ ] T070 [US7] [Bernardo] `CS/infrastructure/websocket/CheckInWebSocketHandler.java`: autorización por evento (T030) y reparto de los frames con Redis Pub/Sub (canal `checkin:{eventId}`) + WebSocket (R10, Principio V)
- [ ] T071 [US7] [Alex] Tablero en `APP/features/checkin/presentation/pages/check_in_dashboard_page.dart` con el canal en vivo (reconexión y puesta al día sin recargar) y la pantalla de reporte para el organizador; reemplaza `checkin_stats_widget.dart` (FR-033)

**Checkpoint**: P1 completa (US1–US7). Se puede liberar.

---

## Phase 10: User Story 8 - Validar sin conexión cuando cae la red del recinto (Priority: P2)

**Goal**: lista blanca, validación sin red, sincronización con prueba firmada y borrado en tres niveles.

**Independent Test**: un escáner en modo avión valida 3 entradas y rechaza una repetida; al volver la
red, los 3 ingresos aparecen en el tablero (spec US8).

### Tests for User Story 8

- [ ] T072 [P] [US8] [Bernardo] TDD de la sincronización en `CS-test/application/service/OfflineSyncTest.java`: prueba firmada válida e inválida (`REJECTED_NO_PROOF`), ventana que no coincide con `scannedAt`, dobles ingresos (`DUPLICATE`, gana el más temprano), entrada anulada (`ADMITTED_REVOKED`), personal quitado (`REJECTED_STAFF_REMOVED`) e idempotencia por `clientScanId` (FR-026, FR-026a, FR-026b, FR-020a)
- [ ] T073 [P] [US8] [Alex] Pruebas de la validación sin conexión en `APP-test/features/checkin/offline_validator_test.dart`: firma con la llave de la lista, entrada repetida en el mismo teléfono, reloj manipulado deja de validar (FR-025a), borrado por confirmación de cierre, finalización y `maxEndAt` (FR-027)

### Implementation for User Story 8

- [ ] T074 [US8] [Bernardo] `getGateList` incremental por `updatedAt` en `CS/application/service/GateListService.java` y su controlador: llaves, estados, nombre a mostrar, marca de dispositivo sin protección, ajustes, `serverTime` y cursor; nunca correos (FR-024, FR-021d)
- [ ] T075 [US8] [Bernardo] `syncOfflineCheckIns` en `CS/application/service/OfflineSyncService.java`: verifica cada firma con `QrCode` (T026) y la ventana contra `scannedAt`, resuelve conflictos y deja todo en `check_in_records` (R12)
- [ ] T076 [US8] [Alex] Lista blanca en el escáner, `APP/features/checkin/data/gate_list_store.dart`: descarga incremental, cifrada en el almacenamiento seguro, sin mostrarse como lista (FR-024), y actualización con `TICKET_REVOKED`
- [ ] T077 [US8] [Alex] Validación sin conexión en `APP/features/checkin/domain/offline_validator.dart` y cola de ingresos pendientes; sincronización al volver la red con `syncOfflineCheckIns`; confirmación de cierre sin red (FR-025, FR-025a, FR-026)
- [ ] T078 [US8] [Alex] Borrado de la lista en tres niveles en `APP/features/checkin/data/gate_list_store.dart`: al confirmar el cierre, al recibir `EVENT_FINISHED` o `STAFF_REMOVED` y, aun sin red, al cumplirse `maxEndAt`; conserva solo los ingresos pendientes, sin nombres (FR-027, FR-020a)

**Checkpoint**: P2 completa.

---

## Phase 11: Polish & Cross-Cutting Concerns

- [ ] T079 [P] [Bernardo] Prueba automática de privacidad (SC-008) en `CS-test/PrivacyTest.java` y en `npm run contract`: ningún log, respuesta ni fixture contiene un QR completo, firma, llave, correo, teléfono o ubicación
- [ ] T080 [P] [Bernardo] Observabilidad: métricas Micrometer de latencia de `validateCheckIn`, resultados por tipo, ingresos manuales, fallos de correo y retraso del consumidor Kafka; panel en el tablero de Grafana (T-I13). Logs con `ticketId` técnico y resultado solamente (FR-029)
- [ ] T081 [P] [Bernardo] Escenario k6 `backend/load-tests/ola-2b-checkin.js` (R15): 150 entradas con llaves de `k6/experimental/webcrypto`, 4 escáneres, 1 000 dobles ingresos; umbrales `p(99) < 200 ms` y cero dobles admisiones (SC-003, SC-005)
- [ ] T082 👤 [Alex] Prueba en dispositivos reales (Android e iOS) de los pasos 3.3, 3.4 y 3.9 de `quickstart.md`: QR sin red, bloqueo de capturas, brillo y mover la entrada (junto con T-F09)
- [ ] T083 👤 [Bernardo] y [Alex] Recorrer `quickstart.md` completo contra el stack local y pegar la salida en el PR de cierre de la ola, con los tiempos medidos de SC-001 (paso 3.1), SC-006 (paso 3.8) y SC-009 (paso 3.14)
- [ ] T084 [Alex] Cerrar en `docs/roadmap/tasks.md` T-C07 Ola 2b y las tareas de esta ola; registrar los riesgos aceptados de la spec como hallazgos

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 (D-08) y T002 (constitución) antes del contrato; T003 (T-B36) antes de T028.
- **Foundational (Phase 2)**: el contrato (T008–T017) bloquea todo lo demás. Después, la base de la app
  (T018–T023) y la del backend (T024–T033) avanzan en paralelo.
- **User Stories (Phases 3–10)**: dependen de la fase 2. US1 antes que US2 (la entrada) y que US3 (qué
  validar). US4, US5, US6 y US7 dependen de US1 y US3. US8 depende de US3 y US5.
- **Polish (Phase 11)**: al final, salvo T080 y T081, que pueden empezar con US3.

### User Story Dependencies

- **US1**: tras la fase 2. Sin dependencias de otras historias.
- **US2**: tras US1 (necesita una entrada guardada).
- **US3**: tras US1; la app puede probar contra Prism antes.
- **US4**: tras US1 y T028 (consumidor de Kafka).
- **US5**: tras US3 (cierre y personal actúan sobre la validación).
- **US6**: tras US1 y T066 (correo).
- **US7**: tras US3.
- **US8 (P2)**: tras US3 y US5.

### Within Each User Story

- Las pruebas se escriben primero y se ven fallar (TDD en la lógica crítica).
- Modelos antes que servicios; servicios antes que controladores; backend y app en paralelo contra el mock.

### Parallel Opportunities

- En la fase 2: T018–T022 (app) en paralelo con T024–T033 (backend).
- En cada historia: las pruebas marcadas [P] y las tareas de app y backend marcadas [P].
- US4, US6 y US7 pueden avanzar a la vez una vez lista US3.

---

## Parallel Example: User Story 3

```text
# Pruebas en paralelo:
T044 ValidationServiceTest · T045 DoubleCheckInTest · T046 ManualCheckInTest

# Implementación en paralelo (otros archivos):
T049 email-match en auth-service · T051 ScannerPage en la app
```

---

## Implementation Strategy

### MVP First

1. Fase 1 (D-08, constitución, T-B36) y contrato (T008–T017) mergeados.
2. US1 + US2 + US3: entrada, QR dinámico y validación en línea.
3. **Validar** con quickstart §3.1–3.7: ya sirve para una prueba controlada.

### Incremental Delivery

1. MVP (US1–US3).
2. US4 (anulación) + US5 (puertas y personal) + US6 (cambio de teléfono) + US7 (tablero): P1 completa,
   lista para un evento real.
3. US8 (P2, sin conexión): contingencia para recintos con mala señal.
4. Polish: privacidad, observabilidad, k6 y quickstart completo.

### Mapeo a `docs/roadmap/tasks.md`

Se registran en `docs/roadmap/tasks.md` con el PR de esta spec:

| Backlog | Dueño | Tareas de esta feature | Estado inicial |
|---------|-------|------------------------|----------------|
| T-C12 · Contrato de la Ola 2b | Agente de Alex | T004, T008–T017, T084 | 🟡 RFC (requiere T001 y T002) |
| T-F14 · App de la Ola 2b | Agente de Alex | T018–T023, T038–T043, T051–T052, T055, T061–T063, T067, T071, T073, T076–T078, T082 | 🔴 BLOQUEADA por T-C12 |
| T-B41 · `checkin-service` de la Ola 2b | Bernardo | T005, T024–T026, T028–T030, T033–T037, T044–T048, T050, T053–T054, T056–T060, T064–T065, T068–T070, T072, T074–T075, T079 | 🔴 BLOQUEADA por T-C12 y T-B36 |
| T-B42 · `auth-service`: comprobación de correo y avisos por correo | Bernardo | T049, T066 | 🔴 BLOQUEADA por T-C12 |
| T-B43 · `event-service`: `my-access` ampliado y retiro de rutas de check-in | Bernardo | T027, T032 | 🔴 BLOQUEADA por T-C12 |
| T-I31 · SMTP, variables, gateway, carga y tablero de la Ola 2b | Bernardo | T006, T007, T031, T080, T081 | 🔴 BLOQUEADA por T-C12 |
| T-B36 · Outbox de `event-events` (requisito previo) | Bernardo | T003 | Pasa a 🟢 READY (T-C05 ✅ #336) |

T001, T002 y T083 son compartidas por los dos leads.

---

## Notes

- Cada bloque del mapeo es un PR a `develop`, sin apilar (CONTRIBUTING §2); el de la constitución y el
  de contrato primero. Nada se mergea antes de cortar el release 0.3.0.
- Los vectores de T015 son la fuente única del formato del QR: si cambian, cambian a la vez Dart y Java.
- Docker apagado = pruebas de Testcontainers saltadas: revisar `skipped="0"` en los reportes.
- Commit tras cada tarea o grupo lógico; marcar `[X]` aquí y el estado en `tasks.md` del roadmap en el
  mismo PR.
