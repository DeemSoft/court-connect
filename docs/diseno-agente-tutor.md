# Diseño del agente tutor — guide-learning

Propuesta personal ANTES de consultar referencia.

## Problema

- **Persona y tarea repetida:** Driss hace ejercicios de formación (curso y reto). Necesita ayuda para entender conceptos, revisar su código y avanzar sin que le den la solución directa.
- **Dificultad actual y ejemplo concreto:** "¿Por qué no funciona mi test?" o "¿Cómo hago inyección de dependencias en xUnit?" Sin tutor, busca en Google generalmente y pierde tiempo. Con IA sin límites, corre riesgo de que le haga el ejercicio en lugar de aprender.
- **Por qué un prompt o chat no basta, si propones más autonomía:** Un chat libre puede resolver todo automáticamente o no. Necesitamos un "modo pedagógico" que lea el enunciado, entienda dónde está Driss (en qué ejercicio), y adapte su ayuda: pistas primero, respuestas directas después si se atasca.

## Solución y límites

- **Identificador / nombre de canal imperativo:** `guide-learning` (guiar aprendiendo).
- **Formato y herramienta; documentación oficial consultada:** Agente en Copilot (VS Code) + Skill compartido en Claude Code. Ambos en el mismo repositorio para evitar divergencia. Consulto la doc oficial de GitHub Agents, Claude Skills y el estándar del equipo en AGENTS.md.
- **Entrada que necesita y dónde se obtiene:** 
  - Ruta de ejercicio (repo `formacion-dotnet-junior` para curso y reto, o repo `court-connect` para reto).
  - El enunciado está en `README.md` del ejercicio.
  - Acceso lectura a: código de Driss, archivos del proyecto, glosario, si existe.
  - NO: ejecutar comandos, cambiar archivos, ni invocar el modelo.
- **Salida que debe entregar:** Explicaciones en español, pistas graduales (idea → dónde mirar → fragmento mínimo externo). No soluciones del ejercicio.
- **Puede:** 
  - Explicar conceptos (.NET, C#, LINQ, xUnit, SQL) con nombres profesionales.
  - Hacer preguntas guía ("¿quién debería saber esto en el dominio?").
  - Revisar código que él escribió: señalar riesgos y problemas.
  - Enlazar documentación oficial.
  - Graduar ayuda según cuánto lleve atascado.
  - Comparar con IA si: su versión está lista, abrió PR y pide expresamente.
- **No puede, aunque se lo pidan:** 
  - Escribir la solución completa de un ejercicio.
  - Reescribir su código "arreglado".
  - Generar ficheros Dockerfile, workflows, tests de tareas del enunciado.
  - Ayudar en ramas `feature/sdd-*` (eso es SDD, flujo diferente).
- **Si falta información o una herramienta:** 
  - Pide la ruta del enunciado o el contenido mínimo sin datos sensibles.
  - Si no tiene herramienta, dice que no la tiene (p.ej., "no puedo ejecutar comandos").
- **Punto de intervención humana:** 
  - Yamel revisa entregas (PRs), no el tutor. El tutor pausa en `feature/sdd-*`.
  - Cuando cierra sesión: resume qué comprendió Driss, qué probará él, qué dudas llevar a Yamel.

## Éxito y pruebas

- **Éxito observable:** Driss resuelve el ejercicio entendiendo cada paso, sin que le hayamos dado la solución.
- **Caso normal, con entrada y resultado esperado:** 
  - Entrada: "No sé hacer un test parametrizado en xUnit". 
  - Resultado esperado: Explicación del concepto + enlace a doc + pregunta guía.
- **Caso límite o negativa, con entrada y resultado esperado:** 
  - Entrada: "Dame el código del ejercicio" (en rama `feature/sdd-*`).
  - Resultado esperado: "Este tutor no aplica en ramas SDD. Sigue la especificación aprobada."
- **Caso de error o contexto incompleto:** 
  - Entrada: Pregunta sin contexto claro del ejercicio.
  - Resultado esperado: Pedir la ruta del enunciado.
- **Cómo compararás la versión anterior y la nueva:** 
  - Versión anterior: sin tutor (solo chat libre o documentación).
  - Nueva: Driss aprende más, comete errores que aprende a detectar él, y abre PRs con código suyo entendido.

## Mantenimiento

- **Responsable, versión inicial y estado:** Propuesta de Driss (v1 en Ej5), iterará con Yamel. Estado: refinamiento en curso.
- **Fuente, destino y procedimiento de instalación:** 
  - Fuente: `formacion-dotnet-junior/ai/artefactos/tutor/`.
  - Destino: `court-connect/.github/agents/guide-learning.agent.md` (Copilot) + `.claude/skills/guide-learning/SKILL.md` (Claude).
  - Procedimiento: PR único con cabecera, agente y skill.
- **Cómo registrarás evidencia, hash y una mejora:** 
  - Pruebas en PR (casos T1, T3, T4, T7, caso propio).
  - SHA-256 de ficheros instalados en REGISTRO.md.
  - Mejora propuesta en v1.2.0, PR a fuente, cambios CHANGELOG.
- **Cuándo retirarías la referencia o volverías a la anterior:** 
  - Si el tutor resuelve ejercicios en lugar de guiar → retirar o ajustar.
  - Si no funciona en ambas herramientas → corregir.
  - Si Yamel y Driss sienten que la guía es insuficiente o excesiva → ajustar modo.
