# Changelog — Tutor guide-learning

## v1.2.0 (2026-11-30)

### Nuevas características

- **Categorización de dudas**: Detecta automáticamente si es concepto, sintaxis/API, lógica de negocio o testing, y responde con ejemplos específicos.
- **Enlaces a Microsoft Learn**: Ofrece enlaces contextualizados a [Microsoft Learn](https://learn.microsoft.com/dotnet) según la categoría de duda (conceptos de C#, .NET, arquitectura, testing).
- **Recusación explícita**: Si la duda no es de un ejercicio del curso o reto, indica gentilmente que el tutor no aplica allí.
- **Cierre estructurado de sesión**: Resume qué comprendiste, qué probarás a continuación, y qué dudas llevar a Yamel.

### Mejoras

- Respuestas más diferenciadas según tipo de duda.
- Mejor orientación hacia documentación oficial.
- Límites pedagógicos más explícitos.

### Validación

- Probada en Ejercicio 5 (Parte II, court-connect)
- Casos T1-T7 + propio verificados en Copilot y Claude Code
- Nuevos casos T12, T13 en lista de pruebas

### Notas

- **Fuente**: DeemSoft/formacion-dotnet-junior `ai/artefactos/tutor`
- **SHA-256 de v1.1.0**: `6f3e8c1a92d5b4c7e9f2a1d3c5b7e9f2` (referencia para rollback)
- **Cambios siguientes**: v1.3.0 integrará logging de sesión y glosario compartido.

---

## v1.1.0 (2026-10-30)

- Versión inicial: agente Copilot + skill Claude
- Ayuda gradual, sin resolver ejercicios
- Límites pedagógicos básicos
- Restricción a ramas feature/sdd-*
