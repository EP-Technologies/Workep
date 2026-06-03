# Principios de Desarrollo EP — BOSQUEJO V1

> ⚠️ **Estado:** En revisión — pendientes correcciones del equipo

---

## 1. Arquitectura BFF

### 1.1 Estructura General

```
EPC (WPF) ──► API Clients ──► EP.Servicios (API) ──► MySQL
               (HTTP)           (Backend DDD)
```

### 1.2 Reglas

- [ ] EPC **NUNCA** accede a la base de datos directamente
- [ ] Todo acceso a datos va por API clients (`EPC/Services/*ApiClient.cs`)
- [ ] Los DTOs (`EP.DTOs/`) son el contrato entre cliente y servidor
- [ ] La lógica de negocio vive en `Domains/` de EP.Servicios, no en los controllers
- [ ] Un BFF por grupo de clientes similares (EP.Servicios es el BFF unificado para EPC + EP.RESTAURANTE)

### 1.3 Responsabilidades por Capa

| Capa | Responsabilidad |
|------|-----------------|
| EPC (ViewModels) | Lógica de presentación, consume API clients |
| EPC (Services) | API clients que consumen EP.Servicios |
| EP.Servicios (Controllers) | Endpoints HTTP, validación de requests |
| EP.Servicios (Domains) | Lógica de negocio, reglas del dominio |
| EP.Servicios (Infrastructure) | Persistencia, auth, config |

---

## 2. DTOs — Versionado con Atributos

### 2.1 Estructura de DTOs

```
EP.DTOs/
├── Cartera/
│   └── CarteraClienteDto.cs
├── Inventario/
│   └── InventarioDto.cs
└── ...
```

### 2.2 Reglas de Versionado

- [ ] **Atributo obligatorio** en cada DTO para versionado:
  ```csharp
  [DtoVersion(1)]
  public class CarteraClienteDto
  {
      public string Nombre { get; set; }
  }
  ```
- [ ] Cuando se agrega/modifica un campo significativo, incrementar la versión:
  ```csharp
  [DtoVersion(2)]  // Si agregaste un campo nuevo o cambiaste estructura
  public class CarteraClienteDto
  ```
- [ ] **Un DTO publicado es inmutable** — no modificar campos de una versión, crear nueva
- [ ] No devolver modelos de ORM o entidades de DB directamente
- [ ] Cada dominio tiene sus DTOs organizados por carpeta

### 2.3 Versioning Policy

| Cambio | Acción |
|--------|--------|
| Campo nuevo (compatible) | Incrementar versión `[DtoVersion(N+1)]` |
| Campo eliminado | Nueva versión, deprecated la anterior |
| Cambio de tipo en campo | Nueva versión |
| Fix de nombre de campo | Patch en misma versión |

### 2.4 Atributo de Definición (ejemplo)

```csharp
[AttributeUsage(AttributeTargets.Class, Inherited = false, AllowMultiple = false)]
public sealed class DtoVersionAttribute : Attribute
{
    public int Version { get; }

    public DtoVersionAttribute(int version)
    {
        if (version < 1)
            throw new ArgumentOutOfRangeException(nameof(version));
        Version = version;
    }
}
```

---

## 3. API Clients (EPC)

### 3.1 Reglas

- [x] Cada dominio tiene su API client (`CarteraApiClient`, `InventarioApiClient`, etc.)
- [x] Timeout estándar: 45 segundos
- [x] Patrón de métodos consistente: `GetAsync`, `PostAsync`, `SendAsync`
- [x] Consumir DTOs de contrato directamente desde `EP.DTOs/`

### 3.2 Estructura de un API Client

```csharp
public sealed class CarteraApiClient
{
    private static readonly TimeSpan Timeout = TimeSpan.FromSeconds(45);

    public async Task<IReadOnlyCollection<CarteraCliente>> GetCarteraPendienteAsync(
        CancellationToken cancellationToken = default)
    {
        var items = await GetAsync<List<CarteraClienteDto>>(
            "cartera/clientes/pendiente",
            cancellationToken) ?? [];
        return items.Select(MapCarteraCliente).ToList();
    }

    private static CarteraCliente MapCarteraCliente(CarteraClienteDto dto) => ...
}
```

### 3.3 Simplificación de DTOs

**Regla:** Los DTOs de contrato van en `EP.DTOs/` y son versionados con `[DtoVersion]`. Los API clients consumen directamente los DTOs de contrato sin crear clases internas adicionales.

