# Implementation Plan: Ola 2b del contrato — check-in con QR dinámico

**Branch**: `contract/ola-2b-spec` | **Date**: 2026-12-10 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/005-ola-2b-checkin-qr/spec.md`

## Summary

Publicar en el contrato y luego implementar 18 operaciones de `checkin-service` y 6 frames nuevos en
`/ws/checkin/{eventId}`: entrada por invitado aceptado con llave P-256 generada y guardada en el
teléfono (Keystore o Secure Enclave), QR que cambia cada 15 s firmado con ES256 sin conexión,
validación en línea atómica (un `findOneAndUpdate`, sin llamadas a otros servicios), personal de
puerta, apertura y cierre de puertas configurables, ingreso manual con comprobación del correo en
`auth-service`, seguimiento en vivo y, como P2, lista blanca y sincronización con prueba firmada.
`checkin-service` se entera de los cambios de RSVP, cancelación y fechas consumiendo `event-events`
con el outbox de **T-B36**. Se retiran las 7 rutas actuales de check-in y las 2 de `event-service`.
Requiere enmendar la constitución (ES256) y un proveedor de correo nuevo en `auth-service`. Ver
[research.md](./research.md).

## Technical Context

**Language/Version**: Java 21 + Spring Boot 4.0.9 en `checkin-service`, `event-service`,
`auth-service` y `api-gateway`; Dart/Flutter 3.47 en `frontend/vito_app`, con canal de plataforma en
Kotlin (Android) y Swift (iOS) para las llaves.

**Primary Dependencies**: Spring Data MongoDB, Spring Kafka (consumidor de `event-events`, nuevo en
`checkin-service`), Spring Data Redis (contadores de FR-021h), `RestClient` para `my-access`,
`email-match` y `getUsersByIds`, verificación ECDSA con `java.security` (sin librerías nuevas), Spring
Mail en `auth-service` (nuevo). App: `mobile_scanner` y `flutter_secure_storage` (ya están),
`screen_protector`, `screen_brightness`, `wakelock_plus` (nuevos) y el canal `vito/ticket_keys` (R2).

**Storage**: MongoDB de `checkin-service` (`vito_checkin`): `tickets`, `check_in_records`,
`event_snapshots`, `accepted_guests`, `gate_settings`, `gate_staff`, con índices únicos y TTL
([data-model.md](./data-model.md)). Redis para contadores y límites de tasa. Teléfonos: almacenamiento
seguro y Keystore/Keychain.

**Testing**: JUnit 5 + Testcontainers (MongoDB, Kafka) en `checkin-service`; pruebas de concurrencia de
la validación (SC-005); pruebas de controlador contra los fixtures; `npm run contract` y
`npm run test:mock-ws`; `flutter test` con la firma y el formato del QR (vectores fijos compartidos con
el backend); pruebas manuales en dispositivo (quickstart §3–4); k6 (R15).

**Target Platform**: VPS con Docker Compose (ADR-011); app Android e iOS (el QR no se muestra en la
web).

**Project Type**: web-service (microservicios) + app móvil.

**Performance Goals**: `validateCheckIn` < 200 ms p99 en el servidor; escaneo → resultado < 1 s p95;
rechazo local < 300 ms con lista (SC-003); anulación visible en < 1 min (SC-006).

**Constraints**: sin llamadas síncronas a otros servicios al validar con QR (FR-014); la llave privada
nunca sale del teléfono (FR-003); nunca QR, firma, llave, correo, teléfono ni ubicación en logs o
respuestas (FR-029, SC-008); un solo ingreso por entrada con concurrencia (FR-013).

**Scale/Scope**: 18 operaciones REST, 6 frames WS, 3 operaciones internas, 1 consumidor Kafka, 9 rutas
retiradas, ~40 fixtures, 1 canal de plataforma nativo y 5 pantallas en la app (tu entrada, escáner,
puertas, tablero, ingreso manual).

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principio | Cumplimiento | Estado |
|-----------|--------------|--------|
| I. Contrato primero | Nada se implementa antes del PR `contract/ola-2b` con D-08 de la Ola 2b y 1 CODEOWNER, incluidos los frames de `asyncapi.yaml`. Las operaciones internas se registran como `INTERNO` en el inventario, igual que `my-access` (T-B33). Sin `schemathesis` (ver Complexity Tracking) | ⚠️ |
| II. Hexagonal y servicios autónomos | `checkin-service` no lee bases ajenas: copia del evento y de los aceptados por eventos (R6, R9); el correo se compara en `auth-service` (R8). Puertos de salida `EventDirectory`, `UserDirectory`, `EmailVerifier`, `TicketMovedNotifier` | ✅ |
| III. Seguridad por defecto | Llaves por dispositivo no exportables; firma verificada dos veces (escáner y servidor); autorización por recurso (organizador y personal del evento); reautenticación para mover la entrada; límites de FR-021h y FR-030a. **ES256 en lugar de RSA requiere la enmienda R14** | ⚠️ |
| IV. Calidad verificable | TDD en la lógica crítica (formato y firma del QR, ventana, validación atómica, ingreso manual, sincronización); vectores de prueba compartidos entre Dart y Java; Testcontainers; prueba de concurrencia de 1 000 dobles ingresos; k6. Cobertura medida a mano (sin JaCoCo en CI) | ⚠️ |
| V. Mensajería confiable | `checkin-service` consume `event-events` solo con el outbox y el sobre versionado de **T-B36** (dependencia dura). El `USER_CHECKED_IN` que publica `checkin-service` sigue sin outbox (ver Complexity Tracking). Realtime por el canal WS; Redis Pub/Sub si se escala a más de una instancia | ⚠️ |
| VI. Observabilidad | Métricas: latencia de `validateCheckIn`, resultados por tipo, ingresos manuales, fallos de correo, retraso del consumidor Kafka. Logs con `ticketId` técnico y resultado; nunca el código, la firma, la llave, el correo ni nombres (FR-029) | ✅ |
| VII. Rendimiento | Validación con una lectura y un `findOneAndUpdate` por índice primario; ajustes de puertas en caché en memoria; listas paginadas; escenario k6 `ola-2b-checkin.js` (R15) | ✅ |
| VIII. Entrega inmutable | Sin servicios nuevos; variables nuevas por entorno (`SMTP_*` en `auth-service`, `AUTH_SERVICE_URI` y `EVENT_SERVICE_URI` en `checkin-service`) en `.env.example` y Compose | ✅ |
| IX. Privacidad | Sin geolocalización; llaves públicas borradas al terminar; ingresos con datos personales 90 días con TTL, luego solo totales; listas en teléfonos con borrado en tres niveles; el correo nunca sale de `auth-service` | ✅ |
| X. Simplicidad | Tres paquetes Flutter mantenidos, un canal nativo pequeño y un proveedor SMTP; sin tecnologías nuevas en el backend | ✅ |

**Resultado del gate:** pasa con desviaciones justificadas en *Complexity Tracking* y dos condiciones
previas al contrato: la enmienda de la constitución (R14) y T-B36 mergeada.

**Decisiones aprobadas (2026-12-10, Alex; Bernardo las ratifica en D-08):** T-B36 es requisito previo de
la ola (R6); se agrega un proveedor SMTP en `auth-service` (R7); la enmienda de la constitución va en un
PR aparte antes del contrato (R14).

**Re-check tras la fase 1 (2026-12-10):** el diseño agrega dos dependencias de infraestructura que el
Principio X debe aceptar: el proveedor SMTP (R7) y el canal nativo de llaves (R2). Las dos están
justificadas abajo. No hay otras desviaciones nuevas.

## Project Structure

### Documentation (this feature)

```text
specs/005-ola-2b-checkin-qr/
├── plan.md                            # Este archivo
├── research.md                        # Fase 0: R1–R16
├── data-model.md                      # Fase 1: colecciones, índices, transiciones
├── quickstart.md                      # Fase 1: validación de extremo a extremo
├── contracts/ola-2b-operations.md     # Fase 1: insumo de openapi.yaml y asyncapi.yaml
├── checklists/requirements.md
└── tasks.md                           # Fase 2 (/speckit-tasks)
```

### Source Code (repository root)

```text
.specify/memory/constitution.md        # Principio III: ES256 permitido para QR (R14, PR aparte)
docs/api/
├── openapi.yaml                       # 18 operaciones, tag Check-in, schemas de contracts/
├── asyncapi.yaml                      # 6 frames nuevos en /ws/checkin/{eventId}
├── CONVENTIONS.md                     # §9: límites de tasa de check-in e ingreso manual
└── fixtures/checkin/, fixtures/ws/
docs/roadmap/endpoint-inventory.md     # check-in a CONTRATO (Ola 2b); 3 operaciones INTERNO; 9 retiradas

