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

## Conclusiones

A completar en Parte III tras ejecutar el flujo SDD completo.
