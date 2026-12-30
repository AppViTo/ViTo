# Feature Specification: Ola 2b del contrato — check-in con QR dinámico

**Feature Branch**: `contract/ola-2b-spec`

**Created**: 2026-12-10

**Status**: Draft

**Input**: User description: "Ola 2b del contrato (T-C07, D-08): check-in con QR dinámico. Ticket solo al aceptar la invitación; llave ligada al dispositivo (el teléfono genera un par de llaves y la privada nunca sale de él); QR dinámico tipo TOTP que cambia cada 15 s y se genera sin conexión; bloqueo de capturas; sin transferencias, 'No voy a asistir' revoca la entrada; validación en línea con marca atómica de 'Usado' (< 200 ms p99) y, como contingencia, validación sin conexión con lista blanca y sincronización; el organizador designa personal de puerta y sigue el ingreso en vivo. P1 = emisión, QR dinámico y validación en línea; P2 = modo sin conexión. Tareas separadas por dueño: T-C y T-F para el agente de Alex Villa; T-B y T-I para la sesión de Bernardo."

**Fuente**: `docs/roadmap/endpoint-inventory.md` (sección Check-in / QR, Ola 2), ADR-016
(QR y check-in → `checkin-service`; validar un QR no puede depender de una llamada síncrona a otro
servicio por escaneo), constitución Principios III, VI, VII y IX y observación O-07,
`asyncapi.yaml` (canal `/ws/checkin/{eventId}`, T-C05 #336), spec 003 (RSVP de la Ola 1).

**Decisiones del lead frontend (2026-12-10, Alex Villa; Bernardo las ratifica al aprobar D-08 de la
Ola 2b)**:

- **Entrada solo al aceptar.** Solo quien acepta la invitación (desde la app o por enlace, siempre con
  cuenta) recibe una entrada. "Tal vez" y "No voy" no la reciben. Una entrada por persona y evento.
- **Llave ligada al dispositivo.** El teléfono genera un par de llaves asimétricas al recibir la entrada.
  La llave privada nunca sale del teléfono; el servidor guarda solo la pública.
- **QR dinámico cada 15 segundos**, firmado por el teléfono y generado sin conexión (mecanismo
  equivalente a TOTP). Firma ES256: requiere enmendar la constitución, que hoy pide RSA para los QR.
- **Sin transferencias.** La persona solo puede decir que no va; eso revoca la entrada.
- **Validación en línea por defecto** y **sin conexión como contingencia** (prioridad P2).
- **Escanean el organizador y el personal de puerta** que él designa en el evento.
- **El QR solo se muestra en la app móvil** (Android e iOS); en la web no.
- **Mover la entrada a otro teléfono** está permitido, con un límite por evento.

**Alcance del contrato** (nombres de operación orientativos; el contrato final los fija):

| # | Operación | Quién la usa | Dueño | Prioridad |
|---|-----------|--------------|-------|-----------|
| 1 | Obtener mi entrada registrando la llave pública del teléfono (`issueTicket`) | Invitado con RSVP aceptado | `checkin-service` | P1 |
| 2 | Ver mi entrada de un evento (`getMyTicket`) | Invitado | `checkin-service` | P1 |
| 3 | Mover mi entrada a este teléfono (`rebindTicket`) | Invitado | `checkin-service` | P1 |
| 4 | Validar un código en la puerta y marcarlo como usado (`validateCheckIn`) | Organizador o personal de puerta | `checkin-service` | P1 |
| 5 | Designar, quitar y listar personal de puerta (`addGateStaff`, `removeGateStaff`, `listGateStaff`) | Organizador | `checkin-service` | P1 |
| 5a | Ver y cambiar la apertura, la hora de cierre, la política de cierre de puertas y la duración máxima del evento (`getGateSettings`, `updateGateSettings`) | Organizador (ver: también el personal de puerta) | `checkin-service` | P1 |
| 5b | Confirmar el cierre de puertas en el propio escáner (`confirmGateClosure`) | Personal de puerta u organizador | `checkin-service` | P1 |
| 5c | Finalizar el evento: ordenar el borrado de las listas en los teléfonos del personal (`finishEventCheckIn`) | Organizador | `checkin-service` | P1 |
| 6 | Estadísticas de ingreso (`getCheckInStats`) | Organizador o personal de puerta | `checkin-service` | P1 |
| 7 | Últimos en entrar, paginado (`listRecentCheckIns`) | Organizador o personal de puerta | `checkin-service` | P1 |
| 7a | Buscar por nombre a los aceptados que aún no entran y registrar un ingreso manual confirmando su correo (`searchPendingGuests`, `manualCheckIn`) | Organizador o personal de puerta | `checkin-service` | P1 |
| 7b | Reporte de ingresos del evento, filtrable por forma (QR en línea, sin conexión, manual) y con los dobles ingresos (`getCheckInReport`) | Organizador | `checkin-service` | P1 (dobles ingresos: P2) |
| 8 | Descargar la lista blanca del evento (`getGateList`) | Organizador o personal de puerta | `checkin-service` | P2 |
| 9 | Sincronizar ingresos registrados sin conexión (`syncOfflineCheckIns`) | Organizador o personal de puerta | `checkin-service` | P2 |
| — | Canal en vivo `/ws/checkin/{eventId}` (`CHECK_IN`, `STATS_UPDATE`) | Organizador o personal de puerta | `checkin-service` | P1 (ya en `asyncapi.yaml`) |
| — | Frames nuevos en ese canal para los cambios de puertas (apertura, cierre, reapertura, política, finalización, personal quitado) | Organizador o personal de puerta | `checkin-service` | P1 (cambio a `asyncapi.yaml`) |

**Se retiran** (código sin contrato, ADR-010 y ADR-016): `POST /checkin/ticket` y
`POST /checkin/validate` con su forma actual (secreto compartido y geolocalización),
`GET /checkin/ticket/{ticketId}`, `GET /checkin/event/{eventId}/tickets`,
`GET /checkin/event/{eventId}/recent`, `GET /checkin/event/{eventId}/stats`,
`DELETE /checkin/ticket/{ticketId}` y, en `event-service`, `POST /events/{id}/check-in` y
`GET /events/{id}/qr-code`.

**Fuera de alcance:** torniquetes y lectores físicos (el diseño con llave pública les sirve después);
el ítem "X llegó al evento" en el mosaico (consumidor de `checkin-events`); transferir o revender
entradas; entradas para acompañantes sin cuenta (niños, "+1": cada asistente necesita su cuenta); que el
organizador anule a mano la entrada de un invitado; validación sin conexión
coordinada entre escáneres en tiempo real; mostrar el QR en la web; check-in por geolocalización.

## Clarifications

### Session 2026-12-10

- Q: ¿Qué alcance tiene esta spec? → A: el check-in/QR que la Ola 2a dejó fuera (spec 2b), con QR
  dinámico y validación en línea y sin conexión (Alex).
- Q: ¿Quién recibe la entrada? → A: solo quien acepta; "Tal vez" y "No voy" no (Alex).
- Q: ¿Dónde vive la llave que firma el QR? → A: la genera el teléfono y la privada nunca sale de él; el
  servidor y los escáneres solo conocen la pública. Se descartó descargar un secreto compartido
  (HMAC), porque el escáner sin conexión tendría que conocer todos los secretos y podría falsificar
  códigos (Alex).
- Q: ¿Con qué algoritmo? → A: ES256, por el tamaño del QR; exige una enmienda a la constitución (Alex).
- Q: ¿Dónde se muestra el QR? → A: solo en la app móvil; la web no puede guardar la llave ni bloquear
  capturas (Alex, decisión A).
- Q: ¿Quién escanea? → A: el organizador y el personal de puerta que él designa (Alex, decisión B).
- Q: ¿Qué pasa si la persona cambia de teléfono? → A: puede mover la entrada con un límite por
  evento; la llave anterior queda anulada (Alex, decisión C).
- Q: ¿Una ola o dos? → A: una spec con dos prioridades: P1 en línea, P2 sin conexión (Alex,
  decisión D).
- Q: En el modo en línea, ¿quién verifica la firma del QR? → A: los dos. Si el escáner tiene la lista
  blanca, verifica la firma en el teléfono y rechaza al instante; el servidor siempre la verifica de
  nuevo al marcar "Usado". Sin lista, el escáner solo revisa formato y hora (Alex, opción C).
- Q: ¿Desde cuánto tiempo antes del inicio se puede validar en la puerta? → A: lo configura el
  organizador en cada evento, con 3 horas antes del inicio por defecto (Alex, opción D).
- Q: ¿Cuántas veces puede un invitado mover su entrada a otro teléfono en un mismo evento? → A: 3
  veces (Alex, opción B).
- Q: ¿La lista blanca del modo sin conexión trae el nombre de cada invitado? → A: sí, el nombre
  visible completo, para mostrar "Bienvenido" con el nombre sin red (Alex, opción A).
- Q: Si un invitado aceptado llega sin poder mostrar su QR, ¿puede entrar? → A: sí; el organizador o el
  personal de puerta lo buscan por nombre entre los aceptados que no han entrado y registran un ingreso
  manual, que queda marcado con quién lo hizo y aparece en el reporte del organizador (Alex, opción B).

### Session 2026-12-10 (revisión del lead)

- Q: ¿Cuándo se borran las listas de los teléfonos del personal de puerta? → A: cuando el personal
  confirma el cierre de puertas en su escáner; si no lo confirma, cuando el organizador finaliza el
  evento (Alex; reemplaza la primera respuesta, que fijaba 12 horas después de la apertura).
- Q: Si nadie confirma el cierre ni finaliza el evento, ¿cuándo se borran las listas? → A: el organizador
  define la duración máxima del evento; al cumplirse, cada teléfono del personal borra su lista por su
  cuenta, aunque no tenga conexión (Alex).
- Q: Cuando el evento termina, ¿qué pasa con la entrada en el teléfono del invitado? → A: la app borra la
  llave y deja de mostrar el QR; el evento queda en el historial con "Asististe" o "No asististe" (Alex).
- Q: ¿Cuánto tiempo guarda el servidor quién entró y cuándo? → A: 90 días después del evento; después,
  solo los totales, sin nombres. Las llaves públicas se borran al terminar el evento (Alex).
- Q: ¿Entran acompañantes sin cuenta (niños, adultos mayores, "+1")? → A: no en esta ola; cada asistente
  necesita su cuenta y el caso sin celular lo cubre el ingreso manual (Alex).
- Q: ¿El escáner muestra la foto del invitado al admitir? → A: sí, el nombre y la foto de perfil si tiene
  una, para que el personal compare con quien presenta el QR (Alex).
- Q: ¿Qué pasa con los teléfonos sin almacenamiento seguro por hardware? → A: se permiten con la llave
  protegida por software, y el escáner los marca como "dispositivo sin protección" para pedir documento
  (Alex).
- Q: ¿Se verifica la integridad del dispositivo (root, jailbreak)? → A: no en esta ola; queda como riesgo
  aceptado (Alex).
- Q: ¿Se avisa al dueño cuando su entrada se mueve de teléfono? → A: sí, también por correo, además del
  aviso en el teléfono anterior; el plan verifica cómo envía correos el backend (Alex).
- Q: ¿Cómo se confirma la identidad en un ingreso manual? → A: por nombre y una segunda validación con un
  dato registrado en la app. Hoy la app solo registra el correo (no pide teléfono), así que se usa el
  correo; el teléfono se suma cuando la app lo registre (Alex).
- Q: ¿El cierre de puertas es lo mismo que el cierre del evento? → A: no. El organizador define la hora de
  cierre de puertas y el personal de puerta confirma el cierre en su escáner; el cierre del evento es
  cuando el organizador lo da por finalizado, y es lo que dispara el borrado de las listas (Alex).
- Q: Al llegar la hora de cierre, ¿el escáner deja de validar solo o sigue hasta que el personal confirme?
  → A: lo configura el organizador en cada evento, porque cada evento tiene su propia política de ingreso:
  "cierre al confirmar" (el escáner sigue validando hasta que el personal confirma) o "cierre automático"
  (todos los escáneres dejan de validar a la hora fijada y el personal solo confirma que lo vio). Por
  defecto, "cierre al confirmar" (Alex).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - El invitado acepta y recibe su entrada (Priority: P1)

Como invitado, quiero que al aceptar la invitación a un evento la app me entregue una entrada propia,
guardada de forma segura en mi teléfono, para poder entrar al evento.

**Why this priority**: sin entrada no hay check-in. Es la base de todo el flujo y cierra el hito 6 del
MVP (código único por invitado).

**Independent Test**: un invitado acepta una invitación desde la app; en menos de 5 segundos ve en el
evento la sección "Tu entrada" lista para mostrar, y el servidor tiene registrada una entrada para esa
persona y ese evento con la llave pública de su teléfono.

**Acceptance Scenarios**:

1. **Given** una persona con cuenta invitada a un evento, **When** acepta la invitación desde la app,
   **Then** el teléfono crea su llave, la app obtiene la entrada y la guarda en el almacenamiento
   seguro del teléfono.
2. **Given** una persona que entró por un enlace de invitación, **When** acepta, **Then** recibe la
   entrada igual que un invitado desde la app.
3. **Given** una persona responde "Tal vez" o "No voy", **When** termina, **Then** no recibe entrada.
4. **Given** una persona ya tiene entrada para el evento, **When** la app vuelve a pedirla (reintento
   de red, otra apertura), **Then** recibe la misma entrada y no se crea una segunda.
5. **Given** una persona en lista de espera, **When** pasa a aceptada porque se liberó un cupo,
   **Then** puede obtener su entrada la próxima vez que abra el evento.
6. **Given** una persona que no está aceptada en el evento, **When** intenta obtener una entrada,
   **Then** recibe un error de permiso y no se crea nada.
7. **Given** una persona que aceptó antes de esta ola, **When** abre el evento con la versión nueva de
   la app, **Then** obtiene su entrada sin tener que responder de nuevo.

---

### User Story 2 - El invitado muestra su QR dinámico, incluso sin conexión (Priority: P1)

Como invitado, quiero abrir mi entrada en la puerta y mostrar un código QR que cambia cada 15
segundos, aunque no tenga datos ni Wi-Fi, para entrar sin depender de la señal del lugar.

**Why this priority**: es lo que se usa en la puerta. Si el QR necesitara conexión, una señal mala en
el recinto bloquearía la entrada de todos.

**Independent Test**: con la entrada ya descargada, se pone el teléfono en modo avión; la pantalla de
la entrada muestra un QR que cambia cada 15 segundos y un escáner en línea lo acepta.

**Acceptance Scenarios**:

1. **Given** la entrada descargada, **When** el invitado abre "Tu entrada", **Then** ve un QR que se
   renueva solo cada 15 segundos, con una indicación del tiempo que le queda al código actual.
2. **Given** el teléfono sin conexión, **When** abre la entrada, **Then** el QR se genera igual.
3. **Given** el reloj del teléfono está adelantado o atrasado respecto a la hora del servidor,
   **When** genera el QR, **Then** la app corrige con el desfase guardado al descargar la entrada y el
   código es aceptado.
4. **Given** un teléfono Android, **When** alguien intenta capturar o grabar la pantalla de la
   entrada, **Then** el sistema operativo lo impide.
5. **Given** un iPhone, **When** se está grabando o duplicando la pantalla, **Then** el QR se oculta
   mientras dure; si se toma una captura, la app avisa que la captura no sirve para entrar.
6. **Given** alguien abre el evento en la web, **When** busca su entrada, **Then** ve el mensaje
   "Abre la app para ver tu entrada" y ningún QR.
7. **Given** el evento terminó (el organizador lo finalizó o se cumplió su duración máxima), **When** el
   invitado abre el evento, **Then** ya no ve ningún QR, la llave se borró del teléfono y el evento
   figura en su historial con "Asististe" o "No asististe".

---

### User Story 3 - El personal de puerta valida el ingreso en línea (Priority: P1)

Como organizador o persona de la puerta, quiero escanear el QR de cada invitado con la cámara del
celular desde la app y saber en el acto si puede entrar, para controlar el acceso sin colas ni
fraudes.

**Why this priority**: es el control de acceso del hito 7 del MVP (validación en menos de 200 ms).
Sin él, la entrada no tiene uso.

**Independent Test**: el organizador escanea el QR de un invitado aceptado y ve "Bienvenido" con el
nombre; escanea el mismo QR otra vez y ve "Esta entrada ya se usó" con la hora del primer ingreso.

**Acceptance Scenarios**:

1. **Given** una entrada activa y un código vigente, **When** el escáner lo lee, **Then** muestra
   "Bienvenido" con el nombre visible y la foto de perfil del invitado (si tiene), y la entrada queda
   marcada como usada.
2. **Given** una entrada ya usada, **When** se escanea otra vez (el mismo código u otro posterior),
   **Then** el escáner muestra "Esta entrada ya se usó" y la hora del primer ingreso.
3. **Given** un código de hace más de una ventana de 15 segundos (por ejemplo, una captura),
   **When** se escanea, **Then** se rechaza como código vencido.
4. **Given** un código con la firma alterada o de una llave que no es la de la entrada, **When** se
   escanea, **Then** se rechaza como código no válido.
5. **Given** una entrada de otro evento, **When** se escanea, **Then** se rechaza indicando que es de
   otro evento.
6. **Given** una entrada revocada (la persona dijo que no va, o la movió a otro teléfono y se escanea
   el viejo), **When** se escanea, **Then** se rechaza como entrada anulada.
7. **Given** dos puertas escanean la misma entrada casi al mismo tiempo, **When** las dos consultan,
   **Then** solo una la marca como usada; la otra ve "ya se usó".
8. **Given** una persona que no es organizador ni personal de puerta del evento, **When** intenta
   validar, **Then** recibe un error de permiso.
9. **Given** el evento está cancelado, **When** se escanea cualquier entrada, **Then** se rechaza.
10. **Given** un invitado aceptado que no puede mostrar su QR (sin batería, teléfono olvidado),
    **When** el personal de puerta lo busca por nombre, el invitado le dice el correo con el que se
    registró y coincide, **Then** el invitado queda como ingresado, marcado como "manual" y con quién lo
    registró.
10a. **Given** el ingreso manual de un invitado, **When** el correo que se escribe no coincide,
    **Then** se rechaza sin mostrar cuál es el correo registrado; tras 3 intentos fallidos para esa
    persona, solo el organizador puede registrar su ingreso manual.
11. **Given** la búsqueda de ingreso manual, **When** el personal escribe un nombre, **Then** solo
    aparecen invitados aceptados de ese evento que aún no han entrado, con nombre visible y sin correo
    ni teléfono.
12. **Given** un invitado ya ingresado (con QR o manual), **When** se intenta otro ingreso manual o se
    escanea su QR, **Then** se rechaza con "ya entró" y la hora del primer ingreso.

---

### User Story 4 - "No voy a asistir" anula la entrada (Priority: P1)

Como invitado que ya no puede ir, quiero decir que no voy y que mi entrada deje de valer, y como
organizador quiero que nadie pueda usar una entrada que no se transfirió.

**Why this priority**: es la única forma de soltar una entrada (no hay transferencias) y evita que
una entrada liberada siga sirviendo en la puerta.

**Independent Test**: un invitado con entrada cambia su respuesta a "No voy"; el escáner rechaza su
último QR como entrada anulada y, al sincronizar, la app quita la entrada de la pantalla.

**Acceptance Scenarios**:

1. **Given** un invitado con entrada, **When** cambia su respuesta a "No voy" o a "Tal vez", **Then**
   la entrada queda anulada en el servidor y en la siguiente lista blanca de los escáneres.
2. **Given** la entrada anulada, **When** la app se sincroniza, **Then** borra la entrada y su llave
   del teléfono y deja de mostrar el QR.
3. **Given** el teléfono del invitado sigue sin conexión después de anular, **When** genera un QR y lo
   escanea una puerta en línea, **Then** se rechaza igual.
4. **Given** el organizador cancela el evento, **When** se procesa la cancelación, **Then** todas sus
   entradas quedan anuladas.
5. **Given** una persona que anuló su entrada, **When** vuelve a aceptar y hay cupo, **Then** recibe
   una entrada nueva con una llave nueva.
6. **Given** la app, **When** se busca una opción para pasar la entrada a otra persona, **Then** no
   existe.

---

### User Story 5 - El organizador designa personal de puerta (Priority: P1)

Como organizador, quiero designar a otras personas como personal de puerta de mi evento, para que
haya varias puertas escaneando a la vez, y quitarlas cuando ya no hagan falta.

**Why this priority**: un evento con una sola puerta y un solo celular no escala ni a 150 invitados.
Sin personal, el organizador tendría que escanear él solo.

**Independent Test**: el organizador busca a una persona por nombre o usuario y la designa; esa
persona ve la opción "Escanear entradas" en el evento y puede validar; el organizador la quita y la
opción desaparece y sus validaciones se rechazan.

**Acceptance Scenarios**:

1. **Given** un organizador, **When** designa a una persona registrada como personal de puerta,
   **Then** esa persona puede validar entradas, ver estadísticas y los últimos ingresos del evento.
2. **Given** el organizador quita a una persona del personal, **When** esa persona intenta validar,
   **Then** recibe un error de permiso.
3. **Given** una persona que no es organizador del evento, **When** intenta designar personal, **Then**
   recibe un error de permiso.
4. **Given** el organizador, **When** pide la lista del personal de puerta, **Then** ve nombre y
   usuario de cada persona, nunca correo ni teléfono.
5. **Given** designar dos veces a la misma persona, **When** se repite, **Then** no es un error y no
   se duplica.
6. **Given** un evento con política "cierre al confirmar", **When** llega la hora de cierre, **Then** cada
   escáner muestra "Es hora de cerrar puertas" y la persona a cargo confirma el cierre; desde ese momento
   ese escáner ya no valida (ni con QR ni manual) y el organizador ve qué escáneres confirmaron.
7. **Given** un evento con política "cierre al confirmar" y fila en una puerta a la hora de cierre,
   **When** el personal todavía no confirma, **Then** ese escáner sigue validando hasta que confirme.
7a. **Given** un evento con política "cierre automático", **When** llega la hora de cierre, **Then** todos
   los escáneres dejan de validar en ese momento y muestran "Las puertas cerraron", que el personal
   confirma como enterado; un código escaneado después se rechaza aunque nadie haya confirmado.
8. **Given** una puerta ya cerró, **When** el organizador cambia la hora de cierre a más tarde, **Then**
   las puertas vuelven a abrir hasta la hora nueva, mientras el evento no esté finalizado.
9. **Given** las puertas ya cerraron, **When** el organizador finaliza el evento, **Then** se ordena el
   borrado de las listas en todos los teléfonos del personal (FR-027).

---

### User Story 6 - Mover mi entrada a otro teléfono (Priority: P1)

Como invitado que cambió o perdió su teléfono, quiero mover mi entrada al teléfono nuevo, para no
quedarme sin entrar.

**Why this priority**: la llave vive en el teléfono; sin esta opción, perder el celular o reinstalar
la app deja a la persona sin entrada.

**Independent Test**: un invitado inicia sesión en otro teléfono, abre el evento y elige "Mover mi
entrada a este teléfono"; el QR del teléfono nuevo es aceptado y el del viejo se rechaza como entrada
anulada.

**Acceptance Scenarios**:

1. **Given** un invitado con entrada en el teléfono A, **When** desde el teléfono B elige mover la
   entrada, **Then** B crea una llave nueva, la entrada pasa a B y la llave de A queda anulada.
2. **Given** la entrada movida, **When** se escanea un QR generado en A, **Then** se rechaza como
   entrada anulada.
3. **Given** el invitado ya movió la entrada el máximo de veces permitido para ese evento, **When**
   intenta moverla otra vez, **Then** recibe un aviso con el motivo y la entrada sigue donde estaba.
4. **Given** la entrada ya fue usada en la puerta, **When** el invitado intenta moverla, **Then** se
   rechaza.

---

### User Story 7 - El organizador sigue el ingreso en vivo (Priority: P1)

Como organizador o persona de la puerta, quiero ver cuántos invitados han entrado, cuántos faltan y
quiénes acaban de entrar, actualizado en vivo, para manejar la puerta y el evento.

**Why this priority**: es la otra mitad del hito 7 y aprovecha el canal en vivo que ya está en el
contrato.

**Independent Test**: con el tablero abierto, se valida una entrada en otra puerta y en menos de 3
segundos el contador sube en uno y la persona aparece primera en "Últimos en entrar".

**Acceptance Scenarios**:

1. **Given** el tablero del evento, **When** se abre, **Then** muestra entradas emitidas, ingresos y
   pendientes, y la lista de los últimos en entrar con nombre visible y hora.
2. **Given** el tablero abierto, **When** otra puerta valida un ingreso, **Then** los contadores y la
   lista se actualizan solos.
3. **Given** la conexión en vivo se cae, **When** vuelve, **Then** el tablero se pone al día sin
   recargar la pantalla.
4. **Given** la lista de últimos en entrar, **When** se recorre por páginas, **Then** el orden es del
   ingreso más reciente al más antiguo, sin repetidos.
5. **Given** cualquier vista del tablero, **When** se muestra, **Then** nunca aparecen correo,
   teléfono ni ubicación de nadie.

---

### User Story 8 - Validar sin conexión cuando cae la red del recinto (Priority: P2)

Como personal de puerta, quiero seguir validando entradas si se cae la red del lugar, y que los
ingresos se suban solos cuando vuelva la conexión, para no detener la entrada al evento.

**Why this priority**: es la contingencia. El flujo normal (US3) ya entrega valor; este modo puede
salir después sin cambiar el diseño, porque la firma se verifica con llave pública (decisión D).

**Independent Test**: un escáner descarga la lista blanca, se pone en modo avión y valida tres
entradas; un cuarto intento con una de ellas muestra "ya se usó en este teléfono"; al volver la red,
los tres ingresos aparecen en el tablero.

**Acceptance Scenarios**:

1. **Given** el escáner con conexión antes de abrir puertas, **When** prepara el modo sin conexión,
   **Then** descarga la lista blanca del evento y muestra cuándo la actualizó por última vez.
2. **Given** el escáner sin conexión, **When** lee un código vigente con firma válida de una entrada
   activa en la lista, **Then** muestra "Bienvenido" con el nombre visible del invitado y la marca "sin conexión", y guarda
   el ingreso en el teléfono.
3. **Given** el escáner sin conexión, **When** lee la misma entrada otra vez, **Then** la rechaza
   porque ya la registró ese teléfono.
4. **Given** una entrada anulada en la lista, **When** se lee sin conexión, **Then** se rechaza.
5. **Given** vuelve la conexión, **When** el escáner sincroniza, **Then** sube todos los ingresos
   pendientes con su hora real y el tablero los muestra.
6. **Given** dos escáneres sin conexión dejaron entrar la misma entrada, **When** sincronizan,
   **Then** se conserva el primer ingreso y el otro queda como "doble ingreso" en un reporte para el
   organizador.
7. **Given** el personal confirma el cierre de puertas en su escáner, **When** confirma, **Then** la
   lista blanca y los ingresos ya sincronizados se borran de ese teléfono de inmediato, aunque no tenga
   conexión.
8. **Given** un escáner cuyo personal nunca confirmó el cierre, **When** el organizador finaliza el
   evento, **Then** la lista se borra de ese teléfono en ese momento si tiene conexión, o en su siguiente
   conexión.
8a. **Given** nadie confirmó el cierre ni finalizó el evento, **When** se cumple la duración máxima del
   evento, **Then** cada teléfono del personal borra su lista por su cuenta, aunque no tenga conexión.
9. **Given** el escáner tiene ingresos sin sincronizar cuando llega el borrado, **When** se borra la
   lista, **Then** conserva solo esos ingresos pendientes, sin nombres, hasta lograr subirlos.

---

### Edge Cases

- **Reloj del teléfono muy desfasado** (más que la tolerancia y sin desfase guardado): el código se
  rechaza como vencido; la app indica que conecte el teléfono para corregir la hora.
- **Batería o app cerrada en la puerta:** la entrada sigue en el almacenamiento seguro; al abrir la app
  el QR se genera de inmediato, sin conexión.
- **App reinstalada o datos borrados:** la llave se pierde; la persona usa "Mover mi entrada a este
  teléfono" (US6).
- **Cambio de fecha del evento:** la entrada no cambia; la ventana en la que se puede validar sigue las
  fechas actuales del evento.
- **Validación antes de tiempo:** fuera de la ventana de apertura de puertas, el escáner rechaza con
  "las puertas aún no abren" y la hora a la que abren.
- **Validación con las puertas cerradas:** con "cierre al confirmar", un escáner que ya confirmó rechaza
  con "las puertas ya cerraron" y otro que aún no confirma sigue validando; con "cierre automático",
  todos rechazan desde la hora de cierre.
- **Cambio de política con el evento en curso:** rige desde ese momento; si se pasa a "cierre automático"
  después de la hora de cierre, todos los escáneres cierran de inmediato.
- **Escáner sin conexión a la hora del cierre (P2):** conoce la hora de cierre por la lista blanca, avisa y
  deja confirmar el cierre sin red; al confirmar borra la lista y la confirmación se sincroniza como los
  ingresos.
- **Las puertas reabren después de un cierre confirmado:** si el organizador mueve la hora de cierre a más
  tarde, el escáner que ya confirmó (y borró su lista) vuelve a validar en línea y, para el modo sin
  conexión, descarga la lista de nuevo.
- **El organizador cambia la apertura con el evento en curso:** el cambio rige desde la siguiente
  validación; los ingresos ya registrados no se tocan.
- **El personal de puerta es también invitado:** puede tener su entrada y escanear; no se valida a sí
  mismo de forma distinta.
- **El organizador es también asistente:** no necesita entrada para su propio evento.
- **Red lenta en la puerta (modo en línea):** si la respuesta del servidor tarda más de 2 segundos,
  la app ofrece pasar a modo sin conexión si tiene lista blanca reciente (P2).
- **Muchas entradas:** la lista blanca de un evento grande se descarga completa antes de abrir y se
  actualiza en incrementos, no en cada escaneo.

## Requirements *(mandatory)*

### Functional Requirements

**Emisión y vínculo con el teléfono**

- **FR-001**: Solo una persona con RSVP aceptado en un evento DEBE poder obtener una entrada para ese
  evento. "Tal vez", "No voy", lista de espera y personas no invitadas reciben un error de permiso.
- **FR-002**: Cada persona DEBE tener a lo sumo una entrada activa por evento. Pedirla de nuevo
  devuelve la misma (idempotente).
- **FR-003**: Al obtener la entrada, el teléfono DEBE generar un par de llaves asimétricas propio de
  esa entrada; la llave privada NUNCA sale del teléfono ni se envía al servidor. El servidor guarda solo
  la llave pública junto con el identificador de la entrada, el evento y los metadatos de la localidad.
- **FR-003a**: Si el teléfono no tiene almacenamiento seguro por hardware, la entrada DEBE emitirse igual con
  la llave protegida por software, y la entrada queda marcada como "dispositivo sin protección". Al
  admitirla, el escáner lo muestra para que el personal pida un documento.
- **FR-004**: La firma de los códigos DEBE usar un par de llaves distinto del de las sesiones
  (Principio III). El algoritmo elegido es ES256; su adopción requiere enmendar la constitución, que
  hoy exige RSA para los QR.
- **FR-005**: Al descargar la entrada, la app DEBE recibir la hora del servidor y guardar el desfase
  con el reloj del teléfono para generar códigos correctos sin conexión.
- **FR-006**: La entrada DEBE poder obtenerse también por quienes aceptaron antes de esta ola, sin
  volver a responder.

**QR dinámico**

- **FR-007**: El código QR DEBE cambiar cada 15 segundos y llevar el identificador de la entrada, el del
  evento, la ventana de tiempo vigente y la firma de esos datos con la llave privada del teléfono.
- **FR-008**: La app DEBE generar el código sin conexión, solo con la entrada guardada y el reloj del
  teléfono corregido por el desfase (FR-005).
- **FR-009**: La app DEBE impedir capturas y grabaciones de la pantalla de la entrada donde el sistema
  operativo lo permita (Android) y, donde no, ocultar el QR mientras se graba o duplica la pantalla y
  avisar si se toma una captura (iOS). La expiración del código es la protección de fondo.
- **FR-009a**: Mientras muestra el QR, la app DEBE subir el brillo de la pantalla al máximo y mantenerla
  encendida, y devolver el brillo anterior al salir, para que la cámara del escáner lo lea a la primera.
- **FR-010**: El QR DEBE mostrarse solo en la app móvil (Android e iOS). La web muestra "Abre la app
  para ver tu entrada".

**Validación en la puerta (en línea)**

- **FR-011**: Solo el organizador del evento y su personal de puerta DEBEN poder validar entradas de
  ese evento.
- **FR-012**: Una validación DEBE comprobar, en este orden: que el código esté bien formado, que su
  ventana de tiempo esté dentro de la tolerancia de ±1 ventana (±15 s) respecto a la hora del servidor,
  que la firma corresponda a la llave pública vigente de esa entrada, que la entrada sea del evento,
  que esté activa y que las puertas estén abiertas.
- **FR-012a**: En línea, la verificación es doble. El escáner revisa siempre el formato y la ventana de
  tiempo en el teléfono; si tiene la lista blanca del evento (FR-024), verifica además la firma y el
  estado conocido, y rechaza sin consultar al servidor un código vencido, mal firmado o de una entrada
  que figura anulada. Todo código que pasa esa revisión se envía al servidor, que verifica la firma de
  nuevo con la llave vigente y marca "Usado" en una sola operación (FR-013). Un rechazo del servidor
  prevalece sobre la revisión del teléfono. Sin lista, el escáner solo revisa formato y hora y el
  servidor hace el resto, con el mismo resultado.
- **FR-013**: Marcar la entrada como usada DEBE ser atómico: ante dos validaciones simultáneas de la
  misma entrada, exactamente una la marca y la otra recibe "ya se usó" con la hora del primer ingreso
  (Principio VII).
- **FR-014**: Validar una entrada NO DEBE depender de una llamada síncrona a otro servicio (ADR-016).
  El estado del evento y de cada entrada que hace falta para validar DEBE estar disponible en el propio
  servicio de check-in.
  Esta regla aplica a la validación con QR. El ingreso manual (FR-021c) es excepcional y puede consultar
  a `auth-service` para comprobar el correo, que es su dueño (ADR-004).
- **FR-015**: La respuesta de validación DEBE indicar el resultado (admitido, ya usada, vencido, no
  válido, anulada, otro evento, puertas cerradas, evento cancelado) y, si se admite, el nombre visible
  del invitado o, si no tiene, su nombre de usuario, y su foto de perfil si tiene una, para que el
  personal compare con quien presenta el QR. Nunca correo, teléfono ni ubicación.

**Anulación y cambio de teléfono**

- **FR-016**: No DEBE existir ninguna forma de transferir una entrada a otra persona.
- **FR-017**: Cuando el RSVP de una persona deja de estar aceptado, o el evento se cancela, su entrada
  DEBE quedar anulada en el servicio de check-in sin intervención manual, aunque el cambio ocurra en el
  servicio de eventos. Del mismo modo, un cambio de fecha de inicio del evento DEBE llegar al servicio de
  check-in, porque de ella depende la apertura de puertas (FR-021a). El mecanismo de aviso entre
  servicios se fija en el plan.
- **FR-018**: Al sincronizarse, la app DEBE borrar del teléfono la entrada anulada y su llave.
- **FR-018a**: Cuando el evento termina (el organizador lo finaliza, FR-021e, o se cumple su duración
  máxima, FR-021g), la app DEBE borrar la llave del teléfono del invitado y dejar de mostrar el QR; el
  evento queda en su historial con "Asististe" o "No asististe". Sin conexión, lo hace por su cuenta al
  cumplirse la duración máxima.
- **FR-019**: El invitado DEBE poder mover su entrada a otro teléfono: el teléfono nuevo genera una
  llave nueva y la anterior queda anulada al instante. Se puede mover a lo sumo 3 veces por entrada; el
  cuarto intento se rechaza con el motivo. Una entrada ya usada no se puede mover.
- **FR-019a**: Mover la entrada DEBE pedir que la persona confirme su contraseña en el teléfono nuevo, aunque
  ya tenga la sesión abierta: así una sesión robada no basta para quitarle la entrada a su dueño. Cada
  movimiento queda registrado (cuándo y desde qué tipo de dispositivo); el dueño recibe un correo en ese
  momento y el teléfono anterior, al conectarse, muestra "Tu entrada se movió a otro teléfono".

**Personal de puerta**

- **FR-020**: El organizador DEBE poder designar a personas registradas como personal de puerta de su
  evento, quitarlas y listarlas. Designar dos veces no es un error.
- **FR-020a**: Un evento DEBE tener como máximo 20 personas de puerta, para acotar cuántos teléfonos
  guardan la lista. Al quitar a una persona del personal, el servidor rechaza sus validaciones desde ese
  momento y ordena borrar su lista (FR-027) en su siguiente conexión; los ingresos que esa persona
  registre sin conexión con hora posterior a cuando se la quitó no se aceptan al sincronizar y quedan en
  el reporte (FR-022a).
- **FR-021**: El personal de puerta DEBE poder validar, ver estadísticas, ver los últimos ingresos y
  registrar ingresos manuales (FR-021c) del evento, y nada más: no edita el evento ni ve la lista
  completa de invitados.
- **FR-021c**: Si un invitado aceptado no puede mostrar su QR, el organizador o el personal de puerta
  DEBEN poder buscarlo por nombre (mínimo 3 caracteres, como máximo 10 resultados por búsqueda) entre los
  invitados aceptados del evento que aún no han entrado, y registrar un ingreso manual. Se aplican la apertura de puertas y la regla de un solo
  ingreso por entrada (FR-013). Además del nombre, DEBE haber una segunda validación: el invitado dice
  el correo con el que se registró en la app, el personal lo escribe y el servidor responde solo si
  coincide o no, sin revelar nunca el correo registrado. Tras 3 intentos fallidos para una misma persona
  en el evento, solo el organizador puede registrar su ingreso manual. El ingreso manual queda marcado
  como tal, con quién lo registró, y figura en un reporte de ingresos manuales para el organizador.
- **FR-021h**: Para que el ingreso manual no sirva para sacar la lista de invitados ni para adivinar
  correos, DEBE haber límites por persona de puerta: como máximo 30 búsquedas por minuto y 10 correos
  fallidos por hora, sumando todos los invitados. Al superarlos, esa persona no puede hacer ingresos
  manuales hasta que pase el plazo, y el organizador lo ve en el reporte.
- **FR-021d**: El ingreso manual DEBE hacerse en línea, porque la segunda validación la resuelve el
  servidor; sin conexión (P2) no está disponible. La lista blanca nunca lleva correos ni datos para
  comprobarlos.

**Apertura y cierre de puertas, y cierre del evento**

- **FR-021a**: El organizador DEBE poder fijar, para cada evento, cuánto tiempo antes del inicio se
  pueden validar entradas, entre 0 y 24 horas, en pasos de 15 minutos. Si no lo fija, son 3 horas. El
  personal de puerta puede ver la apertura, no cambiarla.
- **FR-021f**: El organizador DEBE poder fijar la hora de cierre de puertas del evento y cambiarla mientras
  el evento no esté finalizado, y elegir la política de cierre del evento:
  - **"Cierre al confirmar"** (por defecto): al llegar la hora, cada escáner avisa y sigue validando, para
    atender la fila que quede, hasta que su personal confirma el cierre; desde ahí ese escáner deja de
    validar (con QR y manual).
  - **"Cierre automático"**: al llegar la hora, todos los escáneres dejan de validar; el personal solo
    confirma que vio el aviso.
  En las dos, el organizador ve qué escáneres confirmaron. Si el organizador mueve la
  hora de cierre a más tarde, las puertas vuelven a abrir hasta la hora nueva. Sin hora de cierre fijada,
  las puertas quedan abiertas hasta que el evento se finaliza o, si no se finaliza, hasta que se cumple su
  duración máxima (FR-021g). La hora de cierre nunca puede pasar de ese límite.
- **FR-021e**: El cierre del evento es distinto del cierre de puertas: el organizador DEBE poder dar el
  evento por finalizado desde la gestión de puertas. Al hacerlo, se cierran las puertas que sigan abiertas
  y se ordena el borrado de las listas en los teléfonos del personal (FR-027). Finalizar no se puede
  deshacer, así que la app DEBE pedir una confirmación explícita que diga qué se va a borrar.
- **FR-021g**: El organizador DEBE poder fijar la duración máxima del evento, contada desde su inicio, entre
  1 hora y 7 días. Si no la fija, es la fecha de fin del evento o, si no tiene fin, 24 horas después del
  inicio. Al cumplirse, aunque nadie haya confirmado el cierre ni finalizado el evento: las puertas
  cierran, cada teléfono del personal borra su lista (FR-027) y cada teléfono de invitado borra su llave
  (FR-018a), con o sin conexión, y el evento cuenta como terminado para el check-in.
- **FR-021b**: La apertura, la hora de cierre, la política de cierre y el estado de cierre de cada escáner
  DEBEN estar disponibles en el servicio de check-in sin consultar a otro servicio al validar (FR-014). La
  apertura, la hora y la política de cierre y la duración máxima viajan en la lista blanca (FR-024) para el
  modo sin conexión; la duración máxima también viaja en la entrada del invitado (FR-018a).

**Seguimiento en vivo**

- **FR-022**: El sistema DEBE ofrecer estadísticas del evento (entradas emitidas, ingresos, pendientes)
  y la lista de últimos en entrar, paginada (CONVENTIONS §5), del más reciente al más antiguo.
- **FR-022a**: El organizador DEBE poder ver un reporte de ingresos del evento, paginado y filtrable por
  forma de ingreso (QR en línea, QR sin conexión, manual), con quién registró cada uno; en P2 incluye los
  dobles ingresos detectados al sincronizar (FR-026). Es el reporte que citan FR-021c y FR-026.
- **FR-023**: Cada ingreso DEBE emitirse en vivo por el canal `/ws/checkin/{eventId}` ya definido en
  `asyncapi.yaml` (`CHECK_IN` y `STATS_UPDATE`), solo hacia el organizador y su personal de puerta.
- **FR-023a**: Los cambios de puertas (apertura, hora y política de cierre, reapertura, finalización del
  evento y personal quitado) DEBEN llegar en vivo a los escáneres conectados por ese mismo canal, sin
  esperar al siguiente escaneo. Eso exige agregar frames a `/ws/checkin/{eventId}` en `asyncapi.yaml`
  dentro del contrato de esta ola.

**Modo sin conexión (P2)**

- **FR-024**: El organizador y el personal de puerta DEBEN poder descargar la lista blanca del evento:
  identificador de cada entrada, su llave pública vigente, su estado y el nombre visible completo del
  invitado (o su nombre de usuario, si no tiene) y la marca de "dispositivo sin protección", para
  mostrarlos al admitir sin red. La foto de perfil no viaja en la lista: sin red se muestra solo si el
  escáner la tiene en caché. Nunca correo, teléfono ni ubicación. Se actualiza por
  incrementos. Como el teléfono del escáner guarda la lista de asistentes, la app la mantiene en el
  almacenamiento seguro del teléfono, la borra según FR-027 y no la muestra como lista: un nombre solo
  aparece al admitir esa entrada, así el personal sigue sin ver la lista completa de invitados (FR-021).
- **FR-025**: Sin conexión, el escáner DEBE validar con las mismas reglas de FR-012 contra la lista
  blanca y su propio reloj, registrar cada ingreso en el teléfono y rechazar una entrada que ese mismo
  teléfono ya admitió.
- **FR-025a**: Sin conexión, el escáner DEBE usar su propio desfase con la hora del servidor (guardado al
  descargar la lista) y detectar si alguien cambia el reloj del teléfono; si lo detecta, deja de validar
  sin conexión hasta reconectar. Así no se puede atrasar el reloj del escáner para aceptar capturas viejas.
- **FR-026**: Al volver la conexión, el escáner DEBE sincronizar los ingresos pendientes con su hora
  real. Si dos escáneres admitieron la misma entrada, se conserva el primero y el resto queda en un
  reporte de dobles ingresos para el organizador.
- **FR-026a**: Cada ingreso sin conexión DEBE sincronizarse junto con el código firmado que se presentó en
  la puerta. El servidor verifica esa firma y que la ventana de tiempo coincida con la hora del ingreso; un
  ingreso sin prueba válida se rechaza y queda en el reporte. Así un escáner no puede inventar ingresos
  (por ejemplo, para "gastar" la entrada de otra persona).
- **FR-026b**: Si al sincronizar resulta que la entrada ya estaba anulada cuando se admitió sin conexión
  (la lista estaba desactualizada), el ingreso se conserva pero queda marcado en el reporte como
  "ingreso con entrada anulada".
- **FR-027**: La lista blanca y los ingresos ya sincronizados DEBEN borrarse de cada teléfono del
  personal de puerta en cuanto ese personal confirma el cierre de puertas en su escáner (FR-021f), con o
  sin conexión. Si no lo confirma, se borran cuando el organizador finaliza el evento (FR-021e): en ese
  momento si el teléfono tiene conexión, o en su siguiente conexión. Si tampoco se finaliza, cada teléfono
  las borra por su cuenta al cumplirse la duración máxima del evento (FR-021g), aunque no tenga conexión.
  Los ingresos aún sin sincronizar se conservan, sin nombres, solo hasta subirlos.

**Privacidad, seguridad y contrato**

- **FR-028**: Las entradas NO DEBEN guardar latitud, longitud ni ubicación del ingreso.
- **FR-028a**: El servidor DEBE borrar las llaves públicas de las entradas cuando el evento termina
  (finalizado o duración máxima cumplida), y conservar los ingresos con datos de personas (quién entró,
  cuándo y quién lo registró) solo 90 días después del evento. Pasado ese plazo, quedan solo los totales,
  sin datos personales (Principio IX).
- **FR-029**: Ningún log, traza ni métrica DEBE contener un código QR completo, una firma, una llave ni
  datos personales sensibles (Principio VI).
- **FR-030**: Todas las operaciones de esta ola requieren sesión, responden los errores con el envelope
  único (ADR-003) y figuran en `openapi.yaml` con `operationId`, ejemplos y fixtures 2xx y de error antes
  de implementarse (Principio I). Las listas son arrays planos (ADR-002).
- **FR-030a**: Las operaciones de esta ola DEBEN tener límite de tasa por usuario (CONVENTIONS §9): emitir
  y mover entradas, validar por escáner, buscar e intentar ingresos manuales, y descargar la lista.
- **FR-031**: Las rutas actuales de check-in y QR que no entran al contrato DEBEN retirarse, incluidas las
  dos de `event-service` (ADR-016).
- **FR-032**: Cada ingreso DEBE quedar registrado en el servicio de check-in de forma que otro servicio
  pueda consumirlo después (por ejemplo, el mosaico). En esta ola no se publica ningún evento Kafka de
  ingresos, porque no hay consumidor: la publicación actual de `checkin-events` (que "dispara y olvida")
  se retira. Cuando llegue el primer consumidor, se publica con el sobre versionado y el outbox del
  Principio V.

**App (agente de Alex)**

- **FR-033**: La app DEBE reemplazar sus pantallas actuales de QR, escáner y estadísticas, que consumen
  rutas sin contrato, por las de esta ola.

### Key Entities

- **Entrada (ticket)**: dueño `checkin-service`. Una por persona y evento. Identificador, evento, persona,
  llave pública vigente, si el teléfono tiene almacenamiento seguro por hardware, estado (activa, usada,
  anulada), cuántas veces se movió de teléfono, fecha de
  emisión, y fecha del ingreso y quién lo registró. Sin geolocalización.
- **Llave del teléfono**: par de llaves de una entrada. La privada vive solo en el teléfono; la pública,
  en la entrada. Moverse de teléfono reemplaza la pública y anula la anterior.
- **Código QR dinámico**: cuadro de 15 segundos con entrada, evento, ventana de tiempo y firma. No se
  guarda en ningún lado.
- **Ingreso (check-in)**: que una entrada fue admitida, cuándo, por quién y de qué forma: con QR en
  línea, con QR sin conexión o manual.
- **Personal de puerta**: persona designada por el organizador para validar en un evento.
- **Ajustes de puertas**: por evento, cuánto antes del inicio abren las puertas (por defecto 3 horas), la
  hora de cierre de puertas (opcional), la política de cierre ("cierre al confirmar" por defecto, o
  "cierre automático"), la duración máxima del evento, qué escáneres confirmaron el cierre y si el
  organizador ya finalizó el evento.
- **Lista blanca del evento** (P2): las entradas de un evento con su llave pública, estado y nombre
  visible, para validar sin conexión. Se guarda cifrada en el escáner y se borra según FR-027.
- **Doble ingreso** (P2): conflicto detectado al sincronizar dos admisiones de la misma entrada.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Un invitado que acepta tiene su entrada lista para mostrar en menos de 5 segundos.
- **SC-002**: Con el teléfono en modo avión, el QR de una entrada descargada se muestra y se renueva cada
  15 segundos el 100 % de las veces.
- **SC-003**: En la puerta, del escaneo al resultado en pantalla pasan menos de 1 segundo en el 95 % de
  los casos en línea; el servidor responde en menos de 200 ms p99 (Principio VII), medido con un
  escenario de carga con 150 asistentes y 4 escáneres. Con la lista blanca descargada, un código vencido
  o mal firmado se rechaza en menos de 300 ms, sin usar la red.
- **SC-004**: El 100 % de los códigos de más de 30 segundos de antigüedad (capturas) se rechaza.
- **SC-005**: En 1 000 intentos de doble ingreso simultáneo en línea (con QR, manual o mezclados),
  ninguna entrada se admite dos veces.
- **SC-006**: Una entrada anulada por "No voy" se rechaza en todas las puertas en línea en menos de 1
  minuto desde el cambio de respuesta.
- **SC-007**: En modo sin conexión (P2), el 100 % de los ingresos registrados se sincroniza en menos de 1
  minuto desde que vuelve la red, y cada doble ingreso aparece en el reporte.
- **SC-008**: Ningún log, respuesta ni fixture contiene un QR completo, una llave, una firma, un correo,
  un teléfono o una ubicación (verificado con una prueba automática).
- **SC-009**: Un evento de prueba de 150 invitados entra completo por 2 escáneres en menos de 10 minutos.
- **SC-010**: Cumplida la duración máxima del evento, el 100 % de los teléfonos del personal ya no tiene la
  lista y el 100 % de los teléfonos de invitados ya no tiene la llave, aunque hayan estado sin conexión.

## Assumptions

- **Ventana de puertas abiertas:** la apertura es configurable por evento (FR-021a, 3 horas antes del
  inicio por defecto) y el cierre lo define el organizador y lo confirma el personal en cada escáner
  (FR-021f). Vive en `checkin-service` junto al personal de puerta, para no cambiar el contrato del evento
  de la Ola 1.
- **"Finalizar el evento" en esta ola** cierra las puertas que sigan abiertas y borra las listas; no
  cambia el estado del evento en `event-service`. El estado `COMPLETED` ya está en el contrato pero ninguna operación lo
  asigna; cuando la Ola 5 (archivo) agregue el cierre del evento, deberá cerrar también el ingreso.
- **Teléfono como segunda validación:** la app no lo registra hoy (solo correo), así que queda fuera de
  esta ola.
- **Tolerancia de reloj:** ±1 ventana de 15 segundos, como en la decisión del lead; puede ajustarse en
  la aclaración si las pruebas en dispositivos lo piden.
- **El personal de puerta** se elige entre personas registradas, con la búsqueda de usuarios de la
  Ola 2a. Su dueño es `checkin-service`, el único que lo usa; si el plan concluye que debe vivir en
  `event-service`, se cambia allí.
- **El cupo** ya se controla al aceptar (RSVP atómico con lista de espera, Ola 1), así que la puerta no
  vuelve a contar cupo: valida que la entrada esté activa.
- **Estado del evento en check-in:** el plan decide cómo recibe `checkin-service` los cambios de RSVP y
  la cancelación (llamada interna desde `event-service` o eventos con outbox, T-B36), cumpliendo FR-014 y
  FR-017. Consultar a `event-service` al emitir la entrada (una vez por invitado) está permitido.
- **El dispositivo escáner** es un celular con la app; la cámara lee el QR desde la pantalla de otro
  celular.
- **Enmienda a la constitución:** permitir ES256 para los QR (Principio III dice RSA) es una condición para
  mergear el contrato de esta ola.
- La ola se publica en `contract/ola-2b` tras la aprobación D-08 de la Ola 2b por los dos leads y
  después de cortar el release 0.3.0.
- Las tareas se reparten por dueño: contrato (T-C) y app (T-F) para el agente de Alex Villa; backend (T-B)
  e infraestructura (T-I: rutas del gateway, llaves, índices, escenario k6) para la sesión de Bernardo.
- **Dependencias:** T-C05 (canal `/ws/checkin`, ✅ #336); RSVP de la Ola 1 (spec 003); búsqueda de usuarios
  de la Ola 2a (spec 004) para designar personal; T-B36 si el aviso entre servicios usa eventos.
- **Riesgos aceptados:** (1) alguien filma la pantalla con otro celular y pasa el QR en vivo a otra
  persona dentro de la ventana de 15 s: entra quien no era, pero una sola vez; lo mitigan la foto al
  admitir y el ingreso único. (2) Un teléfono con root o jailbreak puede saltarse el bloqueo de capturas o
  usar la llave fuera de la app; no se verifica la integridad del dispositivo en esta ola (Play Integrity,
  App Attest). (3) Dos escáneres sin conexión pueden admitir la misma entrada (FR-026).
- **Correo de aviso (FR-019a):** depende de que el backend pueda enviar correos; el plan lo verifica.
- **Descartado:** firmar con un secreto compartido (HMAC) descargado al teléfono, porque el modo sin
  conexión exigiría repartir todos los secretos a los escáneres; QR estático; mostrar el QR en la web.
