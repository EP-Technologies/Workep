# Plan: Mejoras de Resiliencia BFF — EP

## Objetivo

Aplicar mejoras de resiliencia y refactorización a la arquitectura BFF del proyecto EP, en orden prioritario, antes de crear políticas de desarrollo inmutables.

---

## Arquitectura Actual

- **23 API clients** en `EPC/Services/`
- **1 archivo gigante**: `EpServiciosTriggerClient.cs` (775 líneas) que mezcla todos los dominios
- Timeout fijo en 45s, sin retry, sin circuit breakers
- DTOs internos definidos localmente en cada cliente

```
EPC (WPF) ──► EpServiciosTriggerClient ──► EP.Servicios (API) ──► MySQL
              (HttpClient, no retry)       (Backend DDD)
```

---

## Orden de Implementación

### SEMANA 1 — Retry Logic
**Prioridad: ALTA** — Impacto inmediato, baja complejidad

#### Problema
Sin retry logic, cualquier fallo de red temporal (timeout, 503, conexión perdida) mata la operación del usuario sin intentar recuperarse.

#### Solución
Crear `ResilientHttpClient.cs` que envuelva HttpClient con políticas Polly:
- Retry: 3 intentos
- Backoff exponencial: 2^n segundos (2s, 4s, 8s)
- Solo reintentar en fallos transitorios (timeout, 5xx, network error)

#### Pasos
1. Crear `EPC/Services/ResilientHttpClient.cs` (nuevo archivo)
2. Definir políticas Polly de retry
3. Reemplazar creación de HttpClient en `EpServiciosTriggerClient`
4. Migrar cada API client a usar el wrapper
5. Build + verificar `dotnet build EPC/EPC.sln`

#### Complejidad: Media
#### Tiempo: 2-3 días

#### Decisión pendiente
> ¿Los API clients existentes (`CarteraApiClient.cs`, etc.) usan su propia implementación de HttpClient o delegan todo a `EpServiciosTriggerClient`?

**Respuesta requerida antes de ejecutar.**

---

### SEMANA 2 — DTO Versioning (Automático)
**Prioridad: MEDIA** — Documentación + convención, no código complejo

#### Problema
Cuando se modifica o agrega un DTO en `EP.DTOs/`, no hay registro de qué cambió ni cuándo. Sin versionado, los clientes pueden recibir estructuras inesperadas.

#### Solución
Script automatizado que:
- Calcule hash SHA256 de cada `.cs` en `EP.DTOs/`
- Guarde último hash conocido en `.dto-versions.json`
- Si hash cambió → registre timestamp + versión (v1, v2...) en el JSON
- Se ejecute en post-build de `EP.DTOs.csproj`

#### Pasos
1. Crear `EP.DTOs/version-tracker.ps1`
2. Integrar en post-build de `EP.DTOs.csproj`
3. Documentar convención:
   - `CarteraClienteDto.cs` → versión actual (vN implícita)
   - Cuando cambia significativamente → versionar explícitamente si es breaking change

#### Complejidad: Baja
#### Tiempo: 1-2 días

---

### SEMANA 3 — Circuit Breakers
**Prioridad: MEDIA** — Se implementa después de tener retry funcionando

#### Problema
Si un dominio de EP.Servicios falla repetidamente (ej: inventario caído), las llamadas siguen intentando y degradan la experiencia del usuario.

#### Solución
Extender `ResilientHttpClient.cs` con Circuit Breaker por dominio:
- Umbrales: 5 fallos en 30s → abrir circuito
- Duración abierta: 60s
- Circuitos separados por dominio:
  - `circuit-breaker-inventario`
  - `circuit-breaker-cartera`
  - `circuit-breaker-ventas`
  - etc.

#### Pasos
1. Agregar política Circuit Breaker a `ResilientHttpClient.cs`
2. Definir umbrales y duración
3. Aplicar por dominio (no global)
4. Log de eventos: circuit open/close
5. Tests con fallos simulados

#### Complejidad: Media-Alta
#### Tiempo: 3-5 días

---

### SEMANA 4 — Refactorización EpServiciosTriggerClient
**Prioridad: ALTA** — Eliminar deuda técnica y normalizar arquitectura

