# Piloto SDD — métricas

## Datos generales

| Campo | Valor |
|---|---|
| Funcionalidad | 2: Equipos aleatorios equilibrados |
| Herramienta de IA y modelo | Claude Code (Claude 3.5 Sonnet) |
| Versión de Spec Kit | CLI 1.4.7 instalada y comprobada el 2026-12-03; no acredita uso durante el piloto |
| Fechas | Ejercicio 5 · Parte II (30 nov - 1 dic 2026) |

## Justificación

**Herramienta:** Claude Code se elige como piloto porque:
- Proporciona especificación clara y verificación de código detallada.
- Excelente para validar si el código coincide exactamente con la especificación.
- Interfaz dedicada para SDD con comandos nativos.

**Funcionalidad:** Equipos aleatorios equilibrados porque:
- Menos complejidad que lista de espera (sin gestión de estadios de espera).
- Suficientemente interesante: requiere algoritmo de distribución equilibrada.
- Independiente de mejoras previas (no depende de caducidad ni registro de jugadores avanzado).
- Buen caso de prueba para validar el flujo SDD completo.

Esta es una elección provisional por alcance y valor como piloto. Las entrevistas siguen pendientes; no representa una conclusión ni una preferencia del grupo.

## Por fase

| Fase | Comando o paso | Tiempo (min) | Consumo de IA | Iteraciones | Notas |
|---|---|---|---|---|---|
| Curso de Microsoft Learn | — | | — | — | Pendiente: módulo SDD |
| Inicialización | `specify init` | | | | Pendiente |
| Constitución | `/speckit.constitution` | | | | Pendiente |
| Especificación | `/speckit.specify` | | | | Pendiente |
| Aclaraciones | `/speckit.clarify` | | | | Pendiente |
| Revisión de la spec por Yamel | — | | — | | Pendiente |
| Plan técnico | `/speckit.plan` | | | | Pendiente |
| Tareas | `/speckit.tasks` | | | | Pendiente |
| Análisis de coherencia | `/speckit.analyze` | | | | Pendiente |
| Implementación | `/speckit.implement` | | | | Pendiente |
| Revisión y correcciones | — | | | | Pendiente |
| **Total** | | | | | |

## Resultado

| Métrica | Valor |
|---|---|
| Líneas de código generadas (aprox.) | Pendiente |
| Tests generados / en verde | Pendiente |
| Defectos encontrados en la revisión | Pendiente |
| Defectos que se habrían evitado con una spec mejor | Pendiente |
| Porcentaje aproximado del código que tuviste que cambiar | Pendiente |
| ¿Cumple la especificación? | Pendiente |

## Defectos encontrados en la revisión

| # | Fichero | Qué estaba mal | Gravedad | ¿Lo corrigió la IA o tú? |
|---|---|---|---|---|
| (vacío en Ej5) | | | | |

## Funcionalidad 1 (Parte III): torneos con pago simulado y caducidad

### Fase 1: migración, constitución y especificación (ejercicio 1)

| Campo | Valor |
|---|---|
| Herramienta de IA y modelo | Claude Code (Claude Sonnet 5.5) |
| Versión de Spec Kit | CLI 1.4.7, integración `claude`, comandos en `.claude/skills` |
| Rama | `feature/sdd-torneos` |
| Fechas | 22-27 dic 2026 |

| Fase | Comando o paso | Tiempo (min) | Consumo de IA | Iteraciones | Notas |
|---|---|---|---|---|---|
| Rama de integración | `v0.1.0`, `develop`, ruleset, CI | | | | Hecho con Claude Code a petición; un test roto por la fecha obligó a rehacerlo en un solo commit |
| Migración a .NET 11 | PR #21 | | | | 1 test roto por QuickGrid (enlaces en vez de botones) |
| Inicialización | `specify init --here --integration claude` | | | 1 | Hubo que usar `--ignore-agent-tools`: no hay `claude` en el PATH (extensión de VS Code) |
| Constitución | `/speckit-constitution` | | | 1 | Redactada por la IA a partir de `AGENTS.md`, `calidad.md` y el enunciado; pendiente de revisión |
| Especificación | `/speckit-specify` | | | 1 | 5 historias, 35 requisitos funcionales, 7 criterios de éxito |
| Aclaraciones | `/speckit-clarify` | | | 1 | Las 6 preguntas del enunciado resueltas por la IA; pendientes de aprobación |
| Revisión de la spec por Yamel | — | | — | | **Pendiente** |

Los nombres de los comandos en esta versión llevan guion (`/speckit-specify`), no punto como en la tabla de arriba.

| Total de la fase 1 | Tiempo (min) | Consumo de IA |
|---|---|---|
| Estimado por Driss | 180 (3 h) | Ver abajo |

El tiempo es una estimación del total de la fase, no está desglosado por fila.

Consumo de IA, medido el 27 dic 2026 con Claude Code (Claude Sonnet 5.5, suscripción):

| Medida | Valor | Qué significa |
|---|---|---|
| `/context` | 211,7k de 400k tokens (53 %); 177k son mensajes | Tamaño **actual** de esta conversación, que abarca toda la fase 1. No es el total gastado |
| `/usage`, semana | 4 % del límite semanal (día 5 de 7) | Uso del **plan**, de todas las sesiones de esta máquina |
| `/usage`, últimos 7 días | 245 peticiones en 6 sesiones; 100 % Sonnet | Igual: no separa esta conversación del resto |

No hay una cifra que mida solo esta fase. Estos datos son una cota: el consumo de la fase 1 está dentro del uso del plan y su contexto ocupa el tamaño indicado.

## Conclusiones

A completar en Parte III tras ejecutar el flujo SDD completo.
