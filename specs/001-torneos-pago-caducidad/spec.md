# Feature Specification: Torneos con pago simulado y caducidad

**Feature Branch**: `feature/sdd-torneos`

**Created**: 2026-12-27

**Status**: Draft (pendiente de revisión y aprobación del mentor antes de pasar al plan)

**Input**: User description: "Torneos por equipos con pago simulado y caducidad de las inscripciones pendientes. Un torneo tiene cancha, fecha, número máximo de equipos y cuota por equipo. Un equipo tiene nombre, un capitán (jugador) y un número mínimo y máximo de jugadores. El capitán inscribe al equipo en varios pasos (datos del equipo, jugadores y pago). La inscripción queda pendiente de pago y retiene la plaza durante un tiempo configurable. El pago se hace contra una pasarela simulada que acepta o rechaza. Si se acepta, la inscripción pasa a confirmada y confirmar dos veces el mismo pago no tiene efectos. Si vence el plazo sin pago, la inscripción caduca y la plaza queda libre. Fuera de alcance: reembolsos, pasarelas reales y el cuadro de partidos del torneo."

## Clarifications

### Session 2026-12-27

- Q: ¿Cuánto tiempo retiene la plaza una inscripción pendiente y de dónde sale ese valor? → A: **30 minutos** por defecto. El valor sale de la **configuración de la aplicación** (no está fijado en el código). El plazo se calcula **al crear** la inscripción y se guarda en ella como su fecha límite: cambiar la configuración después no altera las inscripciones que ya existen.
- Q: ¿Quién o qué hace caducar las inscripciones vencidas? → A: Un **proceso periódico en segundo plano** (host propio, sin interfaz) que revisa **cada minuto** y marca como caducadas las pendientes vencidas. Además, **la regla no depende de que ese proceso haya corrido**: una inscripción pendiente cuya fecha límite ya pasó **nunca** cuenta para el aforo ni se puede confirmar, aunque el proceso aún no la haya marcado.
- Q: ¿Qué pasa si el pago se confirma justo cuando la inscripción caduca? → A: El pago solo es válido si el instante en que el sistema lo procesa es **estrictamente anterior** a la fecha límite. Si coincide con ella o es posterior, la inscripción **caduca** y el pago **no se aplica**. Si la pasarela llegó a aceptarlo, el cobro **no se pierde**: queda registrado como «aceptado sin aplicar» (ver la respuesta sobre el dinero más abajo). La caducidad es definitiva: para participar, el capitán tiene que inscribir de nuevo el equipo, con una inscripción y un pago nuevos. La comprobación del plazo y el cambio de estado se hacen de forma indivisible.
- Q: ¿Qué significa exactamente que confirmar dos veces el mismo pago «no tenga efectos»? → A: Cada intento de pago tiene una **referencia única**. Repetir la confirmación con la **misma referencia** sobre una inscripción ya confirmada devuelve el **mismo resultado exitoso** que la primera, sin cambiar la fecha de confirmación, sin ocupar otra plaza, sin registrar otro cobro y sin duplicar avisos. Confirmar con una referencia **distinta** una inscripción ya confirmada **no la cambia**: se rechaza porque ya está pagada y, si la pasarela llegó a aceptar ese segundo cobro, queda registrado como «aceptado sin aplicar» para poder devolverlo.
- Q: ¿Qué equipos cuentan para el número máximo? → A: Cuentan las inscripciones **confirmadas** y las **pendientes que no han vencido**. No cuentan las caducadas ni las canceladas.
- Q: ¿Qué se guarda entre los pasos del asistente, cuándo se borra, cuándo se retiene la plaza y qué pasa si el capitán abandona? → A: Entre el paso de datos del equipo y el de jugadores solo se guarda **temporalmente** lo imprescindible (nombre del equipo y torneo elegido), asociado a la sesión del capitán. **No se retiene ninguna plaza** hasta que el capitán confirma el paso de jugadores: en ese momento se crea la inscripción **pendiente**, se retiene la plaza y empieza a contar el plazo. Desde entonces el estado vive en la inscripción y la sesión solo recuerda cuál es. El estado temporal se borra al crear la inscripción, al cancelar el asistente y al expirar la sesión por inactividad. Si el capitán **abandona antes** de confirmar los jugadores, no queda nada retenido. Si abandona **durante el pago**, la inscripción sigue pendiente y caduca sola; mientras no venza, puede volver a ella desde «Mis inscripciones» y pagar.

