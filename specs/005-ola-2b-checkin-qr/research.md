# Research: Ola 2b — check-in con QR dinámico

Fase 0 de [plan.md](./plan.md). Cada punto resuelve una incógnita técnica de la
[spec](./spec.md) con el formato Decisión / Por qué / Alternativas. Los puntos marcados
**(aprobada por Alex el 2026-12-10; Bernardo la ratifica en D-08)** necesitan aprobación antes de `/speckit-tasks`.

## R1. Formato del código QR y firma

- **Decisión:** el QR lleva un texto alfanumérico `VT1.<base64url>` con estos campos binarios:
  versión (1 byte), `ticketId` (12 bytes), `eventId` (12 bytes), versión de llave (1 byte), ventana
  de tiempo (`floor(epochSegundos / 15)`, 4 bytes) y firma ES256 en formato crudo `r‖s` (64 bytes).
  La firma cubre la cadena `vito-checkin-v1` más todos los campos anteriores (separación de dominio).
  Total: unos 94 bytes, 128 caracteres; entra en un QR versión 8 con corrección M, fácil de leer de
  pantalla a cámara.
- **Por qué:** binario compacto = QR pequeño (FR-007, SC-003). La versión de llave permite rechazar al
  instante un código del teléfono anterior tras mover la entrada (FR-019). La separación de dominio
  impide reutilizar una firma de otro contexto.
- **Alternativas:** JWT/JWS (más de 300 caracteres, QR denso y lento de leer); CBOR/COSE (estándar pero
  agrega una dependencia en los dos lados por pocos bytes de ahorro); RSA-2048 (firma de 256 bytes, QR
  versión 13 o más; descartado al elegir ES256, ver R14).

## R2. Llave en el teléfono (Android Keystore y iOS Secure Enclave)

- **Decisión:** un canal de plataforma propio (`vito/ticket_keys`), de unas 150 líneas por plataforma:
  - **Android:** `KeyPairGenerator` EC P-256 en `AndroidKeyStore`, `PURPOSE_SIGN`, `SHA256withECDSA`,
    intento con StrongBox y si no, TEE; `KeyInfo.isInsideSecureHardware` dice si es hardware.
  - **iOS:** `SecKeyCreateRandomKey` con `kSecAttrTokenIDSecureEnclave` y
    `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`; si el equipo no tiene Secure Enclave
    (simulador, equipos viejos), llave P-256 en el Keychain sin enclave.
  - Alias por entrada: `vito-ticket-<ticketId>-<keyVersion>`. La app solo pide "crear llave", "firmar
    bytes", "borrar llave" y "¿es hardware?"; la privada nunca cruza al código Dart (FR-003).
  - El resultado "¿es hardware?" se envía al emitir la entrada como `hardwareBacked` (FR-003a). Es
    autodeclarado: sin verificación de integridad (riesgo aceptado en la spec).
- **Por qué:** los plugins de pub.dev revisados guardan secretos (`flutter_secure_storage`) pero no
  firman con una llave no exportable dentro del hardware; firmar en Dart (`pointycastle`,
  `cryptography`) exige tener la privada en memoria, que es justo lo que la spec prohíbe.
- **Alternativas:** `cryptography`/`pointycastle` con la llave cifrada en `flutter_secure_storage`
  (la llave pasa por memoria de la app; queda solo para pruebas en el escritorio); un plugin de terceros
  poco mantenido (riesgo de abandono en un componente de seguridad).

## R3. Bloqueo de capturas, brillo y pantalla encendida

- **Decisión:** `screen_protector` 1.5 (FLAG_SECURE en Android; en iOS, protección contra captura y
  aviso de grabación), `screen_brightness` 2.1 (brillo máximo y restaurar al salir) y `wakelock_plus`
  1.8 (pantalla encendida), solo en la pantalla "Tu entrada" (FR-009, FR-009a).
- **Por qué:** paquetes mantenidos en 2026 que cubren las tres necesidades sin código nativo propio.
- **Alternativas:** `no_screenshot` (equivalente; menos funciones en iOS); código nativo propio (más
  mantenimiento sin ganancia).

## R4. Hora del servidor y cambios de reloj

- **Decisión:** toda respuesta de entrada y de lista blanca trae `serverTime`. La app guarda
  `desfase = serverTime − horaDelTeléfono` y además el par (hora de pared, reloj monotónico del
  sistema: `SystemClock.elapsedRealtime` en Android, `systemUptime` en iOS). Al generar o validar sin
  conexión, compara cuánto avanzaron los dos relojes; si difieren en más de 60 s, alguien cambió la
  hora y el escáner deja de validar sin conexión hasta reconectar (FR-005, FR-025a). En el invitado,
  el mismo control solo muestra el aviso "conéctate para corregir la hora".
