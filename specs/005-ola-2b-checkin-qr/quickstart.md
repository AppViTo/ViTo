# Quickstart: validar la Ola 2b de punta a punta

Guía de validación de [spec.md](./spec.md). Operaciones en
[contracts/ola-2b-operations.md](./contracts/ola-2b-operations.md); datos en
[data-model.md](./data-model.md). Se recorre en el PR de cierre de la ola, con la salida pegada en el
PR (como T059 en la Ola 2a).

## 1. Requisitos

- Stack local: `docker compose --profile app up -d --build` (incluye `checkin-service`, Kafka y Redis).
- T-B36 mergeada (outbox de `event-events`) y la enmienda de la constitución (R14).
- Dos teléfonos físicos (uno Android y uno iOS) con la app en modo debug apuntando al stack local.
  El emulador sirve para todo menos US2 escenarios 4–5 (capturas) y el chip de seguridad.
- Cuentas: **Org** (organizador), **Puerta** (personal), **Ana** e **Iván** (invitados).

## 2. Contrato y pruebas automáticas

```bash
npm run contract                 # openapi + fixtures de checkin + asyncapi con los frames nuevos
npm run test:mock-ws             # el mock WS sirve los frames nuevos de /ws/checkin
cd backend && ./mvnw -pl checkin-service,event-service,auth-service -am test
cd frontend/vito_app && flutter analyze --fatal-infos && flutter test
```

Esperado: todo en verde. Incluye la prueba automática de SC-008 (ningún QR, llave, firma, correo,
teléfono ni ubicación en logs, respuestas ni fixtures).

## 3. Recorrido manual (mapeado a la spec)

| # | Paso | Esperado | Cubre |
|---|------|----------|-------|
| 3.1 | Org crea un evento que empieza en 2 h, invita a Ana e Iván; Ana acepta. Cronometrar del toque en "Voy" a la entrada en pantalla, 5 veces | Las 5 medidas bajo 5 s | US1, SC-001 |
| 3.2 | Iván responde "Tal vez" | No hay entrada; `issueTicket` da `403` | US1 esc. 3 |
| 3.3 | Ana pone el teléfono en modo avión y abre su entrada | QR que cambia cada 15 s, brillo al máximo | US2, SC-002, FR-009a |
| 3.4 | Ana intenta una captura (Android) | El sistema la bloquea; en iOS, aviso | US2 esc. 4–5 |
| 3.5 | Org designa a Puerta y fija apertura de 3 h y cierre "al confirmar" | Puerta ve "Escanear entradas" | US5 |
| 3.6 | Puerta escanea a Ana | "Bienvenido" con nombre y foto; tablero +1 en menos de 3 s | US3, US7 |
| 3.7 | Puerta escanea a Ana otra vez y una captura de 1 minuto | "Ya se usó" con la hora; "Código vencido" | US3 esc. 2–3, SC-004 |
| 3.8 | Iván acepta, recibe entrada y luego cambia a "No voy". Con 2 escáneres en línea, cronometrar del toque en "No voy" al primer rechazo en cada uno | Los 2 rechazan como anulada en menos de 1 min | US4, SC-006 |
| 3.9 | Ana (antes de entrar, en otro evento de prueba) mueve la entrada al otro teléfono | Si su último inicio de sesión tiene más de 5 min, pide entrar de nuevo; llega el correo; el QR viejo da "anulada" | US6, FR-019a |
| 3.10 | Un invitado sin teléfono: Puerta busca 3 letras, escribe un correo errado 3 veces | Sin revelar el correo; luego solo Org puede | US3 esc. 10–11, FR-021h |
| 3.11 | Llega la hora de cierre; Puerta confirma | Ese escáner deja de validar; Org lo ve | US5 esc. 6–7 |
| 3.12 | Org cambia a "cierre automático" con otro evento | Todos cierran a la hora | US5 esc. 7a |
| 3.13 | Org finaliza el evento | Confirmación explícita; la entrada de Ana desaparece con "Asististe" | FR-021e, FR-018a |
| 3.14 | Simulacro de puerta: 20 ingresos seguidos con 2 escáneres; cronometrar del QR frente a la cámara a "Bienvenido" y el paso al siguiente | Media por persona bajo 8 s, que proyecta 150 invitados por 2 escáneres en menos de 10 min | SC-009 |

## 4. Modo sin conexión (P2)

| # | Paso | Esperado | Cubre |
|---|------|----------|-------|
| 4.1 | Puerta descarga la lista y pasa a modo avión | Muestra la hora de la última actualización | US8 esc. 1 |
| 4.2 | Valida a 3 invitados; repite uno | 3 "Bienvenido (sin conexión)"; el repetido se rechaza | US8 esc. 2–3 |
| 4.3 | Atrasa el reloj del teléfono 10 minutos | Deja de validar sin conexión hasta reconectar | FR-025a |
| 4.4 | Dos escáneres sin red admiten la misma entrada; reconectan | Un ingreso y un "doble ingreso" en el reporte | US8 esc. 6, SC-007 |
| 4.5 | Puerta confirma el cierre sin red | La lista se borra del teléfono de inmediato | US8 esc. 7, FR-027 |
| 4.6 | Sin confirmar ni finalizar, se cumple la duración máxima | El teléfono borra la lista solo, en modo avión | US8 esc. 8a, SC-010 |

## 5. Carga

```bash
k6 run backend/load-tests/ola-2b-checkin.js     # 150 entradas, 4 escáneres, 1 000 dobles ingresos
```

Esperado: `validateCheckIn` con `p(99) < 200 ms` y cero dobles admisiones (SC-003, SC-005).
