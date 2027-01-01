# Constitución de CourtConnect

Reglas que la IA (y las personas) deben cumplir **siempre** al especificar, planificar e implementar en este repositorio. No sustituye a [`AGENTS.md`](../../AGENTS.md), que sigue siendo la **única fuente** de instrucciones para asistentes de IA: esta constitución la concreta para el desarrollo con Spec Kit y no puede contradecirla. Si hay conflicto, manda `AGENTS.md`.

## Principios fundamentales

### I. Código nuevo en slices verticales

El código nuevo se organiza en **slices verticales**: una carpeta por caso de uso (por ejemplo, `Features/Tournaments/RegisterTeam/`) que contiene su petición, su *handler*, su validación y sus tests.

- Los *handlers* son **clases normales** que se registran e inyectan por inyección de dependencias. **No se usa MediatR** ni ningún otro mediador.
- Un slice no depende de otro slice. Lo que comparten varios casos de uso vive en el dominio o en un componente común explícito.
- Las dependencias entre capas no cambian: `Domain` no depende de nada y la web solo habla con la API.

### II. Las reglas de negocio viven en el dominio y se prueban

- Toda regla de negocio se implementa en el **dominio**, en la entidad que tiene la información para comprobarla. Ni en la API, ni en la interfaz, ni en el *handler*.
- Toda regla de negocio tiene **al menos un test**. Los casos que solo cambian en los datos se escriben con `[Theory]` e `[InlineData]`.
- El reloj se inyecta con `TimeProvider`. Ninguna regla ni proceso lee la hora del sistema directamente, para poder probar plazos y caducidades con un reloj controlado.
- Las entidades son clases con constructores que validan y propiedades con `private set`. Los records se reservan para DTOs y objetos de valor.

### III. Tests y calidad bloqueantes

