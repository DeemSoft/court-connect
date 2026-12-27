# Feature Specification: Torneos con pago simulado y caducidad

**Feature Branch**: `feature/sdd-torneos`

**Created**: 2026-12-27

**Status**: Draft (pendiente de revisión y aprobación del mentor antes de pasar al plan)

**Input**: User description: "Torneos por equipos con pago simulado y caducidad de las inscripciones pendientes. Un torneo tiene cancha, fecha, número máximo de equipos y cuota por equipo. Un equipo tiene nombre, un capitán (jugador) y un número mínimo y máximo de jugadores. El capitán inscribe al equipo en varios pasos (datos del equipo, jugadores y pago). La inscripción queda pendiente de pago y retiene la plaza durante un tiempo configurable. El pago se hace contra una pasarela simulada que acepta o rechaza. Si se acepta, la inscripción pasa a confirmada y confirmar dos veces el mismo pago no tiene efectos. Si vence el plazo sin pago, la inscripción caduca y la plaza queda libre. Fuera de alcance: reembolsos, pasarelas reales y el cuadro de partidos del torneo."

## Clarifications

### Session 2026-12-27

- Q: ¿Cuánto tiempo retiene la plaza una inscripción pendiente y de dónde sale ese valor? → A: **30 minutos** por defecto. El valor sale de la **configuración de la aplicación** (no está fijado en el código). El plazo se calcula **al crear** la inscripción y se guarda en ella como su fecha límite: cambiar la configuración después no altera las inscripciones que ya existen.
- Q: ¿Quién o qué hace caducar las inscripciones vencidas? → A: Un **proceso periódico en segundo plano** (host propio, sin interfaz) que revisa **cada minuto** y marca como caducadas las pendientes vencidas. Además, **la regla no depende de que ese proceso haya corrido**: una inscripción pendiente cuya fecha límite ya pasó **nunca** cuenta para el aforo ni se puede confirmar, aunque el proceso aún no la haya marcado.
- Q: ¿Qué pasa si el pago se confirma justo cuando la inscripción caduca? → A: El pago solo es válido si el instante en que el sistema lo procesa es **estrictamente anterior** a la fecha límite. Si coincide con ella o es posterior, la inscripción **caduca** y el pago **no se aplica** (no queda ningún cobro asociado). La caducidad es definitiva: para participar, el capitán tiene que inscribir de nuevo el equipo, con una inscripción y un pago nuevos. La comprobación del plazo y el cambio de estado se hacen de forma indivisible.
- Q: ¿Qué significa exactamente que confirmar dos veces el mismo pago «no tenga efectos»? → A: Cada intento de pago tiene una **referencia única**. Repetir la confirmación con la **misma referencia** sobre una inscripción ya confirmada devuelve el **mismo resultado exitoso** que la primera, sin cambiar la fecha de confirmación, sin ocupar otra plaza, sin registrar otro cobro y sin duplicar avisos. Confirmar con una referencia **distinta** una inscripción ya confirmada se rechaza porque ya está pagada.
- Q: ¿Qué equipos cuentan para el número máximo? → A: Cuentan las inscripciones **confirmadas** y las **pendientes que no han vencido**. No cuentan las caducadas ni las canceladas.
- Q: ¿Qué se guarda entre los pasos del asistente, cuándo se borra, cuándo se retiene la plaza y qué pasa si el capitán abandona? → A: Entre el paso de datos del equipo y el de jugadores solo se guarda **temporalmente** lo imprescindible (nombre del equipo y torneo elegido), asociado a la sesión del capitán. **No se retiene ninguna plaza** hasta que el capitán confirma el paso de jugadores: en ese momento se crea la inscripción **pendiente**, se retiene la plaza y empieza a contar el plazo. Desde entonces el estado vive en la inscripción y la sesión solo recuerda cuál es. El estado temporal se borra al crear la inscripción, al cancelar el asistente y al expirar la sesión por inactividad. Si el capitán **abandona antes** de confirmar los jugadores, no queda nada retenido. Si abandona **durante el pago**, la inscripción sigue pendiente y caduca sola; mientras no venza, puede volver a ella desde «Mis inscripciones» y pagar.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - El organizador crea y publica un torneo (Priority: P1)

Un organizador crea un torneo indicando la cancha, la fecha y hora, el número máximo de equipos, la cuota por equipo, el mínimo y máximo de jugadores por equipo y, opcionalmente, una edad mínima. Mientras está en borrador solo lo ve él. Cuando lo abre, los capitanes pueden inscribir equipos.

**Why this priority**: sin torneos abiertos no hay nada que inscribir. Es la base de todo lo demás.