backend/checkin-service/src/main/java/com/vito/checkin/
├── domain/model/                      # Ticket, CheckInRecord, GateSettings, GateStaff, EventSnapshot, AcceptedGuest
├── domain/qr/                         # QrCode: parseo, ventana y verificación ES256 (R1)
├── domain/port/outbound/              # EventDirectory, UserDirectory, EmailVerifier, TicketMovedNotifier, Live
├── application/service/               # emisión, validación atómica, ingreso manual, puertas, sincronización
└── infrastructure/
    ├── adapter/inbound/rest/          # CheckInController nuevo (se retira el actual)
    ├── adapter/inbound/messaging/     # consumidor de event-events (con T-B36)
    ├── adapter/outbound/              # RestClient a event y auth; Redis; Mongo con índices y TTL
    ├── websocket/                     # frames nuevos, solo organizador y personal
    └── scheduling/                    # fin del evento y borrado de llaves (R13)
backend/event-service/                 # my-access ampliado; se retiran check-in y qr-code
backend/auth-service/                  # email-match, ticket-moved, MailSender SMTP
backend/api-gateway/                   # límites de tasa por ruta de check-in
backend/load-tests/ola-2b-checkin.js   # R15

frontend/vito_app/
├── android/app/src/main/kotlin/…/TicketKeysPlugin.kt   # Keystore (R2)
├── ios/Runner/TicketKeysPlugin.swift                   # Secure Enclave (R2)
└── lib/features/checkin/
    ├── data/                          # datasource del contrato, almacenamiento seguro, lista blanca (P2)
    ├── domain/                        # QrCodec (mismo formato que el backend), reloj con desfase
    └── presentation/                  # tu entrada, escáner, puertas, tablero, ingreso manual