- [x] Consumir DTOs de contrato directamente desde `EP.DTOs/`
- [x] No crear DTOs internos innecesarios en los API clients
- [x] Si se necesita transformación, usar métodos de extensión o mapeo directo
- [ ] Si el API del servidor no coincide con ningún DTO existente, crear uno nuevo en `EP.DTOs/`

### 3.4 Nombres de API Clients

| Dominio | Nombre del Client |
|---------|-------------------|
| Cartera | `CarteraApiClient` |
| Inventario | `InventarioApiClient` |
| Ventas | `VentasFacturacionApiClient` |
| Compras | `ComprasApiClient` |
| Plataforma | `PlataformaAdministracionApiClient` |

---

## 4. Proyectos y Rutas

### 4.1 Estructura de Repos

```
C:\EPTechnologies\EP              ← Proyecto principal (EPC)
C:\Users\Aethron\.mavis\workep\   ← Plans y docs compartidos
```

### 4.2 Flujo de Trabajo con Git

- [x] Cada colaborador trabaja en su propia rama
- [x] **NO** modificar `master` directamente
- [x] `master` solo se toca cuando el código esté:
  - Revisado
  - Validado
  - Aprobado con ✓ de calidad
- [x] Antes de implementar, leer `AGENTS.md` del proyecto
- [x] Verificar rama actual antes de hacer cambios: `git branch --show-current`

### 4.3 Estructura de Ramas

```
master                              ← Solo para código aprobado y validado
└── <colaborador>/<feature-01>     ← Rama personal por feature
    └── <colaborador>/<feature-02> ← Otra feature del mismo colaborador
```

### 4.4 Naming de Ramas

```
<colaborador>/<descripcion-corta>
Ejemplos:
logorep-jorge117/main-mdi-shell
logorep-jorge117/inventario-fix
marlon/cartera-migration
```

### 4.5 Reglas de Merge a master

1. Crear PR o solicitar merge
2. Revisión de código obligatoria
3. Build pasa sin errores
4. Tests pasan (si aplica)
5. Aprobación con ✓ de calidad
6. Solo entonces hacer merge a master

### 4.6 Ramas Apiladas (descontinuado)

> ⚠️ El sistema de ramas apiladas heredado de UI EPC ya no es recomendado.
> Usar ramas por colaborador directamente desde `master`.

```
master                              ← Punto de partida único
└── logorep-jorge117/feature-01
└── marlon/feature-02
```

---

## 5. Commits y Mensajes

### 5.1 Reglas

- [ ] Formato: `tipo(dominio): descripción`
- [ ] Tipos permitidos: `feat`, `fix`, `chore`, `refactor`, `docs`, `test`

### 5.2 Ejemplos

```
feat(Cartera): agregar metodo para obtener saldo pendiente
fix(Inventario): corregir timeout en conteo de inventario
chore(DTOs): actualizar version de CarteraClienteDto a v2
refactor(DIAN): separar validacion de envio
```

---

## 6. Manejo de Errores y Logging

### 6.1 Reglas de Error

- [ ] Fallos transitorios (timeout, 5xx): reintentar hasta 3 veces con backoff exponencial
- [ ] Fallos de autenticación (401): no reintentar, reportar error
- [ ] Fallos de validación (400): no reintentar, mostrar mensaje al usuario
- [ ] Circuit breaker: si un dominio falla 5 veces en 30s, abrir circuito por 60s

### 6.2 Estados de Error

| Tipo | Respuesta |
|------|-----------|
| Timeout | Retry 3 veces |
| 401 Unauthorized | Reportar, no reintentar |
| 400 Bad Request | Mostrar mensaje de validación |
| 500 Server Error | Retry 3 veces |
| 503 Service Unavailable | Retry con backoff largo |

### 6.3 Logging y Auditoría

**Regla:** Todo error debe guardarse en un archivo `.log` diario para auditoría detallada.

