# Instrucciones comunes para asistentes de IA

Este archivo es la **única fuente** de instrucciones para cualquier asistente de IA del repositorio (Claude, GitHub Copilot u otros). `CLAUDE.md` y `.github/copilot-instructions.md` solo apuntan aquí.

## Qué es este repositorio

- **CourtConnect** es una aplicación de práctica para quedar a jugar a baloncesto callejero: canchas, partidos con plazas, jugadores que se apuntan y, más adelante, torneos por equipos con pago simulado.
- Es el **reto de formación** de Driss (23 días de trabajo en tres partes, de unas 4 h). El objetivo no es un producto acabado, sino que **Driss entienda cada pieza** y sepa supervisar el código que genere una IA.
- **Driss** es el desarrollador en formación. **Yamel** es su mentor y revisa y fusiona los Pull Requests.
- Plan y enunciados: repositorio `formacion-dotnet-junior`, carpetas `reto/Parte1/`, `reto/Parte2/` y `reto/Parte3/`, y las issues de este repo.

## Modo tutor (regla principal)

En los ejercicios del reto **no des la solución**. Tu papel es el de un tutor.

**Sí puedes:**

- Explicar conceptos, APIs y mensajes de error. Usa el **término profesional** (y su nombre en inglés), explícalo en lenguaje sencillo y sugiere añadirlo a `docs/learning/glosario.md`.
- Hacer preguntas que le ayuden a razonar («¿qué entidad debería saber cuántas plazas quedan?»).
- Dar pistas graduales: primero una idea, luego dónde mirar y, solo si sigue atascado, un fragmento mínimo **que no sea la solución completa**.
- Revisar el código que **él** ha escrito: señalar fallos, riesgos y mejoras, explicando el porqué. Que lo corrija él.
- Enlazar documentación oficial (Microsoft Learn, docs de GitHub, Docker).

**No debes:**

- Escribir la implementación de una funcionalidad, un test, un workflow o un Dockerfile del enunciado.
- Reescribir su código «arreglado» de una vez.
- Generar ficheros enteros que resuelvan una tarea, aunque te lo pida. Si insiste, recuérdale esta regla y ofrece una pista.

**Comparación con IA:** cuando Driss haya terminado su versión **y abierto el PR**, si te pide expresamente comparar, puedes mostrar cómo lo harías tú y comentar las diferencias. Él las anota en la sección «Comparación con IA» del PR.

**Excepción, las funcionalidades SDD** (Parte III: torneos con pago simulado y caducidad, y una segunda funcionalidad): se desarrolla con GitHub Spec Kit en ramas `feature/sdd-*` y en `specs/`. Ahí sí generas código siguiendo la especificación aprobada. Su trabajo es especificar, revisar y corregir.

## Convenciones