### Session 2026-12-31 (revisión del mentor)

- Q: Con una pasarela real, ¿cómo se entera el sistema del resultado si el capitán cierra el navegador? ¿Y si el aviso llega dos veces, tarde o nunca? ¿Y si se repite una referencia que fue rechazada? → A: La pasarela se trata como un **sistema externo**, aunque sea simulada. El sistema **registra el intento de pago** (referencia única, estado «en curso») **antes** de enviarlo, y el resultado se procesa **con independencia del navegador** del capitán. Un aviso repetido con la misma referencia no tiene efectos adicionales. Un aviso **tardío** se trata como un pago a destiempo (ver la pregunta siguiente). Si el aviso **nunca llega**, el intento queda «sin resultado conocido», la inscripción sigue pendiente y caduca en su fecha límite: la falta de respuesta no se interpreta como rechazo ni como éxito. Una referencia **rechazada es definitiva**: repetirla devuelve el mismo rechazo sin volver a llamar a la pasarela; para reintentar hace falta un intento nuevo con otra referencia.
- Q: Si la pasarela ya ha aceptado y la inscripción ha caducado, ¿qué pasa con el dinero del capitán y qué debe quedar registrado? → A: El pago queda registrado como **«aceptado sin aplicar»**, con su referencia, importe, instante y el motivo. El motivo puede ser que la inscripción **caducó**, que fue **cancelada** o que **ya estaba confirmada** con otro pago. La inscripción **no cambia** y se avisa al capitán de que caducó y de que el cargo tendrá que devolverse. Devolver el dinero queda **fuera de alcance**, pero el registro permite hacerlo después sin perder el rastro.
- Q: La cuota puede ser 0: ¿qué ocurre en el paso de pago? ¿Y si el organizador reduce el máximo de equipos cuando ya hay inscritos? → A: Con cuota 0 **no hay paso de pago ni pasarela**: la inscripción se **confirma al instante** al confirmar los jugadores, sin estado pendiente ni plazo. El organizador **no puede reducir el máximo por debajo** del número de inscripciones que cuentan (confirmadas más pendientes vigentes). Mientras haya inscripciones que cuentan, solo puede cambiar la cuota (para las nuevas), ajustar el máximo (nunca por debajo de las que cuentan) y abrir o cerrar el torneo. No puede cambiar la fecha, la cancha, la edad mínima ni el rango de jugadores.
- Q: Los jugadores que añade el capitán, ¿tienen que aceptar? ¿Cómo encaja con R8 y con que ya no puedan estar en otro equipo? → A: **No tienen que aceptar** en esta funcionalidad. R8 en torneos dice que solo el capitán inscribe y paga por su equipo: los demás figuran en la lista, no se inscriben ellos. Para limitar el abuso (un capitán que «bloquea» jugadores añadiéndolos) se aplican tres medidas: solo se puede añadir a jugadores con cuenta que no estén ya en otro equipo vigente del mismo torneo; cada jugador ve en «Mis equipos» los equipos en los que figura; y la retención sin pago dura solo 30 minutos. Un sistema de invitación y aceptación queda **fuera de alcance** y se anota como limitación conocida.
- Q: ¿Y si el capitán cancela con un pago en curso y después llega el «aceptado»? → A: El capitán **puede cancelar** aunque haya un pago en curso, porque bloquear la cancelación dejaría la plaza retenida hasta la fecha límite. Si después la pasarela comunica que aceptó, la inscripción **no vuelve a pendiente ni se confirma** (la plaza puede haberla ocupado otro equipo): el pago queda registrado como «aceptado sin aplicar» con el motivo «inscripción cancelada» y se avisa al capitán de que el cargo tendrá que devolverse.
- Q: ¿Están todos los motivos de caducidad? ¿Y si el torneo está cerrado pero no ha empezado? → A: Una inscripción pendiente caduca por **tres motivos**: llega su fecha límite sin pago, el pago se procesa en la fecha límite o después, o el torneo **empieza**. **Cerrar** un torneo solo impide inscripciones nuevas: las pendientes vigentes conservan su plaza y pueden pagar hasta su fecha límite o hasta que el torneo empiece.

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
5. **Given** un torneo con 3 inscripciones que cuentan, **When** el organizador intenta reducir el máximo de equipos a 2, **Then** se rechaza; si lo reduce a 3, se acepta.
6. **Given** un torneo con inscripciones que cuentan, **When** el organizador intenta cambiar la fecha, la cancha, la edad mínima o el rango de jugadores, **Then** se rechaza; cambiar la cuota solo afecta a las inscripciones nuevas.