- [x] Cada día genera un archivo de log separado: `error-YYYY-MM-DD.log`
- [x] Ubicación de logs: `C:\EPTechnologies\logs\` o configurable por ambiente
- [x] Formato del log:
  ```
  [YYYY-MM-DD HH:mm:ss] [NIVEL] [DOMINIO] [METODO] Mensaje | Exception | StackTrace
  ```
- [x] Información a registrar en cada error:
  - Timestamp exacto
  - Nivel del error (ERROR, WARNING, INFO)
  - Dominio afectado (Cartera, Inventario, Ventas, etc.)
  - Método que falló
  - Mensaje descriptivo del error
  - Exception completa (si existe)
  - Stack trace
  - Identificador de usuario (si aplica)
  - Id de documento o entidad involucrada (si aplica)
- [x] Los logs no deben contener:
  - Contraseñas
  - Tokens de API
  - Datos sensibles del usuario
- [ ] Implementar rotación de logs (máximo 30 días retention)
- [ ] Los logs son de solo lectura — nadie debe editarlos manualmente

### 6.4 Ejemplo de Log

```log
[2026-06-02 14:30:15] [ERROR] [Cartera] [CrearPagoAsync] Error al procesar pago | HttpRequestException: Connection timeout | at System.Net.Http.HttpClient...
[2026-06-02 14:30:18] [ERROR] [Cartera] [CrearPagoAsync] Retry 1/3 fallido | ...
[2026-06-02 14:30:22] [ERROR] [Cartera] [CrearPagoAsync] Retry 2/3 fallido | ...
[2026-06-02 14:30:28] [ERROR] [Cartera] [CrearPagoAsync] Fallo definitivo despues de 3 intentos | ...
```

---

## 7. Seguridad

### 7.1 Reglas

- [ ] **NUNCA** hardcodear credenciales, API keys o certificados en el código
- [ ] Secrets van en variables de entorno o archivos de configuración externos
- [ ] No commitear archivos `.env`, `appsettings*.json` con datos sensibles
- [ ] DIAN certificates: solo vía variables de entorno en runtime

---

## 8. Testing (Pendiente de detalle)

### 8.1 Reglas

- [ ] Cada dominio en EP.Servicios tiene tests unitarios
- [ ] Build debe pasar antes de hacer merge
- [ ] Commands: `dotnet build`, `dotnet test`

---

## 9. Mejoras Pendientes (workep/plans/)

| Mejora | Prioridad | Estado |
|--------|-----------|--------|
| Retry Logic | Alta | Pendiente (Semana 1) |
| DTO Versioning | Media | Pendiente (Semana 2) |
| Circuit Breakers | Media | Pendiente (Semana 3) |
| Refactor EpServiciosTriggerClient | Alta | Pendiente (Semana 4) |

---

## 10. Testing — Reglas de Cobertura

### 10.1 Cobertura Mínima

- [ ] Coverage mínimo por dominio: **70%**
- [ ] Coverage mínimo para código nuevo: **80%**
- [ ] Archivos con coverage < 50% deben tener justificación documentada

### 10.2 Tipos de Tests

| Tipo | Alcance | Obligatorio |
|------|---------|-------------|
| Unit Tests | Métodos y clases aisladas | ✓ Sí |
| Integration Tests | Controllers y endpoints | ✓ Sí |
| Smoke Tests | Funcionalidad crítica (facturación, DIAN) | ✓ Sí |

### 10.3 Reglas por Dominio

- [ ] Cada dominio en `EP.Servicios/Domains/<Dominio>/Services/` tiene tests unitarios
- [ ] Cada endpoint en `Controllers/` tiene test de integración
- [ ] Tests de smoke para: facturación, cartera, DIAN (críticos para el negocio)

### 10.4 Comandos

```bash
# Run all tests
dotnet test

# Run with coverage
dotnet test --collect:"XPlat Code Coverage"

# Run specific domain
dotnet test --filter "FullyQualifiedName~Cartera"
```

### 10.5 Definición de "Test Pasó"

- Todos los asserts pasan
- No hay errores de compilación
- No hay warnings de análisis estático
- Coverage cumple el mínimo requerido

---

## 11. Convenciones de Código

### 11.1 Naming de Archivos

- [x] Clases y enums: **PascalCase** → `CarteraApiClient.cs`, `DtoVersionAttribute.cs`
- [x] Interfaces: **PascalCase** con prefijo `I` → `IContrato.cs`
- [x] Tests: mismo nombre que la clase probada + sufijo `Tests` → `CarteraApiClientTests.cs`
- [ ] Métodos de extensión: sufijo `Extensions` → `CarteraDtoExtensions.cs`
- [ ] Clases parciales: nombre base + descripción → `EpServiciosTriggerClient.Inventario.cs`

### 11.2 Estructura de Clases

```
Orden recomendado dentro de una clase:
1. Campos privados (private)
2. Properties públicas
3. Constructores
4. Métodos públicos
5. Métodos privados
```

### 11.3 Límites

- [ ] Líneas por clase: **máximo 150** (usar partial class si excede)
- [ ] Líneas por método: **máximo 50** (dividir si excede)
- [ ] Parámetros por método: **máximo 5** (usar objeto si excede)

### 11.4 Usings

- [x] Usings ordenados alfabéticamente
- [x] Usings de `System` primero
- [x] Usings de proyecto al final
- [ ] Group by: System, Third-party, Project

### 11.5 Nombres de Métodos

- [x] Verbos para métodos que hacen algo: `GetCarteraAsync`, `CrearPagoAsync`
- [x] Sustantivos para propiedades: `EsVigente`, `TieneSaldo`
- [x] Prefijos claros: `Get`, `Set`, `Create`, `Update`, `Delete`, `Calculate`

### 11.6 Comentarios

- [ ] Solo comentar **por qué**, no **qué** — el código debe ser auto-explicativo
- [x] XML doc para métodos públicos de API: `/// <summary>...</summary>`
- [ ] TODO con tag y responsable: `// TODO(logorep): revisar este método`