**Independent Test**: se puede probar entera creando un torneo y comprobando que solo su organizador puede modificarlo, abrirlo y cerrarlo, y que un torneo abierto aparece en el listado público.

**Acceptance Scenarios**:

1. **Given** un organizador autenticado, **When** crea un torneo con datos válidos, **Then** el torneo queda en borrador y solo él lo ve.
2. **Given** un torneo en borrador de su organizador, **When** lo abre, **Then** aparece en el listado público con las plazas disponibles.
3. **Given** un organizador que no es el del torneo, **When** intenta modificarlo, abrirlo o cerrarlo, **Then** la operación se rechaza.
4. **Given** un organizador, **When** crea un torneo con máximo de jugadores menor que el mínimo, cuota negativa, cero equipos o fecha pasada, **Then** se rechaza con un mensaje que explica el motivo.

---

### User Story 2 - El capitán inscribe a su equipo en varios pasos y retiene la plaza (Priority: P1)

Un jugador autenticado elige un torneo abierto y, como capitán, inscribe a su equipo en tres pasos: datos del equipo, jugadores y pago. Al confirmar los jugadores, la inscripción queda **pendiente de pago**, retiene la plaza durante 30 minutos y la pantalla de pago muestra el tiempo que le queda.

**Why this priority**: es el flujo principal y el que ejercita la mayoría de las reglas (aforo, edad, un jugador por equipo, retención).

**Independent Test**: se puede probar hasta la inscripción pendiente, sin pago: tras confirmar los jugadores existe una inscripción pendiente con fecha límite y la plaza deja de estar disponible para otros.

**Acceptance Scenarios**:

1. **Given** un torneo abierto con plazas, **When** el capitán completa los datos del equipo y confirma una lista válida de jugadores, **Then** se crea una inscripción pendiente con su fecha límite y la plaza queda retenida.
2. **Given** un capitán en el paso de jugadores, **When** la lista tiene menos jugadores que el mínimo o más que el máximo, **Then** no se crea la inscripción y se explica el motivo.
3. **Given** un capitán, **When** incluye un jugador menor de 16 años o por debajo de la edad mínima del torneo en la fecha del torneo, **Then** se rechaza.
4. **Given** un jugador que ya forma parte de un equipo con inscripción pendiente o confirmada en el mismo torneo, **When** otro capitán lo incluye en su equipo, **Then** se rechaza.
5. **Given** un torneo con todas las plazas ocupadas por inscripciones confirmadas o pendientes no vencidas, **When** un capitán confirma sus jugadores, **Then** se rechaza por torneo completo y no se crea nada.
6. **Given** un capitán en el paso de datos del equipo, **When** abandona el asistente o expira su sesión, **Then** no queda ninguna inscripción ni plaza retenida y el estado temporal se borra.
7. **Given** un usuario sin sesión o que no es jugador, **When** intenta inscribir un equipo, **Then** se le pide iniciar sesión o se rechaza.

---

### User Story 3 - El capitán paga con la pasarela simulada (Priority: P1)

El capitán paga la inscripción pendiente. La pasarela simulada acepta o rechaza. Si acepta, la inscripción queda **confirmada**. Si rechaza, la inscripción sigue pendiente y puede reintentar mientras no venza el plazo.

**Why this priority**: sin el pago la inscripción no llega a confirmarse y el torneo no sirve.

**Independent Test**: se puede probar con una inscripción pendiente creada directamente, aceptando y rechazando el pago, y repitiendo una confirmación.

**Acceptance Scenarios**:

1. **Given** una inscripción pendiente dentro de plazo, **When** el capitán paga y la pasarela acepta, **Then** la inscripción pasa a confirmada con su fecha de confirmación y el importe de la cuota vigente al inscribir.
2. **Given** una inscripción pendiente dentro de plazo, **When** la pasarela rechaza el pago, **Then** la inscripción sigue pendiente con la misma fecha límite y el capitán puede reintentar con un intento nuevo.
3. **Given** una inscripción ya confirmada, **When** se repite la confirmación con la misma referencia de pago, **Then** el resultado es el mismo éxito y no cambia nada (ni fecha de confirmación, ni plazas, ni cobros).
4. **Given** una inscripción ya confirmada, **When** se confirma con otra referencia de pago distinta, **Then** se rechaza porque ya está pagada.
5. **Given** una inscripción pendiente cuyo plazo vence en ese mismo instante o ya venció, **When** llega la confirmación del pago, **Then** la inscripción caduca, el pago no se aplica y se informa al capitán.
6. **Given** un jugador que no es el capitán de la inscripción, **When** intenta pagarla o verla, **Then** se rechaza.
7. **Given** el capitán que recarga la página o pulsa dos veces el botón de pagar, **When** se reenvía el mismo intento de pago, **Then** no se duplica ningún efecto.