#### Problema
`EpServiciosTriggerClient.cs` tiene 775 líneas mezclando métodos de todos los dominios (Inventario, Ventas, Compras, Cartera). Viola el principio de responsabilidad única y dificulta mantenimiento.

#### Solución
Migrar cada método a su API client especializado correspondiente:

| Método en EpServiciosTriggerClient | Migrar a |
|-----------------------------------|----------|
| InitializeProductInventoryAsync | InventarioApiClient |
| RegisterInventoryMovementAsync | InventarioApiClient |
| EmitInvoiceAsync | VentasFacturacionApiClient |
| GetCompraAsync | ComprasApiClient |
| GetPagoAsync | CarteraApiClient |
| ... (todos los métodos) | API client del dominio correspondiente |

#### Regla de Clases Grandes (>150 líneas)
Cuando una clase exceda el límite de 150 líneas de código:
1. Si va a seguir ingresando código → convertir a `partial class`
2. Crear carpeta con el nombre de la clase
3. Meter todos los archivos parciales en esa carpeta

Ejemplo de estructura:
```
EPC/Services/
└── EpServiciosTriggerClient/
    ├── EpServiciosTriggerClient.cs
    ├── EpServiciosTriggerClient.Inventario.cs
    ├── EpServiciosTriggerClient.Ventas.cs
    └── EpServiciosTriggerClient.Compras.cs
```

#### Pasos
1. Mapear todos los métodos de `EpServiciosTriggerClient` por dominio
2. Verificar que cada API client destino exista y tenga los métodos equivalentes
3. Migrar métodos uno a uno:
   - Copiar método a API client destino
   - Actualizar todos los llamadores (ViewModels, otros services)
   - Eliminar método de `EpServiciosTriggerClient`
4. Eliminar `EpServiciosTriggerClient.cs` cuando esté vacío
5. Build + verificar `dotnet build EPC/EPC.sln`

#### Complejidad: Alta
#### Tiempo: 4-5 días

#### Archivos objetivo
- `EPC/Services/EpServiciosTriggerClient.cs` → migrar a...
- `EPC/Services/CarteraApiClient.cs`
- `EPC/Services/InventarioApiClient.cs`
- `EPC/Services/VentasFacturacionApiClient.cs`
- `EPC/Services/ComprasApiClient.cs`
- (y otros API clients que correspondan)

---

## Verificación por Semana

| Semana | Criterio de aceptación |
|--------|----------------------|
| Semana 1 | Build limpio + retry visible en logs al simular fallo de red |
| Semana 2 | Script ejecuta en post-build + `.dto-versions.json` se actualiza |
| Semana 3 | Circuit breaker abre después de 5 fallos + se recupera |
| Semana 4 | EpServiciosTriggerClient.cs eliminado + todos los métodos en API clients |

---

## Dependencias

```
Semana 1 (Retry) → Semana 2 (DTO Versioning) → Semana 3 (Circuit Breakers) → Semana 4 (Refactor)
     (base)              (documentación)              (resiliencia)           (limpieza)
```

---

## Reglas Inmutables (Principios de Desarrollo EP)

### Regla de Tamaño de Clase
**Límite: 150 líneas por clase**

Cuando una clase exceda 150 líneas y va a seguir recibiendo código:
1. Convertir a `partial class`
2. Crear carpeta con el nombre de la clase
3. Organizar métodos en archivos parciales por responsabilidad
4. Documentar en el nombre del archivo qué contiene

### Regla de Responsabilidad Única
**Una clase = una responsabilidad**

- No mezclar métodos de dominios distintos en la misma clase
- Si una clase hace más de una cosa, dividirla
- Los API clients deben ser específicos por dominio

### Regla de Eliminación de Legacy
**Cuando hay alternativa moderna, migrar y eliminar lo viejo**

- `EpServiciosTriggerClient` → API clients por dominio
- No mantener código duplicado o alternativas redundantes

---

## Ubicación

- Repo: `github.com/EP-Technologies/Workep`
- Proyecto EP: `C:\EPTechnologies\EP`
- Workep local: `C:\Users\Aethron\.mavis\workep\`

---

*Última actualización: 2026-06-02*
*Agregado: Semana 4 - Refactorización EpServiciosTriggerClient + Regla de clases parciales*