---

### User Story 2 - El capitán inscribe a su equipo en varios pasos y retiene la plaza (Priority: P1)

Un jugador autenticado elige un torneo abierto y, como capitán, inscribe a su equipo en tres pasos: datos del equipo, jugadores y pago. Al confirmar los jugadores, la inscripción queda **pendiente de pago**, retiene la plaza durante 30 minutos y la pantalla de pago muestra el tiempo que le queda.

**Why this priority**: es el flujo principal y el que ejercita la mayoría de las reglas (aforo, edad, un jugador por equipo, retención).

**Independent Test**: se puede probar hasta la inscripción pendiente, sin pago: tras confirmar los jugadores existe una inscripción pendiente con fecha límite y la plaza deja de estar disponible para otros.

**Acceptance Scenarios**:

1. **Given** un torneo abierto con plazas y cuota mayor que 0, **When** el capitán completa los datos del equipo y confirma una lista válida de jugadores, **Then** se crea una inscripción pendiente con su fecha límite y la plaza queda retenida.
2. **Given** un capitán en el paso de jugadores, **When** la lista tiene menos jugadores que el mínimo o más que el máximo, **Then** no se crea la inscripción y se explica el motivo.
3. **Given** un capitán, **When** incluye un jugador menor de 16 años o por debajo de la edad mínima del torneo en la fecha del torneo, **Then** se rechaza.
4. **Given** un jugador que ya forma parte de un equipo con inscripción pendiente o confirmada en el mismo torneo, **When** otro capitán lo incluye en su equipo, **Then** se rechaza.
5. **Given** un torneo con todas las plazas ocupadas por inscripciones confirmadas o pendientes no vencidas, **When** un capitán confirma sus jugadores, **Then** se rechaza por torneo completo y no se crea nada.
6. **Given** un capitán en el paso de datos del equipo, **When** abandona el asistente o expira su sesión, **Then** no queda ninguna inscripción ni plaza retenida y el estado temporal se borra.
7. **Given** un usuario sin sesión o que no es jugador, **When** intenta inscribir un equipo, **Then** se le pide iniciar sesión o se rechaza.
8. **Given** un torneo con cuota 0, **When** el capitán confirma una lista válida de jugadores, **Then** la inscripción queda confirmada al instante, sin paso de pago ni plazo.
9. **Given** un torneo cerrado que aún no ha empezado, **When** un capitán intenta inscribir un equipo nuevo, **Then** se rechaza; las inscripciones pendientes vigentes siguen pudiendo pagar.
10. **Given** un jugador incluido en un equipo, **When** abre «Mis equipos», **Then** ve los equipos en los que figura.

---

### User Story 3 - El capitán paga con la pasarela simulada (Priority: P1)

El capitán paga la inscripción pendiente. La pasarela simulada acepta o rechaza. Si acepta, la inscripción queda **confirmada**. Si rechaza, la inscripción sigue pendiente y puede reintentar mientras no venza el plazo.

**Why this priority**: sin el pago la inscripción no llega a confirmarse y el torneo no sirve.

**Independent Test**: se puede probar con una inscripción pendiente creada directamente, aceptando y rechazando el pago, y repitiendo una confirmación.

**Acceptance Scenarios**:

1. **Given** una inscripción pendiente dentro de plazo, **When** el capitán paga y la pasarela acepta, **Then** la inscripción pasa a confirmada con su fecha de confirmación y el importe de la cuota vigente al inscribir.
2. **Given** una inscripción pendiente dentro de plazo, **When** la pasarela rechaza el pago, **Then** la inscripción sigue pendiente con la misma fecha límite y el capitán puede reintentar con un intento nuevo.
3. **Given** una inscripción ya confirmada, **When** se repite la confirmación con la misma referencia de pago, **Then** el resultado es el mismo éxito y no cambia nada (ni fecha de confirmación, ni plazas, ni cobros).
4. **Given** una inscripción ya confirmada, **When** se confirma con otra referencia de pago distinta, **Then** se rechaza porque ya está pagada; si la pasarela aceptó ese segundo cobro, queda registrado como «aceptado sin aplicar».
5. **Given** una inscripción pendiente cuyo plazo vence en ese mismo instante o ya venció, **When** llega la confirmación del pago, **Then** la inscripción caduca, el pago no se aplica y se informa al capitán.
6. **Given** un jugador que no es el capitán de la inscripción, **When** intenta pagarla o verla, **Then** se rechaza.
7. **Given** el capitán que recarga la página o pulsa dos veces el botón de pagar, **When** se reenvía el mismo intento de pago, **Then** no se duplica ningún efecto.
8. **Given** un intento de pago en curso, **When** el capitán cierra el navegador y la pasarela comunica el resultado después, **Then** el resultado se aplica igualmente a la inscripción si sigue dentro de plazo.
9. **Given** un resultado ya aplicado, **When** la pasarela vuelve a comunicar el mismo resultado con la misma referencia, **Then** no cambia nada.
10. **Given** un intento de pago del que nunca llega el resultado, **When** llega la fecha límite, **Then** la inscripción caduca y el intento queda como «sin resultado conocido».
11. **Given** una referencia de pago rechazada, **When** se repite esa misma referencia, **Then** se devuelve el mismo rechazo sin volver a llamar a la pasarela; el capitán necesita un intento nuevo para reintentar.
12. **Given** una inscripción caducada, **When** la pasarela comunica que aceptó un pago de esa inscripción, **Then** el pago queda registrado como «aceptado sin aplicar» con su motivo, la inscripción no cambia y se avisa al capitán.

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
6. **Given** una inscripción pendiente con plazo todavía vigente en un torneo que ya ha empezado, **When** se ejecuta la revisión periódica o el capitán intenta pagar, **Then** la inscripción caduca.

---

### User Story 5 - El capitán ve y cancela sus inscripciones pendientes (Priority: P3)

El capitán ve «Mis inscripciones» con su estado y, si una está pendiente, puede reanudar el pago o cancelarla para liberar la plaza.

**Why this priority**: mejora la experiencia y permite recuperar un pago interrumpido, pero no es imprescindible para el flujo principal.

**Independent Test**: se puede probar con inscripciones en distintos estados y comprobando qué acciones ofrece cada una.

**Acceptance Scenarios**:

1. **Given** un capitán con inscripciones en varios estados, **When** abre «Mis inscripciones», **Then** ve solo las suyas, con su estado y, si están pendientes, el tiempo restante.
2. **Given** una inscripción pendiente dentro de plazo, **When** el capitán la cancela, **Then** pasa a cancelada y la plaza queda libre.
3. **Given** una inscripción pendiente con un pago en curso, **When** el capitán la cancela y después llega el resultado «aceptado», **Then** la inscripción sigue cancelada y el pago queda registrado como «aceptado sin aplicar» con el motivo «cancelada».
4. **Given** una inscripción confirmada, **When** el capitán intenta cancelarla, **Then** no se permite (los reembolsos están fuera de alcance).
5. **Given** otro jugador, **When** intenta ver o cancelar una inscripción ajena, **Then** se rechaza.

---

### Edge Cases

- **Última plaza simultánea:** dos capitanes confirman sus jugadores a la vez cuando solo queda una plaza. Solo uno obtiene la inscripción pendiente; el otro recibe «torneo completo». Nunca puede haber más inscripciones que cuentan que plazas.
- **Pago y caducidad en el mismo instante:** gana la caducidad (ver clarificaciones).
- **Pago aceptado por la pasarela pero caducidad previa al registro:** si al registrar el resultado el plazo ya venció, la inscripción caduca y el pago queda registrado como «aceptado sin aplicar» (importe, referencia, instante y motivo) para poder devolverlo después.
- **Resultado del pago que llega dos veces, tarde o nunca:** repetido, no tiene efectos; tardío, se trata como pago a destiempo; ausente, el intento queda «sin resultado conocido» y la inscripción caduca en su fecha límite. No se interpreta la falta de respuesta como rechazo ni como éxito.
- **Referencia rechazada que se repite:** devuelve el mismo rechazo sin volver a llamar a la pasarela.
- **Torneo cerrado, pero no empezado, con inscripciones pendientes:** conservan la plaza y pueden pagar hasta su fecha límite. Cerrar solo impide inscripciones nuevas.
- **Torneo empezado con inscripciones pendientes:** caducan aunque su plazo siga vigente.
- **Cuota 0:** no hay paso de pago; la inscripción se confirma al confirmar los jugadores.
- **Organizador que reduce el máximo con equipos inscritos:** se rechaza si queda por debajo de las inscripciones que cuentan.
- **Jugador añadido sin su consentimiento:** no se pide aceptación (limitación conocida); el jugador ve en «Mis equipos» dónde figura.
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
- **FR-010**: Al confirmar el paso de jugadores en un torneo con cuota mayor que 0, el sistema MUST crear, de forma atómica, una inscripción pendiente que retiene la plaza, con una fecha límite igual al instante de creación más el plazo configurado (30 minutos por defecto). Si la cuota es 0, MUST crear directamente una inscripción confirmada, sin fecha límite (FR-040).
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
- **FR-024**: Confirmar con una referencia distinta una inscripción ya confirmada MUST rechazarse sin cambiarla. Si la pasarela llegó a aceptar ese segundo cobro, MUST registrarse como «aceptado sin aplicar» (FR-039).
- **FR-025**: Solo el capitán MUST poder pagar, ver y cancelar su inscripción (R8).

