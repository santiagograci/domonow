# Registro de Uso de Inteligencia Artificial (AI-USAGE)

**Proyecto:** DomoNow – Control de Parqueaderos de Visitantes
**Herramientas utilizadas:** Antigravity (IDE Agéntico) y Gemini (Arquitectura, Pair Programming y Revisión Técnica)

---

## 1. Casos de Uso de IA Durante el Desarrollo

A continuación se documentan los 5 momentos clave donde se empleó Inteligencia Artificial como copiloto de ingeniería, detallando el criterio técnico aplicado para aceptar, modificar o rechazar las propuestas generadas.

### Caso 1: Arquitectura del Backend y Prevención de Sobreingeniería
* **Problema:** Definir la estructura de la solución en .NET 8 para un módulo que debe ser escalable dentro de DomoNow sin caer en complejidad accidental ni superar el límite de 6 horas de desarrollo.
* **Herramienta:** Gemini + Antigravity.
* **Instrucción:** *"Diseña una Clean Architecture pragmática en .NET 8 (Domain, Application, Infrastructure, Api + UnitTests) para el módulo de parqueaderos de visitantes sin librerías innecesarias."*
* **Resultado:** La IA generó inicialmente una estructura con 4 proyectos bien desacoplados, pero sugirió incorporar *MediatR*, *AutoMapper* y un patrón *Generic Repository* sobre Entity Framework Core.
* **Decisión del ingeniero:** **Acepté parcialmente / Modifiqué.** Conservé la separación estricta en 4 capas con inversión de dependencias (`IParkingDbContext`), pero **rechacé** MediatR, AutoMapper y el repositorio genérico, optando por servicios de aplicación explícitos, proyección directa con EF Core y records DTO inmutables.
* **Justificación:** EF Core ya implementa Unit of Work y Repository (`DbSet<T>`). Añadir MediatR y AutoMapper en un dominio con 4 casos de uso introduce indirección innecesaria, oculta errores de mapeo en tiempo de ejecución y dificulta la depuración sin aportar valor real en esta escala.

---

### Caso 2: Control de Concurrencia en Asignación Simultánea (Regla 6)
* **Problema:** Garantizar que dos guardas de seguridad que asignen el mismo parqueadero en el mismo milisegundo no puedan generar dos asignaciones activas simultáneas.
* **Herramienta:** Antigravity.
* **Instrucción:** *"Implementa el caso de uso de creación de asignación de parqueadero asegurando consistencia ante solicitudes concurrentes."*
* **Resultado:** La IA propuso realizar una consulta previa (`AnyAsync(a => a.ParkingSpotId == id && a.Status == Active)`) antes de insertar la asignación y cambiar el estado de la celda.
* **Decisión del ingeniero:** **Rechacé parcialmente y fortalecí la solución.** Mantuve la validación previa como primera barrera rápida de negocio, pero añadí una **defensa en profundidad de 3 capas**: concurrencia optimista (`RowVersion`) en `ParkingSpot`, ejecución dentro de una transacción atómica (`ExecuteInTransactionAsync`) y un **índice único filtrado en SQL Server** (`IX_ParkingAssignments_ParkingSpotId_ActiveUnique` con `WHERE [Status] = 'Active'`), traduciendo las colisiones a `HTTP 409 Conflict` (`ProblemDetails`).
* **Justificación:** Una validación `SELECT` previa al `INSERT` sufre condiciones de carrera (*Time-of-Check to Time-of-Use*). Solo una restricción física a nivel de motor relacional junto con control optimista garantiza integridad transaccional real bajo alta concurrencia.

---