- **Por qué:** el reloj monotónico no se puede cambiar desde los ajustes; detecta la manipulación sin
  depender de la red.
- **Alternativas:** NTP en el teléfono (necesita red, que es justo lo que puede faltar).

## R5. Validación atómica en menos de 200 ms p99

- **Decisión:** `validateCheckIn` hace, en memoria, el formato, la ventana (±1, FR-012) y la firma con
  la llave pública de la entrada (una lectura por `_id`), y luego un único
  `findOneAndUpdate({_id, eventId, status: ACTIVE, keyVersion}, {$set: {status: USED, checkedInAt,
  checkedInBy, method}})`. Si no actualiza, una segunda lectura explica por qué (ya usada, anulada,
  llave vieja). Los ajustes de puertas y el estado del evento se leen de una caché en memoria por evento
  que se invalida con cada cambio (R6, R10). Sin llamadas a otros servicios (FR-014).
- **Por qué:** la verificación ES256 tarda menos de 1 ms; el costo real es una lectura y una escritura
  en Mongo por índice primario. Es el patrón atómico del Principio VII.
- **Alternativas:** Redis como fuente del estado (rápido, pero duplica la verdad y complica la
  recuperación); verificar la firma solo en el escáner (descartado en la aclaración 1).

## R6. Cómo se entera `checkin-service` de RSVP, cancelación y fechas (FR-017) — **(aprobada por Alex el 2026-12-10; Bernardo la ratifica en D-08)**