---

### User Story 4 - Las inscripciones sin pagar caducan y liberan la plaza (Priority: P2)

Si una inscripción pendiente llega a su fecha límite sin pago, caduca y la plaza vuelve a estar disponible para otros equipos.

**Why this priority**: evita que equipos que no pagan bloqueen plazas, pero el flujo básico funciona sin ella.

**Independent Test**: se puede probar con un reloj controlado: se crea una inscripción pendiente, se avanza el reloj más allá del plazo y se comprueba el estado y la disponibilidad.

**Acceptance Scenarios**:

1. **Given** una inscripción pendiente vencida, **When** se ejecuta la revisión periódica, **Then** pasa a caducada y la plaza queda libre.
2. **Given** una inscripción pendiente vencida que la revisión periódica aún no ha marcado, **When** otro capitán confirma sus jugadores en un torneo que estaba lleno solo por ella, **Then** se acepta, porque una pendiente vencida no cuenta para el aforo.
3. **Given** una inscripción caducada, **When** el capitán intenta pagarla, **Then** se rechaza y se le indica que debe inscribir de nuevo.
4. **Given** una inscripción confirmada o cancelada, **When** se ejecuta la revisión periódica, **Then** no cambia.
5. **Given** varias inscripciones vencidas, **When** se ejecuta la revisión periódica varias veces, **Then** el resultado es el mismo que tras la primera vez.

---

### User Story 5 - El capitán ve y cancela sus inscripciones pendientes (Priority: P3)

El capitán ve «Mis inscripciones» con su estado y, si una está pendiente, puede reanudar el pago o cancelarla para liberar la plaza.

**Why this priority**: mejora la experiencia y permite recuperar un pago interrumpido, pero no es imprescindible para el flujo principal.

**Independent Test**: se puede probar con inscripciones en distintos estados y comprobando qué acciones ofrece cada una.

**Acceptance Scenarios**:

1. **Given** un capitán con inscripciones en varios estados, **When** abre «Mis inscripciones», **Then** ve solo las suyas, con su estado y, si están pendientes, el tiempo restante.
2. **Given** una inscripción pendiente dentro de plazo, **When** el capitán la cancela, **Then** pasa a cancelada y la plaza queda libre.
3. **Given** una inscripción confirmada, **When** el capitán intenta cancelarla, **Then** no se permite (los reembolsos están fuera de alcance).
4. **Given** otro jugador, **When** intenta ver o cancelar una inscripción ajena, **Then** se rechaza.

---

### Edge Cases

- **Última plaza simultánea:** dos capitanes confirman sus jugadores a la vez cuando solo queda una plaza. Solo uno obtiene la inscripción pendiente; el otro recibe «torneo completo». Nunca puede haber más inscripciones que cuentan que plazas.
- **Pago y caducidad en el mismo instante:** gana la caducidad (ver clarificaciones).
- **Pago aceptado por la pasarela pero caducidad previa al registro:** si al registrar el resultado el plazo ya venció, la inscripción caduca y el pago no se aplica.
- **Torneo cerrado o empezado con inscripciones pendientes:** el pago de una pendiente solo se permite si el torneo no ha empezado; si empezó, la inscripción caduca.
- **Cambio de configuración del plazo:** no afecta a las inscripciones ya creadas.
- **Cambio de hora (octubre y marzo):** la fecha del torneo y los plazos se comparan como instantes, no como hora local.
- **Jugador sin cuenta o inexistente en la lista:** se rechaza la lista indicando qué jugador no es válido.
- **El capitán no incluido en la lista:** el capitán siempre forma parte del equipo y cuenta para el mínimo y el máximo.
- **Nombre de equipo repetido** en el mismo torneo con inscripción pendiente o confirmada: se rechaza.
- **Reintento tras un rechazo repetido:** no hay límite de intentos hasta que venza el plazo.
- **Sesión caducada a mitad del asistente:** se vuelve al primer paso con un aviso y sin retener nada.

## Requirements *(mandatory)*

### Functional Requirements

**Torneos**

