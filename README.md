<div align="center">

# DomoNow – Control de Parqueaderos de Visitantes

**Plataforma Empresarial Full Stack para la Gestión de Disponibilidad, Asignación en Tiempo Real y Control de Concurrencia en Propiedades Horizontales**

[![.NET 8](https://img.shields.io/badge/.NET-8.0_LTS-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C# 12](https://img.shields.io/badge/C%23-12.0-239120?style=for-the-badge&logo=csharp&logoColor=white)](https://learn.microsoft.com/dotnet/csharp/)
[![EF Core 8](https://img.shields.io/badge/EF_Core-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://learn.microsoft.com/ef/core/)
[![SQL Server 2022](https://img.shields.io/badge/SQL_Server-2022-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![Angular](https://img.shields.io/badge/Angular-18%2B-DD0031?style=for-the-badge&logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x_Strict-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![xUnit](https://img.shields.io/badge/Tests-xUnit-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://xunit.net/)

</div>

---

## Tabla de Contenido

1. [Visión General y Propósito del Módulo](#1-visión-general-y-propósito-del-módulo)
2. [Arquitectura de Software y Decisiones Técnicas](#2-arquitectura-de-software-y-decisiones-técnicas)
3. [Modelo de Dominio y Base de Datos](#3-modelo-de-dominio-y-base-de-datos)
4. [Cumplimiento de Reglas de Negocio y Control de Concurrencia](#4-cumplimiento-de-reglas-de-negocio-y-control-de-concurrencia)
5. [Especificación de Contratos REST API](#5-especificación-de-contratos-rest-api)
6. [Arquitectura Frontend en Angular](#6-arquitectura-frontend-en-angular)
7. [Guía de Configuración y Ejecución Local](#7-guía-de-configuración-y-ejecución-local)
8. [Estrategia de Pruebas Automatizadas](#8-estrategia-de-pruebas-automatizadas)
9. [Supuestos Realizados y Trade-offs](#9-supuestos-realizados-y-trade-offs)
10. [Aspectos a Mejorar con Mayor Tiempo](#10-aspectos-a-mejorar-con-mayor-tiempo)
11. [Evolución de la Solución: Escalabilidad a 5.000 Propiedades](#11-evolución-de-la-solución-escalabilidad-a-5000-propiedades)
12. [Desafío Adicional – IA Aplicada: Predicción de Demanda](#12-desafío-adicional--ia-aplicada-predicción-de-demanda)

---

## 1. Visión General y Propósito del Módulo

Dentro del ecosistema **DomoNow** para la administración integral de propiedades horizontales, el control de parqueaderos de visitantes representa un punto crítico de operación en portería: requiere visibilidad instantánea de disponibilidad, trazabilidad exacta de ingresos/salidas y garantías absolutas frente a asignaciones simultáneas desde múltiples puntos de acceso.

Esta solución resuelve el ciclo completo de gestión de celdas de visitantes mediante:
* **Modelado Rico de Dominio:** Las reglas de negocio residen dentro de las entidades y Value Objects, impidiendo estados inválidos por diseño.
* **Consistencia Transaccional Fuerte:** Defensa en profundidad de tres capas contra condiciones de carrera (*race conditions*) cuando dos guardas asignan la misma celda en el mismo instante.
* **Experiencia de Operación Ágil:** Interfaz reactiva en Angular con actualización inmediata de estados, filtros rápidos y manejo estandarizado de errores provenientes del backend.

---

## 2. Arquitectura de Software y Decisiones Técnicas

### 2.1 Estructura del Repositorio

```text
domonow-visitor-parking/
├── docker-compose.yml              # Orquestación de SQL Server 2022 con healthchecks
├── README.md                       # Documentación técnica, arquitectura y diseño evolutivo
├── AI-USAGE.md                     # Bitácora crítica de ingeniería asistida por IA + AI Code Review
├── backend/
│   ├── DomoNow.Parking.sln
│   ├── src/
│   │   ├── DomoNow.Parking.Domain/         # Entidades, Value Objects, Enums y Excepciones
│   │   ├── DomoNow.Parking.Application/    # Casos de uso, DTOs e Interfaces (Puertos)
│   │   ├── DomoNow.Parking.Infrastructure/ # EF Core 8, Fluent API, Migraciones y Seeder
│   │   └── DomoNow.Parking.Api/            # Controllers REST, ProblemDetails y Swagger
│   └── tests/
│       └── DomoNow.Parking.UnitTests/      # Pruebas unitarias y de reglas de negocio (xUnit)
└── frontend/
    └── src/app/
        ├── core/                           # Modelos TS, Servicio HTTP e Interceptor de Errores
        └── features/visitor-parking/       # Vista principal, tarjetas, modal de ingreso y panel activo
```

### 2.2 Clean Architecture Pragmática (.NET 8)

Para una aplicación empresarial como DomoNow que escalará a cientos de funcionalidades, se implementó una **Clean Architecture de 4 capas** con estricta inversión de dependencias, evitando deliberadamente la sobreingeniería (se omitieron *MediatR* y *AutoMapper* porque añaden indirección innecesaria en operaciones transaccionales directas y dificultan la trazabilidad en depuración):

```mermaid
graph TD
    subgraph Presentation["DomoNow.Parking.Api (Capa de Presentación)"]
        Ctrl["REST Controllers<br/>(ParkingSpots, ParkingAssignments)"]
        Middleware["GlobalExceptionHandler<br/>(RFC 7807 ProblemDetails)"]
    end

    subgraph Application["DomoNow.Parking.Application (Casos de Uso)"]
        AppSvc["Application Services<br/>(Orquestación y Transacciones)"]
        DTOs["Immutable Records / DTOs"]
        Ports["Interfaces<br/>(IParkingDbContext, IDateTimeProvider)"]
    end

    subgraph Domain["DomoNow.Parking.Domain (Núcleo de Negocio)"]
        Entities["Rich Entities<br/>(ParkingSpot, ParkingAssignment)"]
        VO["Value Objects<br/>(LicensePlate)"]
        Ex["Domain & Concurrency Exceptions"]
    end

    subgraph Infrastructure["DomoNow.Parking.Infrastructure (Persistencia)"]
        DbCtx["ParkingDbContext + Fluent API"]
        Seeder["DbInitializer (30 Celdas Iniciales)"]
        SQL[("SQL Server 2022<br/>RowVersion + Filtered Index")]
    end

    Ctrl --> AppSvc
    AppSvc --> Entities
    AppSvc --> VO
    AppSvc --> Ports
    DbCtx -.->|Implementa| Ports
    DbCtx --> SQL
    Middleware -.->|Traduce a HTTP| Ex
```

| Proyecto | Responsabilidad | Dependencias Permitidas |
| :--- | :--- | :--- |
| **`DomoNow.Parking.Domain`** | Define el lenguaje ubicuo del negocio. Protege invariantes (`Occupy()`, `Release()`, `Checkout()`), normaliza placas (`LicensePlate`) y define excepciones de dominio. | **Cero dependencias externas** |
| **`DomoNow.Parking.Application`** | Coordina los flujos de aplicación, controla límites transaccionales y transforma entidades en contratos DTO inmutables. | `Domain` |
| **`DomoNow.Parking.Infrastructure`** | Implementa persistencia con EF Core 8, configuraciones relacionales, migraciones, índices filtrados y carga de datos semilla. | `Application`, `Domain` |
| **`DomoNow.Parking.Api`** | Expone endpoints RESTful, valida contratos HTTP, configura CORS/Swagger y estandariza errores con `IExceptionHandler`. | `Application`, `Infrastructure` |

---

## 3. Modelo de Dominio y Base de Datos

### Diagrama Entidad–Relación (ERD)

```mermaid
erDiagram
    PARKING_SPOTS ||--o{ PARKING_ASSIGNMENTS : "tiene historial de"

    PARKING_SPOTS {
        int Id PK "Identity(1,1)"
        nvarchar Code UK "MaxLength(10) - Ej: P01..P30"
        nvarchar Status "Available | Occupied | OutOfService"
        rowversion RowVersion "Token de Concurrencia Optimista"
    }

    PARKING_ASSIGNMENTS {
        int Id PK "Identity(1,1)"
        int ParkingSpotId FK "Índice Único Filtrado WHERE Status = 'Active'"
        nvarchar LicensePlate "MaxLength(15) - Normalizada (ABC123)"
        nvarchar VisitorName "MaxLength(120)"
        nvarchar DestinationUnit "MaxLength(30) - Apto / Casa destino"
        datetimeoffset EntryTime "UTC Timestamp de ingreso"
        datetimeoffset ExitTime "Nullable - UTC Timestamp de salida"
        nvarchar Status "Active | Completed | Cancelled"
    }
```

### Diseño de Entidades y Value Objects

* **`LicensePlate` (Value Object):** Garantiza que ninguna placa inválida o sin formato entre al dominio. Al invocar `LicensePlate.Create("  abc-123 ")`, sanea espacios, guiones y caracteres especiales, transforma a mayúsculas (`"ABC123"`) y valida longitud alfanumérica (`5` a `8` caracteres).
* **`ParkingSpot` (Aggregate Root):** Controla su propio ciclo de vida mediante métodos explícitos (`Occupy()`, `Release()`, `SetOutOfService()`), prohibiendo mutaciones directas desde capas externas gracias a setters privados.
* **`ParkingAssignment` (Entity):** Representa la estancia vehicular. Su método `Checkout(DateTimeOffset exitTime)` valida coherencia temporal (`exitTime >= EntryTime`) y coordina atómicamente la liberación de la celda asociada.

---

## 4. Cumplimiento de Reglas de Negocio y Control de Concurrencia

### 4.1 Trazabilidad de Reglas de Negocio

| Regla | Requerimiento Funcional | Implementación Técnica |
| :--- | :--- | :--- |
| **Regla 1** | Un parqueadero no puede tener más de una asignación activa simultáneamente. | Validación de estado en `ParkingSpot.Occupy()`, consulta previa en transacción y **restricción física mediante índice único filtrado** en SQL Server. |
| **Regla 2** | No se puede asignar un parqueadero en estado `Fuera de servicio`. | Invariante protegida en `ParkingSpot.Occupy()`: lanza `DomainException` traducida a HTTP `400 Bad Request`. |
| **Regla 3** | Al registrar la salida de un vehículo, el parqueadero vuelve a `Disponible`. | `ParkingAssignment.Checkout()` cambia estado a `Completed`, registra `ExitTime` e invoca `ParkingSpot.Release()` en la misma unidad de trabajo. |
| **Regla 4** | La placa es obligatoria y debe normalizarse (`"abc-123"` $\rightarrow$ `"ABC123"`). | Value Object `LicensePlate` ejecutado en el constructor/factory de la asignación antes de cualquier persistencia. |
| **Regla 5** | Una fecha de salida no puede ser anterior a la fecha de ingreso. | Validación explícita `if (exitTime < EntryTime)` en `ParkingAssignment.Checkout()`, lanzando `DomainException`. |
| **Regla 6** | Control robusto de concurrencia ante solicitudes simultáneas. | Defensa de **3 capas**: Concurrencia Optimista (`RowVersion`) + Transacción Atómica + Índice Único Filtrado (`HTTP 409 Conflict`). |

### 4.2 Flujo de Concurrencia bajo Condición de Carrera (Regla 6)

Una validación únicamente en memoria (`if (spot.IsAvailable)`) es vulnerable al problema *Time-of-Check to Time-of-Use (TOCTOU)* si dos usuarios envían peticiones en el mismo milisegundo. El sistema blinda esta operación en tres niveles:

```mermaid
sequenceDiagram
    autonumber
    participant P1 as Portería Norte (POST P15)
    participant P2 as Portería Sur (POST P15)
    participant API as .NET 8 Application Service
    participant DB as SQL Server 2022

    par Solicitudes Simultáneas
        P1->>API: Asignar P15 (Placa ABC123)
        P2->>API: Asignar P15 (Placa XYZ987)
    end

    API->>DB: BEGIN TRANSACTION (Ambas leen P15 Available, RowVersion = 0x01)
    API->>DB: P1 INSERT Assignment (Active) + UPDATE Spot (RowVersion -> 0x02)
    DB-->>API: P1 COMMIT Exitoso
    API->>DB: P2 INSERT Assignment (Active) + UPDATE Spot (WHERE RowVersion = 0x01)
    DB-->>API: P2 Error de Concurrencia / Unique Filtered Index (SQL 2601)
    API-->>P1: HTTP 201 Created (Asignación confirmada)
    API-->>P2: HTTP 409 Conflict (ProblemDetails: "El parqueadero acaba de ser asignado")
```

```sql
-- Índice único filtrado aplicado por EF Core Migration en SQL Server
CREATE UNIQUE INDEX [IX_ParkingAssignments_ParkingSpotId_ActiveUnique]
ON [ParkingAssignments] ([ParkingSpotId])
WHERE [Status] = 'Active';
```

---

## 5. Especificación de Contratos REST API

Todos los errores de negocio, recursos no encontrados y conflictos de concurrencia siguen el estándar **RFC 7807 (`application/problem+json`)**.

| Método | Ruta | Descripción | Parámetros / Body | Respuestas HTTP |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/parking-spots` | Obtiene el listado completo de celdas con su estado, disponibilidad y datos del vehículo si está ocupada. | Query opcional: `?status=Available\|Occupied\|OutOfService` | `200 OK`, `400 Bad Request` |
| `POST` | `/api/parking-assignments` | Registra el ingreso de un visitante y ocupa la celda seleccionada. | `{ "parkingSpotId": 15, "licensePlate": "abc-123", "visitorName": "Carlos Pérez", "destinationUnit": "302" }` | `201 Created`, `400 Bad Request`, `404 Not Found`, `409 Conflict` |
| `PUT` | `/api/parking-assignments/{id}/checkout` | Finaliza una asignación activa y libera el parqueadero. | Path: `id` (int). Body opcional: `{ "exitTime": "2026-11-26T21:00:00Z" }` | `200 OK`, `400 Bad Request`, `404 Not Found`, `409 Conflict` |
| `GET` | `/api/parking-assignments/active` | Lista todos los vehículos con asignación activa actualmente dentro de la propiedad. | Ninguno | `200 OK` |

### Ejemplo de Respuesta de Conflicto (`409 Conflict`)

```json
{
  "type": "[https://tools.ietf.org/html/rfc7231#section-6.5.8](https://tools.ietf.org/html/rfc7231#section-6.5.8)",
  "title": "Conflicto de concurrencia",
  "status": 409,
  "detail": "El parqueadero acaba de ser asignado por otro usuario. Por favor actualice la disponibilidad e intente nuevamente."
}
```

---

## 6. Arquitectura Frontend en Angular

La interfaz **"Parqueaderos de visitantes"** fue diseñada bajo estándares modernos de Angular para maximizar reactividad, claridad visual y mantenibilidad:

* **Standalone Components:** Componentes autónomos sin `NgModules` innecesarios (`VisitorParkingPage`, `ParkingSpotCardComponent`, `AssignVehicleModalComponent`, `ActiveAssignmentsPanelComponent`).
* **Gestión de Estado con Signals:** Uso de `signal()` y `computed()` para calcular en tiempo real los contadores de resumen (`Disponibles`, `Ocupados`, `Fuera de servicio`), aplicar filtros de estado instantáneos y refrescar la grilla tras cada operación sin recargar la página.
* **Tipado Estricto (`strict: true`):** Interfaces TypeScript alineadas con los contratos DTO del backend.
* **Interceptor Centralizado de Errores (`httpErrorInterceptor`):** Intercepta fallos HTTP (`400`, `404`, `409`, `500`), extrae el mensaje `detail` del `ProblemDetails` del servidor y presenta alertas claras en pantalla al operador.

---

## 7. Guía de Configuración y Ejecución Local

### Requisitos Previos

* [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) (`8.0.x`)
* [Node.js 20 LTS](https://nodejs.org/) y Angular CLI (`npm install -g @angular/cli`)
* [Docker y Docker Compose](https://docs.docker.com/get-docker/)

### Paso 1: Levantar Base de Datos SQL Server 2022

Desde la raíz del repositorio:

```bash
docker compose up -d sqlserver
```

Verifica que el contenedor esté saludable (`healthy`):

```bash
docker compose ps
```

*Cadena de conexión configurada en `backend/src/DomoNow.Parking.Api/appsettings.Development.json`:*
```text
Server=localhost,1433;Database=DomoNowParkingDb;User Id=sa;Password=DomoNow_Pass2026!;TrustServerCertificate=True;
```

> **Carga Inicial Automática (`DbInitializer`):** Al iniciar la API, se ejecutan automáticamente las migraciones pendientes de EF Core y se siembran **30 parqueaderos** (`P01`–`P24` disponibles, `P25`–`P26` fuera de servicio y `P27`–`P30` ocupados con asignaciones activas de ejemplo).

### Paso 2: Ejecutar el Backend (.NET 8 API)

```bash
cd backend/src/DomoNow.Parking.Api
dotnet run
```

* **API REST:** `http://localhost:5000` (o puerto mostrado en consola)
* **Swagger UI:** `http://localhost:5000/swagger`

### Paso 3: Ejecutar el Frontend (Angular)

En una segunda terminal:

```bash
cd frontend
npm install
npm start
```

* **Aplicación Web:** `http://localhost:4200`

### Paso 4: Ejecutar Pruebas Automatizadas

```bash
cd backend
dotnet test --logger "console;verbosity=detailed"
```

---

## 8. Estrategia de Pruebas Automatizadas

En lugar de perseguir cobertura artificial sobre código trivial (getters/setters), la suite en **xUnit** valida rigurosamente las invariantes del negocio y casos borde:

| Categoría de Prueba | Casos Cubiertos | Regla Validada |
| :--- | :--- | :--- |
| **Value Object `LicensePlate`** | Normalización de minúsculas, espacios y guiones (`"abc-123"` $\rightarrow$ `"ABC123"`), rechazo de cadenas vacías, nulas o fuera de longitud (`< 5` o `> 8`). | Regla 4 |
| **Entidad `ParkingSpot`** | Asignación válida sobre celda `Available`, rechazo con `DomainException` si está `Occupied` o `OutOfService`, liberación a `Available`. | Reglas 1, 2 y 3 |
| **Entidad `ParkingAssignment`** | Registro de checkout válido (`exitTime >= entryTime`), rechazo con `DomainException` si `exitTime < entryTime`, rechazo de doble checkout. | Reglas 3 y 5 |
| **Servicios de Aplicación** | Orquestación de ingreso/salida, manejo de entidad inexistente (`KeyNotFoundException`) y traducción de colisiones de persistencia a `ConcurrencyConflictException`. | Reglas 1–6 |

---

## 9. Supuestos Realizados y Trade-offs

1. **Normalización y Longitud de Placas:** Se estandariza eliminando caracteres no alfanuméricos y exigiendo entre 5 y 8 caracteres, cubriendo formatos colombianos de automóviles (`ABC123`), motocicletas (`XYZ12A`) y placas especiales/diplomáticas.
2. **Unicidad de Vehículo Activo en Copropiedad:** Se asume que una misma placa no puede mantener dos asignaciones activas simultáneas dentro de la propiedad (un vehículo físico no puede ocupar dos celdas a la vez).
3. **Fuente de Verdad Temporal:** El servidor asigna `EntryTime` y `ExitTime` usando `IDateTimeProvider.UtcNow` para evitar manipulaciones o desfases de reloj en dispositivos cliente, aceptando opcionalmente un `exitTime` explícito en el checkout para auditoría y pruebas.
4. **Alcance de Autenticación:** Se asume que el operador de portería ya cuenta con sesión activa en DomoNow; la capa API está lista para incorporar esquemas `JWT Bearer` sin modificar el dominio ni los servicios de aplicación.

---

## 10. Aspectos a Mejorar con Mayor Tiempo

* **Sincronización Multi-Portería en Tiempo Real (SignalR):** Implementar `ParkingHub` para emitir notificaciones push vía WebSockets (`SpotStateChanged`) a todas las tabletas de portería conectadas ante cada ingreso o salida.
* **Pruebas de Integración de Concurrencia con Testcontainers:** Levantar un contenedor SQL Server real en pruebas de integración para disparar 20 solicitudes HTTP paralelas (`Task.WhenAll`) sobre la misma celda y verificar determinísticamente `1 x 201 Created` y `19 x 409 Conflict`.
* **Gestión de Tarifas y Tiempo de Cortesía:** Configurar reglas paramétricas por propiedad (ej. 2 horas gratuitas para visitantes) con cálculo automático de cobro por fracción y alertas visuales de sobreestadía.
* **Trazabilidad y Auditoría de Usuarios:** Persistir `CreatedByUserId`, `CheckedOutByUserId` y una tabla de auditoría para cambios administrativos de estado (`Available` $\leftrightarrow$ `OutOfService`).

---

## 11. Evolución de la Solución: Escalabilidad a 5.000 Propiedades

Para escalar de **1 propiedad con 30 celdas** a **5.000 propiedades horizontales** (~150.000+ celdas totales y cientos de miles de movimientos diarios), la arquitectura evolucionaría hacia un sistema **Multi-Tenant distribuido, desacoplado por eventos y con almacenamiento particionado**:

```mermaid
graph LR
    Client["Porterías & Apps Móviles<br/>(5.000 Propiedades)"] --> GW["API Gateway / WAF<br/>(Rate Limit + JWT TenantId)"]
    GW --> AKS["AKS (.NET 8 Pods)<br/>Autoescalado HPA / KEDA"]
    AKS <--> Redis[("Redis Cluster<br/>Caché Disponibilidad por Tenant")]
    AKS --> SQL[("Azure SQL / SQL Server<br/>RLS + Table Partitioning")]
    SQL -.->|Transactional Outbox| Bus["Azure Service Bus / Kafka"]
    Bus --> Workers["Consumers Asíncronos<br/>(Notificaciones, Facturación, BI)"]
    AKS -.-> OTel["OpenTelemetry<br/>Prometheus + Grafana / Azure Monitor"]
```

1. **Multi-Tenancy y Particionamiento de Base de Datos:**
   * Incorporar `PropertyId` (`TenantId`) como columna obligatoria en todas las entidades y redefinir el índice único filtrado como `(PropertyId, ParkingSpotId) WHERE [Status] = 'Active'`.
   * Implementar **Row-Level Security (RLS)** en SQL Server respaldado por *Global Query Filters* en EF Core (`HasQueryFilter(e => e.PropertyId == _tenantProvider.CurrentTenantId)`) para garantizar aislamiento lógico absoluto entre copropiedades.
   * **Table Partitioning:** Particionar la tabla `ParkingAssignments` por rango mensual sobre `EntryTime`, manteniendo los índices operativos activos compactos en memoria (*Buffer Pool*) mientras los históricos antiguos residen en filegroups de solo lectura.
2. **Estrategia de Caché Distribuido (Redis):**
   * Dado que las consultas de disponibilidad superan en >10:1 a las escrituras, cachear el estado de las celdas de cada propiedad (`domonow:tenant:{propertyId}:spots`) en **Redis** con TTL corto e invalidación inmediata tras cada `CheckIn`/`CheckOut`, absorbiendo >85% del tráfico de lectura.
3. **Arquitectura Orientada a Eventos (Transactional Outbox + CQRS):**
   * Mantener el flujo de portería (`CheckIn`/`CheckOut`) síncrono y liviano, registrando eventos (`VehicleCheckedIn`, `VehicleCheckedOut`) en una tabla `OutboxMessages` dentro de la misma transacción SQL.
   * Un worker publica dichos eventos hacia **Azure Service Bus** o **Kafka** para que microservicios satélites gestionen notificaciones push a residentes, liquidación de tarifas y proyecciones de lectura analítica sin impactar la latencia en portería.
4. **Infraestructura Cloud, Seguridad y Observabilidad:**
   * Desplegar contenedores *stateless* en **Azure Kubernetes Service (AKS)** con autoescalado horizontal (HPA/KEDA) detrás de un API Gateway con *Rate Limiting* por propiedad y protección WAF.
   * Instrumentar con **OpenTelemetry** (trazas distribuidas, métricas p95/p99 de transacciones y alertas sobre *deadlocks* o contención de índices) hacia **Prometheus/Grafana** o **Azure Monitor**.

---

## 12. Desafío Adicional – IA Aplicada: Predicción de Demanda

Para predecir los días y franjas horarias de mayor demanda de parqueaderos de visitantes a partir de millones de registros históricos en DomoNow:

```mermaid
flowchart LR
    Hist[("Histórico Assignments<br/>+ Reservas Zonas Comunes")] --> ETL["Feature Engineering<br/>(Lags, Cíclicas, Calendario)"]
    ETL --> Train["Entrenamiento LightGBM<br/>(Time-Series Split + Quantile p85)"]
    Train --> Reg["MLflow Model Registry"]
    Reg --> Batch["Batch Scoring Semanal<br/>(Predicción 7 días / 30 min)"]
    Batch --> Store[("ParkingDemandForecasts<br/>/ Redis")]
    Store --> DotNet[".NET 8 API<br/>GET /demand-forecast"]
    DotNet --> Ng["Angular Heatmap<br/>Administración"]
    Batch -.-> Drift["Monitor Nocturno Data/Model Drift<br/>(Reentrenamiento Automático)"]
```

### 1. Datos y Feature Engineering
* **Históricos Operativos:** `ParkingAssignments` (`PropertyId`, `EntryTime`, `ExitTime`, duración media de estancia, capacidad total instalada de visitantes).
* **Variables Temporales Cíclicas:** Día de la semana (transformación trigonométrica $\sin/\cos$ para continuidad domingo–lunes), bloques horarios de 30 minutos, quincenas, fines de mes, festivos oficiales y temporadas escolares.
* **Señales Contextuales de DomoNow:** Reservas aprobadas de zonas comunes (salón social, BBQ, auditorio) para esa fecha/franja, total de unidades habitacionales de la propiedad y variables climáticas (precipitación correlaciona con mayor ingreso vehicular).
* **Variables de Rezago (*Lag & Rolling Features*):** Ocupación registrada en la misma franja 7 y 14 días atrás (`lag_7d`, `lag_14d`) y promedio móvil de las últimas 4 semanas.

### 2. Algoritmo y Estrategia de Modelado
* **Enfoque:** Problema de **regresión supervisada sobre series temporales tabulares**, prediciendo tanto la ocupación esperada $\hat{y} \in [0, 1]$ como el percentil 85 de demanda por `(PropertyId, DayOfWeek, TimeSlot)`.
* **Modelo Seleccionado:** **LightGBM** (*Gradient Boosted Decision Trees*), ideal para millones de filas tabulares por su velocidad de entrenamiento, soporte nativo de variables categóricas de alta cardinalidad (`PropertyId`), baja huella de memoria en inferencia y explicabilidad mediante **valores SHAP** (permitiendo explicar al administrador: *"Alta demanda esperada el sábado 19:00 por 3 eventos activos en Salón Social"*).
* **Manejo de *Cold Start*:** Para copropiedades recién incorporadas a DomoNow sin histórico suficiente, emplear un modelo base entrenado por clústeres de propiedades similares (estrato, número de unidades, ciudad) durante los primeros 60 días.

### 3. Entrenamiento y Métricas de Efectividad
* **Validación Temporal:** *Time-Series Cross-Validation* (*Rolling Origin / Expanding Window*), entrenando estrictamente sobre ventanas pasadas y evaluando sobre semanas futuras para prevenir *data leakage*.
* **Métricas:** **MAE** (Error Absoluto Medio traducido directamente a número de parqueaderos) y **RMSE**, complementados con **Quantile Loss (Pinball Loss p85)** para penalizar asimétricamente la subestimación en horas pico (quedarse sin celdas disponibles genera congestión en portería, siendo más costoso que prever un margen de holgura).

### 4. Integración con .NET 8 y Angular
1. **Pipeline Batch:** Un proceso programado (Python + MLflow) genera semanalmente el pronóstico de ocupación para los próximos 7 días en intervalos de 30 minutos y lo persiste en SQL Server (`ParkingDemandForecasts`) / Redis.
2. **Backend .NET 8:** Expone el endpoint `GET /api/parking-spots/demand-forecast?days=7` devolviendo la matriz horaria y alertas de saturación (`ocupación proyectada > 85%`).
3. **Frontend Angular:** Renderiza un **Mapa de Calor (*Heatmap*) Semanal** en el módulo administrativo con códigos de color (verde/ámbar/rojo) y factores explicativos SHAP, ayudando a planificar refuerzos de personal en portería o habilitar celdas temporales de contingencia.

### 5. Despliegue a Producción y Detección de Degradación (MLOps)
* **Despliegue Desacoplado:** Versionado de experimentos y modelos en **MLflow**, ejecutando la inferencia batch en contenedores aislados para no introducir latencia ni dependencias de Python en el *critical path* transaccional de .NET 8.
* **Detección de Drift y Reentrenamiento:** Un job nocturno compara la ocupación real consolidada del día contra las predicciones emitidas. Se monitoriza tanto **Data Drift** (cambios en patrones de llegada por entrega de nuevas torres o reformas) como **Model Drift** (MAE móvil de 7 días); si el error supera el umbral definido (`> 15%`) durante 3 días consecutivos, se dispara automáticamente el pipeline de reentrenamiento.