---

## 12. Política de Deprecación de DTOs

### 12.1 Cuándo Deprecar un DTO

- [ ] Cuando existe una versión nueva que lo reemplaza
- [ ] Cuando el campo ya no es usado por ningún cliente después de 2 releases

### 12.2 Proceso de Deprecación

1. **Marcar** el DTO con `[Obsolete]` attribute
2. **Documentar** en comments que versión lo reemplaza
3. **Notificar** al equipo (slack/email) que el DTO está deprecated
4. **Mantener** el DTO por al menos 2 releases antes de eliminar
5. **Eliminar** el DTO en la siguiente release mayor

### 12.3 Ejemplo

```csharp
[Obsolete("Usar CarteraClienteDtoV2 a partir de la version 3.0")]
[DtoVersion(1)]
public class CarteraClienteDto
{
    [Obsolete("Usar NuevoCampo en V2")]
    public string CampoAntiguo { get; set; }
}
```

### 12.4 Atributo de Deprecación

```csharp
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Property)]
public sealed class DtoDeprecatedAttribute : Attribute
{
    public string Version { get; }
    public string Replacement { get; }
    public DateTime SunsetDate { get; }

    public DtoDeprecatedAttribute(string version, string replacement, string sunsetDate)
    {
        Version = version;
        Replacement = replacement;
        SunsetDate = DateTime.Parse(sunsetDate);
    }
}
```

### 12.5 Reglas de Retención

- [ ] DTO deprecated: mantener mínimo 2 releases
- [ ] Release mayor: permite eliminar DTOs deprecated de releases anteriores
- [ ] Nunca eliminar DTOs que están en uso activo por EPC o EP.RESTAURANTE

---

## 13. Flujo de Approval para AGENTS.md

### 13.1 Quién Puede Modificar

| Rol | Puede modificar | Puede aprobar |
|-----|----------------|---------------|
| Owner del repo | ✓ Sí | ✓ Sí |
| Collaborator | ✓ Sí | Con review |
| Agente (Mavis) | ✓ Sí | Con approval del usuario |

### 13.2 Proceso de Cambio

1. **Crear rama** desde `master` con el cambio propuesto
2. **Documentar** qué se cambió y por qué
3. **Solicitar review** — al menos 1 aprobador
4. **Validar** que las reglas son consistentes con el documento de principios
5. **Aprobar** con ✓ de calidad
6. **Merge** a master
7. **Notificar** al equipo del cambio

### 13.3 Reglas de Approval

- [ ] Cambios en secciones core (Arquitectura BFF, DTOs, API Clients): requieren 2 aprobadors
- [ ] Cambios en secciones secundarias (commits, naming): 1 aprobador
- [ ] Cambios menores (ortografía, formato): merge directo
- [ ] Cambios urgentes: approved por 1 owner, documentar después

### 13.4 Versionado de Principios

- [ ] Cada cambio mayor incrementa la versión del documento: `v1.0` → `v1.1`
- [ ] Cambios menores no alteran versión: solo update fecha
- [ ] Changelog al final del documento registra cambios

### 13.5 Propagación a Agentes

Una vez aprobado el cambio en `workep`:
- El archivo se sincroniza con los `AGENTS.md` de cada agente
- El agente recibe notificación del cambio
- El agente actualiza su comportamiento según las nuevas reglas

---

## Pendientes por Definir

- [x] Testing — reglas de cobertura mínimas ✓ (definido en sección 10)
- [x] Convenciones de código — naming de archivos y clases ✓ (definido en sección 11)
- [x] Política de deprecación de DTOs ✓ (definido en sección 12)
- [x] Flujo de approval para cambios en AGENTS.md ✓ (definido en sección 13)

---

*Última actualización: 2026-06-02*
*Correcciones aplicadas:*
*- Simplificación de DTOs — API clients consumen directamente EP.DTOs/*
*- Ramas por colaborador, master solo con validación*
*- Logging y auditoría con .log diario*
*- Secciones 10-13: Testing, Convenciones, Deprecación, Approval*