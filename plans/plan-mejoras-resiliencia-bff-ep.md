# Plan: Mejoras de Resiliencia BFF — EP

## Objetivo

Aplicar tres mejoras de resiliencia a la arquitectura BFF del proyecto EP, en orden prioritario, antes de crear políticas de desarrollo inmutables.

---

## Arquitectura Actual

- **23 API clients** en `EPC/Services/`
- Todos usan `EpServiciosTriggerClient` como base con `GetAsync`, `SendAsync`
- Timeout fijo en 45s, sin retry, sin circuit breakers
- DTOs internos definidos localmente en cada cliente (ej: `CarteraClienteApiDto`)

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

## Verificación por Semana

| Semana | Criterio de aceptación |
|--------|----------------------|
| Semana 1 | Build limpio + retry visible en logs al simular fallo de red |
| Semana 2 | Script ejecuta en post-build + `.dto-versions.json` se actualiza |
| Semana 3 | Circuit breaker abre después de 5 fallos + se recupera |

---

## Dependencias

```
Semana 1 (Retry) → Semana 2 (DTO Versioning) → Semana 3 (Circuit Breakers)
     (base)              (documentación)              (resiliencia)
```

---

## Ubicación

- Repo: `github.com/marlito22/workep`
- Proyecto EP: `C:\EPTechnologies\EP`
- Workep local: `C:\Users\Aethron\.mavis\workep\`