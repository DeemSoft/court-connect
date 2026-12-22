# Retrospectiva — Parte II (Ejercicios 1-5)

## Qué aprendí

### Arquitectura en capas
- Separación de responsabilidades: **Domain** (sin dependencias), **Application** (orquesta), **Infrastructure** (acceso a datos), **Api** (presentación)
- Domain contiene lógica de negocio pura (entidades, agregados, reglas)
- Application expone casos de uso, coordina Domain + Infrastructure
- Infrastructure maneja persistencia (EF Core, repositorios)
- API traduce HTTP a Application

### Entity Framework Core
- Configuración fluida: propiedades, relaciones, restricciones
- **Owned types**: embebidos en la entidad (ej.: `Inscripción` dentro de `Equipo`)
- **Migrations**: versionado de esquema, evolución segura
- **Shadow properties**: campos de BD sin propiedad en C#
- Consultas LINQ → SQL, incluyes eager loading (`Include`)

### Testing en xUnit
- **`[Fact]`**: test sin parámetros
- **`[Theory]` + `[InlineData]`**: test parametrizado con múltiples valores
- Mocks (Moq): simular dependencias, verificar llamadas
- Arrange-Act-Assert: estructura clara
- Excepciones esperadas: `Assert.Throws<T>`

### Dominio de court-connect y decisiones pendientes de validar
- **Inscripción**: jugador solicita plaza en un pista
- **Validaciones**: no duplicar inscripciones, estado coherente
- **Estados**: pendiente → jugando → completado
- **Hipótesis del piloto, pendiente de entrevistas**: probar equipos aleatorios equilibrados. No es una conclusión del grupo.
- **Pista**: cancha donde se juega

### Control de código
- Git: commits atómicos, rama = feature o fix
- Mensajes de commit: `type(scope): descripción`
- PRs: descripción clara, review de código, merge a main
- Feedback: Yamel revisa, sugiere cambios, aprueba

---

## Qué costó más

**Decisiones de arquitectura:**
- ¿Dónde poner la lógica de inscripciones? ¿Domain o Application?
- ¿Cómo validar que un equipo no tiene más de N jugadores?
- ¿Responsabilidad de la API: traducir o ejecutar lógica?

→ **Cómo lo resolví:** Iteración con feedback de Yamel. Primera versión en Application, segunda en Domain después de revisión.

**Diseño de entidades:**
- Constructores privados (fuerzan factory methods)
- Propiedades con `private set` (evitan cambios incontrolados)
- Owned types (embeber vs. referenciar)

→ **Cómo lo resolví:** Estudiar ejemplos de DDD, aplicar gradualmente.

**Tests que verifiquen comportamiento:**
- No solo probar el código, sino la **intención**
- `[Theory]` con múltiples casos en lugar de N tests idénticos

→ **Cómo lo resolví:** Leer ejemplos en xUnit docs, escribir historias en tests (Arrange-Act-Assert).

---

## Cómo lo resolví

1. **Leer** documentación oficial: Microsoft Learn (EF Core, xUnit, ASP.NET)
2. **Experimentar**: pequeños cambios, ver error, ajustar
3. **Pedir feedback**: Yamel en PRs, explicar decisiones
4. **Iterar**: V1 (rápido) → review → V2 (mejor diseño)

---

## Expectativas para la Parte III (SDD)

**Con Spec Kit + Claude Code:**
- Especificación clara en pseudocódigo → Claude valida que el código la implementa
- Menos ambigüedad ("¿es correcto lo que hago?")
- Supervisión automática sin revisar línea a línea

---

## Preocupaciones para la Parte III

**¿Y si especifico mal la funcionalidad?**
→ Llevar prototipo a Yamel antes de la especificación final.

**¿Perderé destreza si genero código con IA?**
→ NO, porque entiendo lo que se genera y lo valido contra la especificación.

**¿Quién decide si está "bien hecho"?**
→ La especificación. Si código = spec, está correcto. Si no, corrijo spec o código.

---

## Notas

- **Tiempo invertido (Parte II):** ~20 horas
- **Ejercicios:** 5 (Dominio, Inscripciones, Testing, Ensamblador, Tutor + SDD)
- **Mayor aprendizaje:** Arquitectura en capas y decisiones que justificar
- **Mayor desafío:** Pasar de "código que funciona" a "código que tiene propósito claro"