```

**Structure Decision**: sin servicios nuevos (Principio X). `checkin-service` es dueño del QR, el
check-in, el personal y las puertas (ADR-016); `event-service`, del RSVP y del evento; `auth-service`,
de la identidad y el correo (ADR-004).

| Bloque | Dueño |
|--------|-------|
| Contrato (`openapi.yaml`, `asyncapi.yaml`, fixtures, CONVENTIONS, inventario) | Agente de Alex (pista C) |
| App Flutter y canal nativo de llaves | Agente de Alex (pista F) |
| `checkin-service`, `event-service` (`my-access`, retiro de rutas), `auth-service` (internas y correo) | Sesión de Bernardo (pista B) |
| T-B36 (outbox de `event-events`) | Sesión de Bernardo (pista B, dependencia previa) |
| Proveedor SMTP, variables, gateway, índices en producción, k6 y tablero | Sesión de Bernardo (pista I) |
| Enmienda de la constitución | Los dos leads |

**Orden:** enmienda de la constitución y T-B36 → contrato → (backend ∥ app contra el mock de Prism y el
mock WS) → integración, quickstart y k6. La P1 (US1–US7) puede salir en un release sin la P2 (US8).

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| III: ES256 en lugar de RSA para los QR | Con llaves por dispositivo y QR de 15 s, la firma de 64 bytes deja un QR legible de pantalla a cámara; RSA lo hace denso y lento | Mantener RSA empeora la lectura en la puerta (SC-003). Se resuelve con la enmienda R14, no con una excepción permanente |
| V: `USER_CHECKED_IN` de `checkin-service` sin outbox ni sobre | No tiene consumidor todavía (el mosaico quedó fuera de la ola) | Hacer el outbox de `checkin-service` aquí suma trabajo sin consumidor; va con el primer consumidor, igual que en la Ola 2a |
| X: proveedor SMTP nuevo en `auth-service` | FR-019a (aviso al dueño al mover la entrada); también lo necesita la recuperación de contraseña | Sin correo, el dueño solo se entera cuando abre el teléfono viejo. Posponer el correo se descartó (R7, aprobada el 2026-12-10) |
| X: canal de plataforma nativo (Kotlin y Swift) | La llave privada no debe salir del hardware (FR-003) y ningún paquete revisado firma con una llave no exportable | Firmar en Dart exige la privada en memoria (R2) |
| I y IV: sin `schemathesis` ni JaCoCo en CI | Transversales a todos los servicios (O-19), igual que en las olas 1 y 2a | Montarlos solo para esta ola deja la regla a medias |