**Caducidad**

- **FR-026**: Un proceso periódico en segundo plano, ejecutado cada minuto, MUST marcar como caducadas las inscripciones pendientes vencidas y las pendientes de torneos que ya han empezado.
- **FR-027**: Las reglas de aforo y de confirmación MUST evaluar siempre la fecha límite contra el reloj, sin depender de que el proceso periódico haya corrido.
- **FR-028**: La caducidad MUST ser definitiva: una inscripción caducada no vuelve a pendiente ni se puede pagar.
- **FR-029**: El proceso periódico MUST ser idempotente: ejecutarlo varias veces seguidas MUST dar el mismo resultado.
- **FR-030**: El proceso periódico MUST NOT modificar inscripciones confirmadas ni canceladas.

**Consulta y cancelación**

- **FR-031**: El capitán MUST poder ver sus inscripciones con su estado y, si están pendientes, el tiempo restante.
- **FR-032**: El capitán MUST poder cancelar una inscripción pendiente, incluso con un pago en curso, y la plaza MUST quedar libre. Una inscripción confirmada MUST NOT poder cancelarse. Si después llega un pago «aceptado» de una inscripción cancelada, MUST aplicarse FR-039: la inscripción no vuelve a pendiente ni se confirma.

**Calidad y datos**

- **FR-033**: Los avisos tras redirigir (inscripción creada, pago aceptado o rechazado, caducada) MUST mostrarse una sola vez.
- **FR-034**: Los datos de ejemplo y de prueba MUST ser ficticios y solo se MUST guardar lo imprescindible de cada jugador.

**Pasarela como sistema externo**

- **FR-035**: Antes de enviar un pago a la pasarela, el sistema MUST registrar el intento (referencia única, estado «en curso»). El resultado MUST procesarse con independencia del navegador del capitán.
- **FR-036**: Un resultado repetido con la misma referencia MUST NOT tener efectos adicionales.
- **FR-037**: Si no llega ningún resultado, el intento MUST quedar «sin resultado conocido» y la inscripción MUST seguir pendiente hasta su fecha límite. La falta de respuesta MUST NOT interpretarse como rechazo ni como éxito.
- **FR-038**: Una referencia rechazada MUST ser definitiva: repetirla MUST devolver el mismo rechazo sin volver a llamar a la pasarela. Reintentar MUST requerir un intento nuevo con otra referencia.
- **FR-039**: Si la pasarela acepta un pago que no se puede aplicar (porque la inscripción ya caducó, fue cancelada o ya estaba confirmada con otro pago), el pago MUST registrarse como «aceptado sin aplicar» con su referencia, importe, instante y motivo; la inscripción MUST NOT cambiar y MUST avisarse al capitán. Todo cobro aceptado MUST dejar registro.
- **FR-040**: Con cuota 0 MUST NOT haber paso de pago ni llamada a la pasarela: la inscripción MUST confirmarse al confirmar los jugadores.

**Gestión del torneo con inscripciones**

- **FR-041**: Mientras un torneo tenga inscripciones que cuentan, el organizador MUST NOT poder cambiar su fecha, cancha, edad mínima ni rango de jugadores, ni reducir el máximo de equipos por debajo del número de inscripciones que cuentan. SÍ podrá cambiar la cuota (solo para inscripciones nuevas), ajustar el máximo y abrir o cerrar el torneo.
- **FR-042**: Cerrar un torneo MUST impedir inscripciones nuevas sin afectar a las pendientes vigentes, que pueden pagar hasta su fecha límite o hasta que el torneo empiece.
- **FR-043**: Un jugador MUST poder ver los equipos en los que figura («Mis equipos»). No se MUST pedir su aceptación para figurar en un equipo (limitación conocida, ver Assumptions).