- **FR-001**: El sistema MUST permitir a un organizador crear un torneo con cancha, fecha y hora, número máximo de equipos (≥ 1), cuota por equipo (≥ 0), mínimo y máximo de jugadores por equipo (mínimo ≥ 1 y máximo ≥ mínimo) y, opcionalmente, edad mínima (nunca inferior a 16).
- **FR-002**: Un torneo MUST tener los estados borrador, abierto y cerrado. Solo su organizador MUST poder modificarlo, abrirlo o cerrarlo (R7).
- **FR-003**: El sistema MUST listar públicamente los torneos abiertos con sus plazas disponibles.
- **FR-004**: El sistema MUST rechazar la creación de un torneo con fecha pasada.

**Inscripción del equipo**

- **FR-005**: El sistema MUST permitir inscribir equipos solo en torneos abiertos y antes de su hora de inicio.
- **FR-006**: El capitán MUST ser el jugador autenticado; el sistema MUST ignorar cualquier capitán indicado en la petición (R8).
- **FR-007**: El asistente MUST tener tres pasos: datos del equipo, jugadores y pago.
- **FR-008**: El sistema MUST guardar entre los dos primeros pasos solo el nombre del equipo y el torneo elegido, asociados a la sesión del capitán, y MUST borrarlos al crear la inscripción, al cancelar el asistente y al expirar la sesión por inactividad.
- **FR-009**: El sistema MUST NOT retener ninguna plaza hasta que el capitán confirme el paso de jugadores.
- **FR-010**: Al confirmar el paso de jugadores, el sistema MUST crear, de forma atómica, una inscripción pendiente que retiene la plaza, con una fecha límite igual al instante de creación más el plazo configurado (30 minutos por defecto).
- **FR-011**: El número de jugadores del equipo, incluido el capitán, MUST estar entre el mínimo y el máximo del torneo.
- **FR-012**: Todo jugador del equipo MUST tener cuenta en la plataforma, tener al menos 16 años (y la edad mínima del torneo, si la hay) en la fecha del torneo y no estar en otro equipo con inscripción pendiente vigente o confirmada del mismo torneo.
- **FR-013**: El nombre del equipo MUST ser único entre las inscripciones pendientes vigentes y confirmadas del mismo torneo.
- **FR-014**: El importe de la inscripción MUST ser la cuota por equipo vigente al crearla y MUST conservarse como dato histórico.
- **FR-015**: Para el número máximo de equipos, MUST contar cada inscripción confirmada y cada inscripción pendiente cuya fecha límite no haya pasado. Las caducadas y las canceladas MUST NOT contar.
- **FR-016**: Nunca MUST haber más inscripciones que cuentan que plazas, incluso con peticiones simultáneas.

**Pago simulado**

- **FR-017**: El sistema MUST ofrecer una pasarela simulada que acepta o rechaza cada intento de pago. No MUST solicitar ni guardar datos de tarjeta.
- **FR-018**: El resultado de la pasarela simulada MUST poder controlarse en pruebas y demostraciones de forma determinista, mediante un valor ficticio de prueba introducido por el capitán.
- **FR-019**: Cada intento de pago MUST tener una referencia única.
- **FR-020**: Si la pasarela acepta y el instante de procesamiento es estrictamente anterior a la fecha límite, la inscripción MUST pasar a confirmada, con su fecha de confirmación.
- **FR-021**: Si la pasarela rechaza, la inscripción MUST seguir pendiente con la misma fecha límite y el capitán MUST poder reintentar.
- **FR-022**: Si el instante de procesamiento coincide con la fecha límite o es posterior, la inscripción MUST caducar y el pago MUST NOT aplicarse.
- **FR-022b**: Si el torneo ya ha empezado, una inscripción pendiente MUST NOT poder confirmarse: caduca igual que si hubiera vencido su plazo.
- **FR-023**: Repetir la confirmación con la misma referencia sobre una inscripción ya confirmada MUST devolver el mismo resultado exitoso sin ningún efecto adicional (idempotencia).
- **FR-024**: Confirmar con una referencia distinta una inscripción ya confirmada MUST rechazarse.
- **FR-025**: Solo el capitán MUST poder pagar, ver y cancelar su inscripción (R8).

**Caducidad**

- **FR-026**: Un proceso periódico en segundo plano, ejecutado cada minuto, MUST marcar como caducadas las inscripciones pendientes vencidas.
- **FR-027**: Las reglas de aforo y de confirmación MUST evaluar siempre la fecha límite contra el reloj, sin depender de que el proceso periódico haya corrido.
- **FR-028**: La caducidad MUST ser definitiva: una inscripción caducada no vuelve a pendiente ni se puede pagar.
- **FR-029**: El proceso periódico MUST ser idempotente: ejecutarlo varias veces seguidas MUST dar el mismo resultado.
- **FR-030**: El proceso periódico MUST NOT modificar inscripciones confirmadas ni canceladas.