- Se escribe el test junto al código, no al final.
- Cobertura **≥ 80 %** del código nuevo, y se cumplen los umbrales de [`calidad.md`](https://github.com/DeemSoft/formacion-dotnet-junior/blob/main/docs/court-connect/calidad.md): fiabilidad, seguridad y mantenibilidad A, duplicación ≤ 3 % y *security hotspots* revisados al 100 %.
- Son **dos checks obligatorios**: el job de la CI (compila y pasa los tests) y `SonarCloud Code Analysis`. El primero en verde no implica que el quality gate se supere.
- Solo se excluye del análisis el **código generado por herramientas**, y siempre justificado en el PR: las migraciones de EF Core (`**/Migrations/**`) y los scripts que instala y actualiza `specify init` (`.specify/scripts/**`). Excluir código propio para aprobar el gate no vale.
- Si el código generado por la IA no supera el gate, es un hallazgo de la revisión y se corrige antes de fusionar.

### IV. Seguridad: el jugador autenticado es el actor

Las reglas **R7 y R8** se aplican también a los torneos:

- **R7:** solo el organizador de un torneo puede modificarlo, abrirlo o cerrarlo.
- **R8:** solo el **capitán** inscribe a su equipo, paga por él y cancela su inscripción pendiente. El capitán se toma de la **sesión autenticada**, nunca del cuerpo de la petición ni de un campo del formulario.
- Toda operación sobre torneos, equipos e inscripciones comprueba el rol y la pertenencia en el servidor, aunque la interfaz oculte el botón.
- Nunca se confía en identificadores recibidos del cliente sin comprobar que pertenecen al usuario autenticado.

### V. Datos mínimos y siempre ficticios

- Se guardan solo los datos imprescindibles. No se guardan datos de tarjeta, ni reales ni ficticios con formato de tarjeta: la pasarela es **simulada**.
- Todos los datos de ejemplo, de prueba y de demostración son **ficticios**. Ningún dato, nombre ni documento de clientes reales de DeemSoft.
- Los secretos nunca van en el repositorio: `dotnet user-secrets` o variables de entorno en local, y secretos de GitHub en la CI.

### VI. Web en Static SSR con el estado mínimo

- Las páginas públicas y el **asistente de inscripción** se renderizan en **Static SSR**.
- El estado entre los pasos del asistente va en la **sesión** (`[SupplyParameterFromSession]`). En la sesión se guarda **solo lo imprescindible** para continuar y se borra al terminar o al abandonar.
- Los avisos que se muestran después de redirigir (patrón *Post/Redirect/Get*) van en **TempData** (`[SupplyParameterFromTempData]`).
- Los formularios se protegen con antiforgery y repetir un envío (recargar, doble clic, botón atrás) no puede duplicar efectos.

### VII. Procesos en segundo plano en su propio host

- La caducidad y cualquier otro proceso periódico se ejecutan en un `BackgroundService` del host **`CourtConnect.Worker`**, no en la API.
- El worker referencia `Application` e `Infrastructure`, consulta SQL y no tiene HTTP ni *ingress*. No aplica migraciones.
- La corrección de las reglas **no depende** de que el proceso haya corrido: el proceso persiste el estado, pero las reglas se evalúan siempre contra el reloj (ver principio II).

### VIII. Los sistemas externos no son de fiar

La pasarela de pago (aunque sea simulada) y cualquier otro sistema externo se tratan como un sistema que **puede fallar, tardar, repetir o no contestar**. El código y las especificaciones deben ser correctos en todos esos casos:

- **Puerto y adaptador:** se accede a ellos a través de un **puerto** (un contrato, una interfaz) definido en `Application` y un **adaptador** que lo implementa en `Infrastructure`. El dominio no conoce sus errores, sus estados ni sus formatos.
- **Qué adaptador se usa:** se decide en el arranque de la aplicación (la raíz de composición), por configuración, registrando la implementación en la inyección de dependencias. Los casos de uso solo conocen el puerto, así que cambiar la pasarela simulada por una real no cambia las reglas ni los *handlers*.
- **La base de datos también va detrás de un puerto:** los repositorios son contratos de `Application` implementados en `Infrastructure` con EF Core. El dominio y los casos de uso no conocen EF Core ni SQL. Los tests usan implementaciones en memoria o dobles.
- **Sin respuesta no es fracaso:** no recibir respuesta no demuestra que la operación no se hiciera. La incertidumbre es un **estado explícito** («sin resultado conocido»), nunca se traduce a rechazo ni a éxito.
- **Idempotencia:** la clave identifica la **intención** (el pago), no cada llamada de red. Se persiste **antes** de enviar y su unicidad se garantiza de forma atómica.
- **Resultados duplicados, tardíos o ausentes:** repetidos no tienen efectos adicionales; tardíos se registran sin alterar el estado de negocio; ausentes se resuelven por plazo.
- **Reintentos con criterio:** con timeout por intento y total, y reintentos limitados. Nunca se reintenta a ciegas una operación con efecto si no hay clave de idempotencia.
- **Nada de dinero perdido:** todo cobro aceptado deja un registro, aunque no se aplique al negocio.
- **Tests con un doble:** ninguna prueba llama a un sistema real; la pasarela simulada tiene un doble controlable.

Esta regla también está en `AGENTS.md` (sección Arquitectura), que es la fuente única.

## Convenciones técnicas obligatorias

- **.NET 11**, solución `CourtConnect.slnx`, código en `src/` y tests en `tests/`, con xUnit.
- Código en inglés y documentación en español. Namespaces `DeemSoft.CourtConnect.<Capa>`.
- Estilo de C#: LINQ con sintaxis de métodos, sin índices ni rangos (`^1`, `..`), constructores principales solo en servicios con dependencias inyectadas y EF Core configurado con la API fluida.
- La validación del formato de la entrada va con atributos en los DTOs; las reglas de negocio, en el dominio.
- Fechas y horas con `DateTimeOffset`. La hora de un torneo se interpreta en la zona de su cancha (`Europe/Madrid`).
- Las operaciones que consumen una plaza (inscribir, confirmar) son **atómicas en la base de datos** y se prueba el conflicto de dos peticiones simultáneas.

## Flujo de trabajo

- Las funcionalidades SDD se desarrollan en ramas `feature/sdd-*`, con su especificación en `specs/`.
- Orden obligatorio: constitución, especificación, aclaraciones, **revisión y aprobación de la especificación por el mentor**, plan técnico, tareas, análisis de coherencia, implementación y revisión.
- No se avanza de fase si la anterior tiene aclaraciones pendientes o no está aprobada.
- Todo entra por Pull Request hacia `develop` con *squash merge*, con las secciones «Qué / Por qué / Cómo se ha comprobado / Uso de IA» y `Closes #N`.
- La persona que desarrolla debe poder explicar cada línea generada. Si no se entiende una línea, no se fusiona.

## Gobierno

Esta constitución se subordina a `AGENTS.md`. Cualquier cambio se hace por Pull Request, se justifica en la descripción y lo aprueba el mentor. Los planes, tareas e implementaciones deben comprobar su cumplimiento y justificar por escrito cualquier excepción.

**Version**: 1.2.0 | **Ratified**: 2026-12-27 | **Last Amended**: 2027-01-01