- **Decisión:**
  1. **Al emitir la entrada** (una vez por invitado), `checkin-service` llama a
     `GET /internal/v1/events/{eventId}/my-access` reenviando el Bearer del invitado (T-B33). Se
     amplía la respuesta con `status`, `startDate` y `endDate`. Ahí se comprueba el RSVP `ACCEPTED`
     (FR-001) y se guarda la copia local del evento.
  2. **Después**, `checkin-service` consume `event-events` (`RSVP_CHANGED`, `EVENT_CANCELLED`,
     `EVENT_UPDATED`). Eso exige **T-B36** (outbox y sobre versionado en `event-service`), porque el
     AGENT-BRIEF prohíbe consumidores nuevos sin él. Con T-C05 cerrada (#336), T-B36 queda READY.
     `EVENT_UPDATED` no trae las fechas: al recibirlo, se piden una vez a `my-access`.
  3. Con un evento `RSVP_CHANGED` a algo distinto de `ACCEPTED`, la entrada pasa a anulada y se avisa
     por el canal en vivo (R10). Cumple SC-006 (menos de 1 minuto) con la latencia normal de Kafka.
  4. El consumidor cumple el Principio V: deduplica por el `eventId` del sobre, reintenta de forma
     acotada (3 intentos con espera creciente) y envía lo que sigue fallando al Dead Letter Topic
     `event-events.checkin.dlt`.
- **Por qué:** es el camino del Principio V y no agrega llamadas en la validación (ADR-016).
- **Alternativas:** que `event-service` llame por HTTP a un `/internal` de `checkin-service` en cada
  cambio (sin outbox se pierde un aviso si falla la llamada; habría que inventar reintentos); que
  `checkin-service` consulte a `event-service` periódicamente (necesita una credencial de servicio, que
  no existe).
- **Si T-B36 se atrasa:** la ola puede salir con la emisión y la validación, pero sin la anulación
  automática (FR-017 y SC-006 quedan pendientes). No se recomienda abrir puertas a un evento real así.

## R7. Correo al mover la entrada (FR-019a) — **(aprobada por Alex el 2026-12-10; Bernardo la ratifica en D-08)**

- **Hallazgo:** ningún servicio envía correos hoy (no hay `spring-boot-starter-mail` ni proveedor).
- **Decisión:** el dueño del correo es `auth-service` (ADR-004), así que el envío vive ahí:
  un puerto `MailSender` con un adaptador SMTP y una operación interna
  `POST /internal/v1/users/{userId}/notifications/ticket-moved` que llama `checkin-service`. El proveedor
  SMTP (con plan gratis para el volumen de Tracción) se elige en una tarea de infraestructura con su
  secreto en el `.env` de producción. Sirve también para la recuperación de contraseña del triage del
  2026-10-28.
- **Alternativas:** dejar el aviso solo en el teléfono anterior hasta tener correo (más simple, pero
  contradice la decisión 4 de la revisión de seguridad); notificaciones push (no hay FCM/APNs
  configurados; más trabajo que SMTP).

## R8. Comprobación del correo en el ingreso manual (FR-021c, FR-021h)

- **Decisión:** operación interna de `auth-service`
  `POST /internal/v1/users/{userId}/email-match` con `{email}` → `{match: boolean}`. Normaliza (recorta
  y pasa a minúsculas) y compara en tiempo constante. Nunca devuelve ni registra el correo. Los
  contadores (3 fallos por invitado y evento; 10 fallos por hora y 30 búsquedas por minuto por persona
  de puerta) viven en Redis con expiración, en `checkin-service`.
- **Por qué:** el correo no sale de su dueño (ADR-004, Principio II); `checkin-service` solo sabe "sí" o
  "no". Redis ya está en el stack para los límites de tasa.
- **Alternativas:** guardar un hash del correo en `checkin-service` (un hash de correo se revierte por
  fuerza bruta y sería una copia de dato personal).

## R9. Invitados aceptados y nombres en `checkin-service`

- **Hallazgo:** la búsqueda del ingreso manual y las "pendientes" de las estadísticas necesitan a todos
  los aceptados, también a quienes nunca abrieron la app (no tienen entrada).
- **Decisión:** `checkin-service` mantiene una copia de los aceptados por evento (`eventId`, `userId`,
  estado) alimentada por `RSVP_CHANGED` (R6) y cargada al configurar las puertas con
  `listEventAttendees` (Ola 1, con el Bearer del organizador). Los nombres (usuario, nombre visible,
  avatar) se piden a `auth-service` por lotes con `getUsersByIds` (Ola 2a) al armar la lista blanca y se
  guardan solo mientras dure el evento; se borran según la retención (FR-028a). Un ingreso manual de
  alguien sin entrada crea una entrada ya usada, sin llave.
- **Alternativas:** pedir los nombres en cada búsqueda (una llamada por búsqueda; aceptable, pero la
  lista blanca los necesita igual).

## R10. Canal en vivo y frames nuevos (FR-023, FR-023a)

- **Decisión:** se agregan a `/ws/checkin/{eventId}` en `asyncapi.yaml`: `GATE_SETTINGS_UPDATED`
  (apertura, hora y política de cierre, duración máxima), `SCANNER_CLOSED` (qué escáner confirmó),
  `GATES_REOPENED`, `EVENT_FINISHED`, `STAFF_REMOVED` (dirigido a esa persona) y `TICKET_REVOKED` (para
  que los escáneres con lista la actualicen sin esperar). El canal solo acepta al organizador y al
  personal del evento. El reparto usa Redis Pub/Sub (canal `checkin:{eventId}`) + WebSocket desde el
  inicio, como exige el Principio V para el realtime de check-in; Redis ya está en `checkin-service`.
  Así funciona igual con una o varias instancias.
- **Alternativas:** que el escáner consulte cada pocos segundos (más carga y más latencia).

## R11. Identidad del escáner

- **Decisión:** escáner = (persona de puerta, `scannerId`). El `scannerId` es un UUID que la app genera
  la primera vez que abre el modo escáner y guarda en el almacenamiento seguro. La confirmación del
  cierre (FR-021f), los ingresos y la sincronización van por `scannerId`.
- **Alternativas:** identificar por persona (no distingue si alguien usa dos teléfonos).

## R12. Lista blanca y sincronización sin conexión (P2)

- **Decisión:** `getGateList?since=<cursor>` devuelve las entradas cambiadas desde el cursor (`ticketId`,
  llave pública P-256 sin comprimir en base64url, versión de llave, estado, nombre a mostrar, marca de
  dispositivo sin protección) más los ajustes de puertas, `serverTime` y el cursor nuevo.
  `syncOfflineCheckIns` recibe lotes con `clientScanId` (UUID, idempotencia), `scannedAt`, `scannerId` y
  el código firmado presentado. El servidor verifica cada firma y que la ventana coincida con `scannedAt`
  (±1 ventana); resuelve dobles ingresos por el `scannedAt` más temprano y deja el resto en el reporte
  (FR-026, FR-026a, FR-026b).
- **Alternativas:** subir solo `ticketId` y hora (permite inventar ingresos; descartado).

## R13. Borrado y retención (FR-018a, FR-021g, FR-027, FR-028a)

- **Decisión:** en el servidor, al finalizar el evento o al cumplirse la duración máxima, una tarea
  programada borra las llaves públicas y fija `expireAt = fin + 90 días` en los ingresos; un índice TTL
  de Mongo los borra solo. Antes de borrar, se guardan los totales del evento. En los teléfonos, la app
  programa el borrado con la duración máxima que viaja en la entrada y en la lista, y lo ejecuta también
  al abrirse si el plazo ya pasó (no depende de la red).
- **Alternativas:** borrar a mano (se olvida); un trabajo nocturno sin TTL (más código).

## R14. Enmienda a la constitución (FR-004) — **(aprobada por Alex el 2026-12-10; Bernardo la ratifica en D-08)**

- **Decisión:** Principio III pasa de "Los tokens QR DEBEN usar un par de claves distinto
  (RSA) del de sesión" a "Los códigos QR DEBEN firmarse con un par de claves asimétricas distinto del de
  sesión (RSA o ECDSA P-256)". Versión 1.4.0 → 1.5.0 (MINOR: amplía una regla sin quitar garantías). Va en
  su propio PR antes del contrato de la ola, con aprobación de los dos leads (Governance).
- **Por qué:** con llaves por dispositivo y QR de 15 s, ES256 da la misma garantía que RSA con un QR
  legible.

## R15. Prueba de carga (SC-003, SC-005)

- **Decisión:** `backend/load-tests/ola-2b-checkin.js`, en el mismo formato de `ola-2a-social.js`.
  Prepara 150 entradas con llaves generadas por k6 (`k6/experimental/webcrypto`, ECDSA P-256), simula 4
  escáneres con 150 validaciones y 1 000 intentos de doble ingreso, y exige `p(99) < 200 ms` en
  `validateCheckIn` y cero dobles admisiones.

## R16. Resultado de la validación: códigos HTTP

- **Decisión:** `validateCheckIn` y `manualCheckIn` responden `200` con un campo `result` (`ADMITTED`,
  `ALREADY_USED`, `EXPIRED_CODE`, `INVALID_CODE`, `REVOKED`, `WRONG_EVENT`, `GATES_NOT_OPEN`,
  `GATES_CLOSED`, `EVENT_CANCELLED`, `EMAIL_MISMATCH`, `MANUAL_LOCKED`) para todo resultado de la puerta, porque son
  respuestas esperadas del flujo y la app las muestra igual. Los `4xx` con envelope (ADR-003) quedan para
  errores del cliente: `401`, `403` (no es organizador ni personal), `404` (evento inexistente), `400`
  (cuerpo inválido) y `429`.
- **Alternativas:** un `4xx` por cada rechazo (mezcla "la entrada no sirve" con "la petición está mal"
  y complica las métricas de error del gateway).

## R17. Reautenticación para mover la entrada (FR-019a)

- **Decisión:** la app pide la contraseña con el login normal (`loginUser`) y usa el access token nuevo
  para `rebindTicket`. `checkin-service` exige que el token se haya emitido hace menos de 5 minutos
  (claim `iat`); si no, responde `401 REAUTH_REQUIRED`. La contraseña nunca llega a `checkin-service`.
- **Por qué:** la contraseña solo la conoce su dueño, `auth-service` (ADR-004); no hace falta una
  operación nueva y el login ya tiene límite de intentos.
- **Alternativas:** mandar la contraseña en el cuerpo de `rebindTicket` (expone la contraseña a otro
  servicio); una operación interna de verificación de contraseña en `auth-service` (más superficie sin
  ganancia).

## R18. Carga inicial de aceptados y del evento (R9)

- **Decisión:** cuando el organizador abre la gestión de puertas (o se emite la primera entrada), y si no
  hay copia, `checkin-service` carga el evento con `my-access` y los aceptados con `listEventAttendees`
  (Ola 1, reenviando el Bearer del organizador), y sus nombres con `getUsersByIds`. Desde ahí, la copia
  se mantiene con `event-events` (R6). Sin esta carga, quien aceptó antes de que existiera el
  consumidor no aparecería en el ingreso manual ni en "pendientes".
- **Alternativas:** reprocesar el tópico desde el principio (el outbox de T-B36 no trae el historial
  anterior a su despliegue).

## R19. Publicación de ingresos (FR-032)

- **Decisión:** se retira la publicación actual de `checkin-events` (`KafkaCheckInEventPublisher`, sin
  sobre ni outbox) y `publishCheckIn` de `event-service`. Los ingresos quedan en `check_in_records`.
  Cuando el mosaico u otro servicio necesite consumirlos, se agrega el outbox con el sobre del Principio V
  en esa tarea.
- **Alternativas:** mantener la publicación sin outbox (incumple el Principio V); hacer el outbox ahora
  (trabajo sin consumidor).