### Caso 3: Modelado Rico de Dominio y Normalización de Placas (Regla 4)
* **Problema:** Evitar que la normalización de placas (`"abc-123"` -> `"ABC123"`) y las reglas de transición de estado quedaran dispersas en controladores o servicios.
* **Herramienta:** Gemini + Antigravity.
* **Instrucción:** *"Modela las entidades ParkingSpot y ParkingAssignment junto con un Value Object LicensePlate que encapsule invariantes y normalización."*
* **Resultado:** La IA creó el Value Object `LicensePlate` con normalización mediante expresiones regulares y métodos de negocio (`Occupy()`, `Release()`, `Checkout()`) en las entidades, pero dejó los setters de las propiedades como `public set;` para facilitar la hidratación de EF Core.
* **Decisión del ingeniero:** **Modifiqué.** Cambié todos los setters de las entidades de dominio a `private set;` y encapsulé la creación de `ParkingAssignment` exclusivamente a través de su método factory estático `ParkingAssignment.Create(...)`.
* **Justificación:** EF Core 8 soporta mapeo nativo sobre propiedades con `private set` y constructores privados sin parámetros. Exponer `public set` rompía la encapsulación del dominio permitiendo mutar estados fuera de las reglas de negocio.

---

### Caso 4: Diseño de Pruebas Automatizadas Relevantes en xUnit
* **Problema:** Construir una suite de pruebas unitarias de alto valor centrada en invariantes críticas de negocio y casos borde, evitando pruebas triviales de getters/setters.
* **Herramienta:** Antigravity.
* **Instrucción:** *"Genera pruebas en xUnit para las reglas de negocio críticas: asignación válida, celdas ocupadas o fuera de servicio, validación temporal de salida y propagación de conflictos de concurrencia."*
* **Resultado:** La IA generó pruebas unitarias para el dominio y servicios, utilizando `EF Core InMemory` para probar el servicio de aplicación.
* **Decisión del ingeniero:** **Acepté con ajustes.** Conservé las pruebas parametrizadas (`[Theory]`) sobre `LicensePlate`, `ParkingSpot` y `ParkingAssignment`, pero ajusté las pruebas de `ParkingAssignmentService` para verificar explícitamente el lanzamiento de `ConcurrencyConflictException` ante excepciones de concurrencia y documenté en el README que `InMemory` no evalúa índices filtrados SQL (reservando eso para pruebas de integración con SQL Server).
* **Justificación:** El proveedor `InMemory` de EF Core no ejecuta transacciones reales ni índices únicos filtrados; confiar ciegamente en él daría una falsa sensación de seguridad respecto a la Regla 6.

---

### Caso 5: Gestión Reactiva de Estado y Manejo de Errores en Angular
* **Problema:** Implementar una interfaz operativa para portería que refleje cambios de estado al instante y muestre errores claros del backend (`400`, `404`, `409`) sin duplicar lógica `try/catch` en cada componente.
* **Herramienta:** Antigravity.
* **Instrucción:** *"Construye la vista de Parqueaderos de Visitantes en Angular usando Standalone Components, Signals e interceptor centralizado para respuestas ProblemDetails."*
* **Resultado:** La IA generó los componentes standalone con Signals y un `HttpInterceptorFn`, pero manejaba los mensajes de error mostrando directamente `error.message` técnico de Angular (`Http failure response for...`).
* **Decisión del ingeniero:** **Modifiqué.** Ajusté el interceptor HTTP para inspeccionar el cuerpo `ProblemDetails` (RFC 7807) enviado por la API .NET (`error.error?.detail || error.error?.title`) y mapear mensajes comprensibles para el operador de portería, especialmente ante conflictos `409` que disparan una recarga automática de la grilla.
* **Justificación:** Un operador de vigilancia necesita saber *"El parqueadero P15 acaba de ser ocupado por otro turno"* y ver la grilla actualizada, no un código de error técnico de red.

---

## 2. AI Code Review

Una vez completada la implementación funcional, se sometió el repositorio completo a una auditoría estática asistida por IA buscando fallos de arquitectura, bugs ocultos, problemas de concurrencia, seguridad, rendimiento y pruebas faltantes.

A continuación se presentan los **3 hallazgos más relevantes** y la decisión técnica tomada sobre cada uno:

### Hallazgo 1: Manejo de `SqlException` dentro de `DbUpdateException` ante colisiones del índice único filtrado
* **Categoría:** Concurrencia y Manejo de Errores.
* **Descripción del hallazgo:** En `ParkingAssignmentService.CreateAssignmentAsync`, cuando dos hilos superan simultáneamente la lectura optimista e intentan insertar en `ParkingAssignments`, SQL Server lanza una excepción de violación de índice único (`SqlException` con códigos `2601` o `2627`) envuelta en `DbUpdateException`, la cual no siempre es capturada por `catch (DbUpdateConcurrencyException)` (que aplica únicamente a `UPDATE`/`DELETE` con `RowVersion`). Si no se inspecciona `DbUpdateException.InnerException`, la API devolvería `500 Internal Server Error` en lugar de `409 Conflict`.
* **¿Estás de acuerdo?:** **Sí.**
* **Acción tomada:** **Corregido.** Se encapsuló la detección de errores de unicidad en un método auxiliar privado (`IsUniqueConstraintViolation(DbUpdateException ex)`) que inspecciona `SqlException.Number is 2601 or 2627` y relanza `ConcurrencyConflictException`, garantizando siempre una respuesta `HTTP 409 Conflict` con `ProblemDetails`.
* **Justificación técnica:** En SQL Server, la inserción concurrente sobre una tabla protegida por un índice único filtrado dispara un error de restricción de índice (`2601`), no un fallo de conteo de filas afectadas (`DbUpdateConcurrencyException`). Capturar ambos escenarios asegura consistencia total en la API.

---

### Hallazgo 2: Validación insuficiente de duplicidad de vehículo activo dentro de la propiedad
* **Categoría:** Integridad de Negocio / Posible Bug Operativo.
* **Descripción del hallazgo:** El diseño inicial impedía que un parqueadero tuviera dos asignaciones activas (Regla 1), pero permitía registrar la misma placa (`ABC123`) simultáneamente en dos celdas distintas (`P01` y `P02`) si el operador cometía un error de digitación.
* **¿Estás de acuerdo?:** **Sí.**
* **Acción tomada:** **Corregido.** Se agregó una validación en `ParkingAssignmentService.CreateAssignmentAsync` que verifica si la placa normalizada ya posee una asignación en estado `Active` antes de crear el registro, lanzando `DomainException` (`400 Bad Request`) con un mensaje claro indicando en qué celda ya se encuentra estacionado el vehículo.
* **Justificación técnica:** Físicamente un mismo vehículo no puede ocupar dos celdas de visitantes al mismo tiempo en la misma copropiedad; prevenirlo mejora la calidad de los datos operativos y evita inconsistencias en el panel de vehículos activos.

---

### Hallazgo 3: Sugerencia de introducir un Bus de Eventos en Memoria (Domain Events Dispatcher) y Caching distribuido
* **Categoría:** Arquitectura / Complejidad Innecesaria.
* **Descripción del hallazgo:** La IA sugirió implementar un despachador de eventos de dominio (`IDomainEventDispatcher`) para desacoplar la actualización de estado de `ParkingSpot` respecto al `Checkout` de `ParkingAssignment`, además de añadir una capa de caché `IMemoryCache` en `GET /api/parking-spots`.
* **¿Estás de acuerdo?:** **No.**
* **Acción tomada:** **Rechazado (no implementado).** Se mantuvo la transición coordinada directamente dentro del agregado (`assignment.Checkout()` invoca `ParkingSpot.Release()`) dentro de la misma transacción EF Core y consultas directas sin caché intermedio.
* **Justificación técnica:** Para una propiedad con 30 celdas, una consulta indexada en SQL Server toma menos de 5 ms; introducir caché en memoria generaría riesgo de lecturas obsoletas (*stale reads*) en portería si hay múltiples clientes conectados. Asimismo, separar el cambio de estado de la celda mediante eventos asíncronos rompería la atomicidad fuerte exigida por la Regla 3 (*"Al registrar la salida de un vehículo, el parqueadero debe quedar nuevamente disponible"*).