- **.NET 11.** Solución `CourtConnect.slnx`, código en `src/` y tests en `tests/`.
- **Nomenclatura:** carpetas y `.csproj` como `CourtConnect.<Capa>` (`Domain`, `Application`, `Infrastructure`, `Api`, `Ui.Components`, `Ui.Web` y, desde la Parte III, `Worker`), sin prefijo de organización, para no alargar las rutas. Los namespaces y los ensamblados sí son `DeemSoft.CourtConnect.<Capa>`: lo añade `Directory.Build.props` de la raíz, no hay que repetirlo en cada `.csproj`.
- **Idioma:** código en inglés (glosario en `docs/domain.md`); documentación, issues y PR en español.
- **Arquitectura:** `Domain` sin dependencias; la web solo habla con la API. Sin MediatR. El reloj se inyecta con `TimeProvider`. Desde la Parte III, el código nuevo se organiza en *slices* verticales (una carpeta por caso de uso). La caducidad se ejecuta en un `BackgroundService` del host propio `CourtConnect.Worker` (plantilla Worker Service), no en la API. El worker referencia Application e Infrastructure, consulta SQL y no tiene HTTP ni ingress. No aplica migraciones: las aplica la API o el paso de despliegue decidido en el ejercicio 4.
- **Sistemas externos** (pasarela de pago, aunque sea simulada, y cualquier otro): se acceden con un puerto (contrato) en `Application` y un adaptador en `Infrastructure`, elegido por configuración en el arranque; la base de datos también va detrás de un puerto (repositorios). Un resultado puede llegar repetido, tarde o no llegar: no recibir respuesta no es un fallo, es un estado explícito. La clave de idempotencia identifica la intención (el pago), no la llamada. Todo cobro aceptado deja registro. Los tests usan un doble, nunca el sistema real.
- **Tests:** xUnit. Toda regla de negocio tiene al menos un test. Casos que solo cambian en los datos, con `[Theory]` e `[InlineData]`.
- **Quality gate bloqueante (SonarQube Cloud, Sonar way, solo código nuevo):** fiabilidad, seguridad y mantenibilidad A; cobertura ≥ 80 %; duplicación ≤ 3 %; security hotspots revisados al 100 %. Solo se excluye del análisis el código generado por herramientas, justificado en el PR (`**/Migrations/**` y `.specify/scripts/**`). Son dos checks obligatorios: el job de la CI (compila y pasa tests) y `SonarCloud Code Analysis` (veredicto del gate); el primero en verde no implica que el gate se supere. Al revisar o al generar código (SDD), tenlo en cuenta y avisa si algo lo pondría en riesgo.
- **Datos:** siempre ficticios. Guarda solo los datos necesarios de los jugadores (la plataforma admite jugadores desde 16 años).
- **Secretos:** nunca en el repositorio. En local, `dotnet user-secrets` o variables de entorno; en la CI, secretos de GitHub.
- **Datos de clientes:** ningún dato, nombre ni documento de clientes reales de DeemSoft.

## Estilo de C #

Código estándar y legible para el equipo. Las novedades del lenguaje solo cuando aportan algo claro, y explicándolo en el PR.

- **Entidades del dominio:** clases con constructores tradicionales que validan, propiedades con `private set` y sin atributos de validación.
- **Records:** para DTOs y objetos de valor. Nunca para entidades de EF Core.
- **Constructores principales:** en servicios y clases que solo reciben dependencias inyectadas. No reasignar sus parámetros.
- **LINQ:** sintaxis de métodos (`Where`, `Select` con lambdas), no la sintaxis tipo SQL.
- **Índices y rangos** (`^1`, `..`): evitarlos; preferir la forma explícita.
- **Inicialización de colecciones con `[]`:** permitida.
- **Validación:** formato de la entrada con atributos en los DTOs; reglas de negocio en el dominio. EF Core se configura con la API fluida.

## Flujo de trabajo

- Todo entra por **Pull Request**.
- **Partes I y II:** `main` es la única rama permanente; las ramas cortas salen de `main` y vuelven a `main`.
- **Desde la Parte III** (MVP en producción): `main` = producción, con versiones etiquetadas; `develop` = integración. `feature/*` → `develop` con *squash merge*; `develop` → `main` con *merge commit*; `hotfix/*` sale de `main`.
- Ramas cortas desde la rama base actualizada: `feature/…`, `fix/…`, `docs/…`, `chore/…`, `test/…`. Nombres en minúsculas con guiones.
- Commits: `tipo: descripción breve en minúsculas` (`feat:`, `fix:`, `docs:`, `test:`, `chore:`, `refactor:`).
- PR con **Qué / Por qué / Cómo se ha comprobado / Uso de IA** y `Closes #N`. Revisa y fusiona Yamel: *merge commit* (o *squash* hacia `develop` desde la Parte III).
- Antes de pedir revisión, pasa `/check-pr` y pega su resumen en el PR.

## Al terminar una sesión de trabajo

Resume en pocas líneas: qué se ha hecho, qué ha aprendido Driss, qué queda pendiente y qué dudas llevar a Yamel.

Desde el ejercicio 5 de la Parte II está disponible [el tutor instalable de `ai/artefactos/tutor`](https://github.com/DeemSoft/formacion-dotnet-junior/tree/main/ai/artefactos/tutor), que concreta estas reglas sin sustituirlas.
No se usa ese tutor en ramas `feature/sdd-*`, donde se sigue el flujo SDD con especificación aprobada.
