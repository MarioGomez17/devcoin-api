# DevCoin API (`devcoin-api`)

**DevCoin** es una plataforma diseñada para transformar la dinámica del aula de clases en una microeconomía interna. En lugar de enfocarse únicamente en penalizar el error, el sistema **premia el esfuerzo, la participación y el conocimiento** mediante una moneda virtual llamada **DevCoin (DVC)**, donde el docente actúa como el **Banco Central** del curso.

Este repositorio contiene el Backend (API RESTful y servicios en tiempo real) de la plataforma.

---

## Tabla de Contenidos
1. [Stack Tecnológico y Arquitectura](#stack-tecnológico-y-arquitectura)
2. [Principios Económicos del Proyecto](#principios-económicos-del-proyecto)
3. [Reglas de la Economía (Consolidadas y Corregidas)](#reglas-de-la-economía-consolidadas-y-corregidas)
4. [Reglas del Sistema y Negocio](#reglas-del-sistema-y-negocio)
5. [Libro Contable de Partida Doble (Double-Entry Ledger)](#libro-contable-de-partida-doble-double-entry-ledger)
6. [Máquina de Estados de las Subastas](#máquina-de-estados-de-las-subastas)
7. [Modelo de Datos y Entidades Principales](#modelo-de-datos-y-entidades-principales)
8. [Estructura de la Solución](#estructura-de-la-solución)
9. [Roadmap de Desarrollo](#roadmap-de-desarrollo)

---

## Stack Tecnológico y Arquitectura

* **Backend:** C# con .NET (Clean Architecture)
* **Base de Datos:** PostgreSQL (convención `snake_case` vía `EFCore.NamingConventions`)
* **Tiempo Real:** SignalR (para subastas anónimas en vivo)
* **Patrones clave:** CQRS / MediatR, Double-Entry Ledger (inmutable), IDs fuertemente tipados, Result Pattern.
* **Ecosistema:**
  * `devcoin-api` *(Este repositorio)*
  * `devcoin-web` *(Frontend en Angular — en repositorio separado)*
  * `devcoin-mobile` *(Futuro cliente en React Native)*

---

## Principios Económicos del Proyecto

Para garantizar que la economía del aula sea sana, auditable y no colapse por inflación o deflación, el sistema aplica los siguientes conceptos:

* **Base monetaria controlada:** El presupuesto del curso/corte se calcula como `PRESUPUESTO_BASE_POR_ESTUDIANTE * N`.
* **Reserva / Encaje (Reserve Requirement):** Porcentaje del presupuesto separado automáticamente por el sistema para cubrir bonos de esfuerzo grupal o contingencias sin romper el presupuesto de actividades.
* **Fuentes (Faucets) vs. Sumideros (Sinks):** Las entradas de dinero (pagos por actividades) se equilibran con salidas reales (compras en tienda, subastas adjudicadas y expiración/reinicio al cierre de corte).
* **Unidad mínima entera:** A nivel de base de datos y ledger, los montos se almacenan como enteros (`long`/`int` en unidades de `1 DVC`) para evitar errores de redondeo al dividir proyectos grupales. La UI y la capa de aplicación validan los pasos sugeridos (100 en 100 para pagos, 50 en 50 para pujas).

---

## Reglas de la Economía (Consolidadas y Corregidas)

1. **Población aproximada:** ~25 estudiantes por curso (parametrizable).
2. **Moneda:** **DevCoin (DVC)**.
3. **Escala operativa:**
   * Los pagos de actividades se realizan en múltiplos de **100 DVC** (unidad contable interna de `1 DVC` entero).
   * Las pujas en subastas se realizan con incrementos mínimos de **50 DVC**.
4. **Actividades remunerables:**
   * Puntualidad
   * Tareas
   * Participación en clase
   * Salir al tablero *(Mayor peso)*
   * Exposiciones *(Mayor peso)*
   * Avances de proyecto *(Mayor peso)*
5. **Actividades de mayor peso (`HighWeight`):** Salir al tablero, Exposiciones y Avances de proyecto.
6. **Catálogo separado (`StoreItem` vs. `AuctionItem`):**
   * **Ítems de Subasta (`AuctionItem`):** *(El docente define la cantidad disponible y el precio inicial)*
     * 1 punto entero de 5.0
     * Hacer el parcial en equipo
     * Eliminación de una pregunta en el parcial
     * 0.5 puntos sobre la nota final *(Solo disponible si la economía está en modo Largo Plazo / Anual)*
   * **Ítems de Venta Directa / Tienda (`StoreItem`):** *(El docente define el precio y el stock)*
     * Derecho a hacer una pregunta en el parcial
     * Tiempo extra en el parcial
     * Revisión de un punto del parcial
7. **Regla de elegibilidad (Ítem `1.0 / 5.0`):** Para poder pujar por el ítem de 1 punto entero de 5.0, el estudiante debe haber realizado al menos **1 actividad de mayor peso (`HighWeight`)** en el corte/periodo.
8. **Límite de compra/adjudicación:** Un estudiante solo puede ganar/obtener **1 unidad** del ítem `1.0 / 5.0` por corte.
9. **Duración de los cortes:** 4 semanas por defecto (ajustable por el docente).
10. **Ciclo de la economía:**
    * **`PerPeriod` (Por defecto):** La economía se reinicia a 0 y vuelve al presupuesto inicial al finalizar cada corte. El saldo remanente (de estudiantes, banco central y encaje) se transfiere a `ExpirationSink`.
    * **`LongTerm` (Largo plazo / Anual):** Los saldos se conservan durante todo el año lectivo y habilita la subasta especial de `0.5` sobre la nota final.
11. **Momento de compra vs. subasta:** Los ítems de tienda pueden comprarse en cualquier momento del corte si hay stock. Las subastas se ejecutan antes del parcial del corte.
12. **Actividades grupales y bonos:** Los avances de proyecto se pagan en grupo dividiendo el valor total entre los integrantes (reparto entero exacto), más un **bono de esfuerzo individual** financiado desde la cuenta de encaje (`Reserve`) para el estudiante más destacado.
13. **Anonimato en subastas:** Solo el docente puede ver la identidad de los postores. Los estudiantes solo ven el monto líder actual, tiempo restante y su propia elegibilidad.
14. **Bloqueo de fondos (`Escrow`) en subastas:** Aunque el docente no puede debitar unilateralmente al estudiante, al momento de realizar una puja el sistema bloquea temporalmente el saldo (`StudentAvailable` -> `StudentEscrow`) para garantizar liquidez real.
15. **Resolución de empates:** Si una subasta cierra empatada en el monto máximo, el ganador se decide en este orden:
    1. Estudiante con más actividades de mayor peso (`HighWeight`) realizadas.
    2. Competencia presencial (registrada manualmente por el docente).
    3. Mejor promedio del año anterior.

---

## Reglas del Sistema y Negocio

### Roles y Seguridad
* **3 Roles:** `Admin`, `Teacher` (Docente) y `Student` (Estudiante).
* **Multi-tenencia:** Un docente puede pertenecer a varios colegios; un estudiante puede estar inscrito en varias asignaturas. Toda consulta y comando valida contexto de institución y curso.
* **Registro de colegios:** Requiere **Departamento y Municipio** (catálogo geográfico de Colombia). Incluye flags institucionales (`AllowTeamExams`, `AllowScorePurchase`).
* **Autenticación:** Inicio de sesión con **número de identificación y contraseña**. Incluye JWT, refresh tokens y bloqueo por intentos fallidos.
* **Importación masiva por Excel:** Permite registrar estudiantes en lote. Su contraseña inicial es su número de identificación y el sistema exige cambiarla en el primer inicio de sesión (`MustChangePassword = true`).

### Gestión Académica y Financiera
* **Gestión de cursos y cortes:** El docente crea asignaturas, define cortes, agrega/elimina estudiantes (con búsqueda/filtros por nombre, apellido, grado, curso o identificación).
* **Actividades parametrizables:** El docente define un rango `[MinReward, MaxReward]` para cada actividad. Al pagar, la API valida estrictamente que el monto esté dentro de ese rango y que no exceda el saldo del `CentralBank`.
* **Principio de no-débito unilateral:** El docente **no puede quitar dinero** de la cuenta de un estudiante; solo paga actividades. Los débitos solo ocurren cuando el estudiante confirma una compra/puja, o por cierre automático de corte (`PerPeriod`).
* **Auditoría y Reportes:** Libro contable inmutable con trazabilidad completa (`CorrelationId`) y reportes en web y **exportables a PDF** para docente y estudiante (movimientos, saldos, actividades y presupuesto).

---

## Libro Contable de Partida Doble (Double-Entry Ledger)

Nunca se sobrescriben saldos históricos mediante `UPDATE` destructivo. Cada movimiento crea una `LedgerTransaction` inmutable con dos o más líneas (`LedgerEntry`) cuya suma siempre es **0**.

### Plan de Cuentas por Asignatura / Corte
| Cuenta (`AccountType`) | Propósito |
| :--- | :--- |
| `CentralBank` | Presupuesto inicial disponible para remunerar actividades. |
| `Reserve` | Fondo de encaje para bonos de esfuerzo grupal y contingencias. |
| `StudentAvailable` | Saldo libre del estudiante para compras y pujas (nunca negativo). |
| `StudentEscrow` | Saldo bloqueado temporalmente mientras participa en una subasta activa. |
| `RevenueSink` | Destino de los DVC gastados en tienda y subastas adjudicadas. |
| `ExpirationSink` | Destino de los DVC expirados al reiniciar un corte. |

### Asientos Principales
* **`PeriodOpening`:** Emisión inicial hacia `CentralBank` y `Reserve`.
* **`ActivityReward`:** Débito `CentralBank` / Crédito `StudentAvailable`.
* **`GroupProjectReward` + `EffortBonus`:** Reparto grupal desde `CentralBank` + bono opcional desde `Reserve`.
* **`StorePurchase`:** Débito `StudentAvailable` / Crédito `RevenueSink`.
* **`AuctionBidHold` / `AuctionBidRelease`:** Bloqueo incremental hacia `StudentEscrow` al pujar y liberación automática al ser superado.
* **`AuctionSettlement`:** Débito `StudentEscrow` del ganador / Crédito `RevenueSink`.
* **`PeriodReset`:** Liquidación de saldos remanentes hacia `ExpirationSink`.
* **`Adjustment`:** Reversos auditables (sin borrar asientos previos).

---

## Máquina de Estados de las Subastas

| Estado | Descripción | ¿Permite pujas? |
| :--- | :--- | :--- |
| `Draft` | Configurada por el docente, invisible para estudiantes. | No |
| `Scheduled` | Publicada con fecha/hora de inicio; elegibilidad visible. | No |
| `Open` | Activa recibiendo pujas anónimas en tiempo real (SignalR). | **Sí** |
| `Paused` | Pausada temporalmente sin liberar el `Escrow`. | No |
| `TieBreakPending` | Cerró con 2 o más estudiantes empatados en la puja máxima. | No |
| `Settled` | Ganador confirmado, `Escrow` liquidado y terceros liberados. | No |
| `Cancelled` | Cancelada; 100% del `Escrow` regresa a `StudentAvailable`. | No |
| `Unsold` | Cerró sin pujas válidas. | No |

* **Puja incremental:** Si un estudiante ya tiene bloqueado `X` en la misma subasta y puja `Y > X`, solo se bloquea la diferencia `Y - X`.
* **Anti-sniping:** Configurable por subasta (`AntiSnipingSeconds`) para extender el cierre si llegan pujas en los últimos segundos.

---

## Modelo de Datos y Entidades Principales

* **Identidad y Geografía:** `User`, `UserSession`, `Department`, `Municipality`, `School`, `SchoolMembership`.
* **Académico y Economía:** `Course`, `GradingPeriod`, `CourseEnrollment`, `ActivityDefinition`, `RewardAward`, `RewardRecipient`.
* **Ledger:** `LedgerAccount`, `LedgerTransaction`, `LedgerEntry`.
* **Tienda y Subastas:** `CatalogItem`, `StoreListing`, `StoreOrder`, `Auction`, `AuctionBid`.

---

## Estructura de la Solución

```text
DevCoin.sln
├── src/
│   ├── DevCoin.Domain          # Entidades, Value Objects, IDs tipados, Enums y Eventos de Dominio
│   ├── DevCoin.Application     # Casos de uso (CQRS/MediatR), validaciones y contratos (Interfaces)
│   ├── DevCoin.Infrastructure  # EF Core (PostgreSQL), Repositorios, Excel, PDF y SignalR
│   └── DevCoin.Api             # Endpoints REST, Auth JWT, Middleware y configuración DI
└── tests/
    ├── DevCoin.Domain.Tests
    └── DevCoin.Application.Tests
```

---

## Roadmap de Desarrollo

- [ ] **Fase 1:** Esqueleto de solución (`DevCoin.sln`), `Domain`, `DbContext` PostgreSQL y configuraciones EF Core.
- [ ] **Fase 2:** Autenticación JWT, roles, catálogo geográfico (Colombia), multi-tenencia (colegios/cursos/cortes) e importación Excel.
- [ ] **Fase 3:** Libro contable (`Ledger`), apertura de presupuesto/encaje, actividades con rangos y pagos individuales/grupales.
- [ ] **Fase 4:** Catálogo y tienda directa (`StoreListing` / `StoreOrder`) + reportes web/PDF.
- [ ] **Fase 5:** Subastas anónimas en tiempo real (SignalR), `Escrow` y flujo de desempates.