**Consulta y cancelación**

- **FR-031**: El capitán MUST poder ver sus inscripciones con su estado y, si están pendientes, el tiempo restante.
- **FR-032**: El capitán MUST poder cancelar una inscripción pendiente, y la plaza MUST quedar libre. Una inscripción confirmada MUST NOT poder cancelarse.

**Calidad y datos**

- **FR-033**: Los avisos tras redirigir (inscripción creada, pago aceptado o rechazado, caducada) MUST mostrarse una sola vez.
- **FR-034**: Los datos de ejemplo y de prueba MUST ser ficticios y solo se MUST guardar lo imprescindible de cada jugador.

### Key Entities *(include if feature involves data)*

- **Torneo (`Tournament`)**: cancha, fecha y hora, máximo de equipos, cuota por equipo, mínimo y máximo de jugadores por equipo, edad mínima opcional, organizador y estado (borrador, abierto, cerrado). Conoce sus inscripciones y es responsable de las reglas que dependen del conjunto (aforo).
- **Equipo (`Team`)**: nombre, capitán (un jugador) y los jugadores que lo forman. Pertenece a una inscripción.
- **Inscripción de equipo (`TournamentRegistration`)**: torneo, equipo, estado (pendiente, confirmada, caducada o cancelada), fecha de creación, fecha límite, fecha de confirmación, importe y las referencias de los pagos. Solo cambia de estado por las transiciones permitidas.
- **Pago (`Payment`)**: referencia única, inscripción, resultado (aceptado o rechazado), instante de procesamiento. No contiene datos de tarjeta.
- **Jugador (`Player`)**: ya existe; se reutiliza como capitán y como miembro del equipo.

### Transiciones de estado de la inscripción

| Desde | Hacia | Condición |
|---|---|---|
| (nueva) | Pendiente | El capitán confirma los jugadores y hay plaza |
| Pendiente | Confirmada | Pago aceptado antes de la fecha límite |
| Pendiente | Caducada | Llega la fecha límite sin pago, o el pago llega en la fecha límite o después |
| Pendiente | Cancelada | El capitán la cancela |
| Confirmada, Caducada, Cancelada | — | Estados finales |

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Un capitán completa la inscripción de un equipo y el pago en menos de 3 minutos siguiendo el asistente.
- **SC-002**: El 100 % de las inscripciones pendientes que superan su plazo dejan de contar para el aforo desde ese mismo instante, y quedan marcadas como caducadas en menos de 2 minutos.
- **SC-003**: Con 20 intentos simultáneos sobre la última plaza, exactamente 1 obtiene la inscripción y 19 reciben «torneo completo».
- **SC-004**: Confirmar 10 veces seguidas el mismo pago deja exactamente 1 confirmación, 1 cobro registrado y 0 plazas adicionales ocupadas.
- **SC-005**: Ningún usuario distinto del capitán puede pagar, ver o cancelar una inscripción ajena (0 casos en las pruebas de seguridad).
- **SC-006**: Abandonar el asistente antes de confirmar los jugadores deja 0 plazas retenidas y 0 datos temporales pasados 30 minutos.
- **SC-007**: El código nuevo supera el quality gate: cobertura del código nuevo ≥ 80 %, duplicación ≤ 3 % y calificación A en fiabilidad, seguridad y mantenibilidad.

## Assumptions

- Los jugadores del equipo ya tienen cuenta en la plataforma y se identifican por su apodo; invitar a jugadores sin cuenta queda fuera de alcance.
- El organizador crea los torneos con la cancha de entre las suyas (la misma regla de propiedad que ya existe para las canchas y los partidos).
- Un jugador solo puede estar en un equipo por torneo, pero puede estar en equipos de torneos distintos.
- No hay notificaciones por correo: los avisos son los de pantalla.
- El plazo de retención y el intervalo de revisión se configuran; los valores por defecto son 30 minutos y 1 minuto.
- El valor ficticio de prueba que controla el resultado de la pasarela simulada (por ejemplo, un código que fuerza aceptar o rechazar) se concreta en el plan, sin datos de tarjeta.
- La caducidad se evalúa siempre en instantes (`DateTimeOffset`), con la hora del torneo interpretada en `Europe/Madrid`.
- **Fuera de alcance:** reembolsos, pasarelas reales, cuadro de partidos y resultados del torneo, lista de espera, y cancelar una inscripción confirmada.
- **Dependencias:** cuentas y roles (Parte II), `TimeProvider`, el host `CourtConnect.Worker` y las reglas R7 y R8.