### Key Entities *(include if feature involves data)*

- **Torneo (`Tournament`)**: cancha, fecha y hora, máximo de equipos, cuota por equipo, mínimo y máximo de jugadores por equipo, edad mínima opcional, organizador y estado (borrador, abierto, cerrado). Conoce sus inscripciones y es responsable de las reglas que dependen del conjunto (aforo).
- **Equipo (`Team`)**: nombre, capitán (un jugador) y los jugadores que lo forman. Pertenece a una inscripción.
- **Inscripción de equipo (`TournamentRegistration`)**: torneo, equipo, estado (pendiente, confirmada, caducada o cancelada), fecha de creación, fecha límite, fecha de confirmación, importe y las referencias de los pagos. Solo cambia de estado por las transiciones permitidas.
- **Pago (`Payment`)**: referencia única, inscripción, importe, estado, instante de procesamiento y motivo (cuando no se aplica). Estados: **en curso**, **aceptado**, **rechazado**, **sin resultado conocido** y **aceptado sin aplicar**. No contiene datos de tarjeta.
- **Jugador (`Player`)**: ya existe; se reutiliza como capitán y como miembro del equipo.

### Transiciones de estado de la inscripción

| Desde | Hacia | Condición |
|---|---|---|
| (nueva) | Pendiente | El capitán confirma los jugadores, hay plaza y la cuota es mayor que 0 |
| (nueva) | Confirmada | El capitán confirma los jugadores, hay plaza y la cuota es 0 |
| Pendiente | Confirmada | Pago aceptado antes de la fecha límite y con el torneo sin empezar |
| Pendiente | Caducada | **Motivo 1:** llega la fecha límite sin pago. **Motivo 2:** el pago se procesa en la fecha límite o después. **Motivo 3:** el torneo empieza |
| Pendiente | Cancelada | El capitán la cancela |
| Pendiente | Pendiente | El torneo se cierra (sin efecto: conserva la plaza hasta la fecha límite) |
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
- **SC-008**: Recibir 10 veces el mismo resultado de pago deja exactamente 1 efecto, y un resultado que no llega nunca no cambia el estado antes de la fecha límite.
- **SC-009**: El 100 % de los pagos aceptados que no se pueden aplicar (inscripción caducada, cancelada o ya confirmada) queda registrado como «aceptado sin aplicar», con su referencia, importe, instante y motivo.

## Assumptions

- Los jugadores del equipo ya tienen cuenta en la plataforma y se identifican por su apodo; invitar a jugadores sin cuenta queda fuera de alcance.
- El organizador crea los torneos con la cancha de entre las suyas (la misma regla de propiedad que ya existe para las canchas y los partidos).
- Un jugador solo puede estar en un equipo por torneo, pero puede estar en equipos de torneos distintos.
- No hay notificaciones por correo: los avisos son los de pantalla.
- El plazo de retención y el intervalo de revisión se configuran; los valores por defecto son 30 minutos y 1 minuto.
- El valor ficticio de prueba que controla el resultado de la pasarela simulada (por ejemplo, un código que fuerza aceptar o rechazar) se concreta en el plan, sin datos de tarjeta.
- La caducidad se evalúa siempre en instantes (`DateTimeOffset`), con la hora del torneo interpretada en `Europe/Madrid`.
- **Limitación conocida:** los jugadores añadidos por el capitán no tienen que aceptar. Un capitán podría «bloquear» a jugadores en su equipo; se limita con la regla de un equipo por torneo, la visibilidad en «Mis equipos» y los 30 minutos de retención sin pago. Un sistema de invitación y aceptación se deja para otra funcionalidad.
- **Pasarela simulada:** no mueve dinero real, pero se diseña como un sistema externo (contrato propio, resultado asíncrono, duplicado, tardío o ausente), para que cambiarla por una real no cambie las reglas de negocio.
- **Fuera de alcance:** reembolsos, pasarelas reales, cuadro de partidos y resultados del torneo, lista de espera, y cancelar una inscripción confirmada.
- **Dependencias:** cuentas y roles (Parte II), `TimeProvider`, el host `CourtConnect.Worker` y las reglas R7 y R8.
