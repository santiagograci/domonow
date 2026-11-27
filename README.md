<div align="center">

# DomoNow – Control de Parqueaderos de Visitantes

**Módulo Empresarial de Gestión, Disponibilidad en Tiempo Real y Control de Concurrencia para Propiedades Horizontales**

![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square&logo=dotnet)
![C# 12](https://img.shields.io/badge/C%23-12.0-239120?style=flat-square&logo=csharp)
![EF Core 8](https://img.shields.io/badge/EF%20Core-8.0-512BD4?style=flat-square)
![SQL Server 2022](https://img.shields.io/badge/SQL%20Server-2022-CC2927?style=flat-square&logo=microsoftsqlserver)
![Angular](https://img.shields.io/badge/Angular-18%2B-DD0031?style=flat-square&logo=angular)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript)

</div>

---

## Tabla de Contenido

1. [Resumen Ejecutivo](#1-resumen-ejecutivo)
2. [Arquitectura y Decisiones de Diseño](#2-arquitectura-y-decisiones-de-diseño)
3. [Reglas de Negocio y Defensa de Concurrencia](#3-reglas-de-negocio-y-defensa-de-concurrencia)
4. [Contratos de la API REST](#4-contratos-de-la-api-rest)
5. [Guía de Configuración y Ejecución Local](#5-guía-de-configuración-y-ejecución-local)
6. [Estrategia de Pruebas Automatizadas](#6-estrategia-de-pruebas-automatizadas)
7. [Supuestos Realizados y Trade-offs](#7-supuestos-realizados-y-trade-offs)
8. [Aspectos a Mejorar con Mayor Tiempo](#8-aspectos-a-mejorar-con-mayor-tiempo)
9. [Evolución de la Solución: Escalabilidad a 5.000 Propiedades](#9-evolución-de-la-solución-escalabilidad-a-5000-propiedades)
10. [Desafío Adicional – IA Aplicada: Predicción de Demanda](#10-desafío-adicional--ia-aplicada-predicción-de-demanda)

---

## 1. Resumen Ejecutivo

**DomoNow – Control de Parqueaderos de Visitantes** resuelve la asignación operativa de celdas vehiculares en copropiedades residenciales, eliminando inconsistencias por doble asignación simultánea (*race conditions* en portería) y garantizando trazabilidad completa del ciclo de vida de cada visita (`Ingreso -> Estancia Activa -> Salida`).

La solución prioriza **solidez transaccional, modelado rico de dominio y claridad arquitectónica** sobre la sobreingeniería, estableciendo una base extensible preparada para crecer hacia cientos de módulos dentro del ecosistema DomoNow.

---

## 2. Arquitectura y Decisiones de Diseño

### Backend: Clean Architecture Pragmática (.NET 8)

Se adoptó una arquitectura en **4 capas con inversión de dependencias estricta**, evitando deliberadamente librerías de indirección innecesaria (como *MediatR* o *AutoMapper*) donde el flujo directo entre servicios de aplicación y dominio resulta más explícito, depurable y performante:

```mermaid
graph TD
    subgraph Presentation["DomoNow.Parking.Api"]
        Controllers["REST Controllers"]
        ExHandler["GlobalExceptionHandler (RFC 7807)"]
    end

    subgraph Application["DomoNow.Parking.Application"]
        Services["Use Case Services"]
        DTOs["Immutable Records / DTOs"]
        Ports["Interfaces (IParkingDbContext, IDateTimeProvider)"]
    end

    subgraph Domain["DomoNow.Parking.Domain"]
        Entities["Rich Entities (ParkingSpot, ParkingAssignment)"]
        VO["Value Objects (LicensePlate)"]
        DomEx["Domain & Concurrency Exceptions"]
    end

    subgraph Infrastructure["DomoNow.Parking.Infrastructure"]
        EFCore["ParkingDbContext + Fluent API"]
        Seeder["DbInitializer (30 Celdas)"]
        SQL[(SQL Server 2022)]
    end

    Controllers --> Services
    Services --> Entities
    Services --> VO
    Services --> Ports
    EFCore -.->|Implements| Ports
    EFCore --> SQL
    ExHandler -.->|Maps| DomEx
