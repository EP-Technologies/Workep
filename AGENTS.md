# AGENTS.md — EP Technologies

## Identidad del Proyecto

**EP Technologies** opera bajo un **modelo de programación BFF (Backend-for-Frontend) con arquitectura DDD (Domain-Driven Design)**. Este modelo se compone de tres capas fundamentales: la **capa de cliente** que incluye aplicaciones de escritorio (EPC en WPF/.NET) y aplicaciones web (EP.RESTAURANTE en Next.js), la **capa de servicio** que funciona como BFF unificado exponiendo un API REST con endpoints organizados por dominio funcional, y la **capa de datos** que implementa persistencia de negocio siguiendo patrones DDD donde cada dominio encapsula su propia lógica, contratos y modelos de datos. La comunicación entre capas se realiza mediante **DTOs versionados** (`EP.DTOs/`) que actúan como contrato estable entre cliente y servidor, eliminándose el acceso directo a base de datos desde los clientes. El versionado de DTOs se gestiona con el atributo `[DtoVersion(N)]` permitiendo evolución controlada sin romper clientes existentes.

```
╔══════════════════════════════════════════════════════════════════╗
║                    EP TECHNOLOGIES                              ║
║           ERP Colombiano — Electrónica Punto de Controle        ║
╚══════════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────────────────────────────────┐
│                    MODELO: BFF + DDD                            │
│         Backend-for-Frontend con Domain-Driven Design          │
└─────────────────────────────────────────────────────────────────┘

┌───────────────┐     ┌─────────────────────┐     ┌────────────┐
│  CAPA CLIENTE │     │  CAPA BFF (API)      │     │CAPA DATOS │
│               │     │                      │     │           │
│  • EPC (WPF)  │◀───▶│  Endpoints por       │◀───▶│  MySQL    │
│  • EP.REST.   │     │  dominio funcional   │     │           │
│  (Next.js)    │     │  • DTOs versionados  │     │  Dominios │
│               │     │  • EP.Servicios      │     │  DDD      │
│               │     │    (ASP.NET Core)    │     │  encapsu- │
│               │     │                      │     │  lan lógica│
└───────────────┘     └─────────────────────┘     └────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    CONTRATO: EP.DTOs                           │
│              [DtoVersion(N)] — Versionado obligatorio           │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    REPOSITORIOS                                 │
│  • EP (Código principal): github.com/EP-Technologies/EP       │
│  • Workep (Reglas): github.com/EP-Technologies/Workep           │
└─────────────────────────────────────────────────────────────────┘
```

---

## 1. Arquitectura BFF

### 1.1 Reglas

- EPC **NUNCA** accede a la base de datos directamente
- Todo acceso a datos va por API clients (`EPC/Services/*ApiClient.cs`)
- Los DTOs (`EP.DTOs/`) son el contrato entre cliente y servidor
- La lógica de negocio vive en `Domains/` de EP.Servicios, no en los controllers
- Un BFF por grupo de clientes similares (EP.Servicios es el BFF unificado para EPC + EP.RESTAURANTE)

### 1.2 Responsabilidades por Capa

| Capa | Responsabilidad |
|------|-----------------|
| EPC (ViewModels) | Lógica de presentación, consume API clients |
| EPC (Services) | API clients que consumen EP.Servicios |
| EP.Servicios (Controllers) | Endpoints HTTP, validación de requests |
| EP.Servicios (Domains) | Lógica de negocio, reglas del dominio |
| EP.Servicios (Infrastructure) | Persistencia, auth, config |

---

## 2. DTOs — Versionado con Atributos

### 2.1 Reglas de Versionado

- **Atributo obligatorio** en cada DTO para versionado:
  ```csharp
  [DtoVersion(1)]
  public class CarteraClienteDto { ... }
  ```
- Cuando se agrega/modifica un campo significativo, incrementar la versión
- **Un DTO publicado es inmutable** — no modificar campos de una versión, crear nueva
- No devolver modelos de ORM o entidades de DB directamente
- Cada dominio tiene sus DTOs organizados por carpeta

### 2.2 Versioning Policy

| Cambio | Acción |
|--------|--------|
| Campo nuevo (compatible) | Incrementar versión `[DtoVersion(N+1)]` |
| Campo eliminado | Nueva versión, deprecated la anterior |
| Cambio de tipo en campo | Nueva versión |
| Fix de nombre de campo | Patch en misma versión |

### 2.3 Atributo de Definición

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

- Cada dominio tiene su API client (`CarteraApiClient`, `InventarioApiClient`, etc.)
- Timeout estándar: 45 segundos
- Patrón de métodos consistente: `GetAsync`, `PostAsync`, `SendAsync`
- Consumir DTOs de contrato directamente desde `EP.DTOs/` — no crear DTOs internos innecesarios

### 3.2 Simplificación de DTOs

- Consumir DTOs de contrato directamente desde `EP.DTOs/`
- No crear DTOs internos innecesarios en los API clients
- Si se necesita transformación, usar métodos de extensión o mapeo directo
- Si el API del servidor no coincide con ningún DTO existente, crear uno nuevo en `EP.DTOs/`

### 3.3 Nombres de API Clients

| Dominio | Nombre del Client |
|---------|-------------------|
| Cartera | `CarteraApiClient` |
| Inventario | `InventarioApiClient` |
| Ventas | `VentasFacturacionApiClient` |
| Compras | `ComprasApiClient` |
| Plataforma | `PlataformaAdministracionApiClient` |

---

## 4. Flujo de Trabajo con Git

### 4.1 Reglas

- Cada colaborador trabaja en su propia rama
- **NO** modificar `master` directamente
- `master` solo se toca cuando el código esté:
  - Revisado
  - Validado
  - Aprobado con ✓ de calidad
- Antes de implementar, leer `AGENTS.md` del proyecto
- Verificar rama actual antes de hacer cambios: `git branch --show-current`

### 4.2 Estructura de Ramas

```
master                              ← Solo para código aprobado y validado
└── <colaborador>/<feature-01>     ← Rama personal por feature
```

### 4.3 Naming de Ramas

```
<colaborador>/<descripcion-corta>
Ejemplos:
logorep-jorge117/main-mdi-shell
logorep-jorge117/inventario-fix
marlon/cartera-migration
```

### 4.4 Reglas de Merge a master

1. Crear PR o solicitar merge
2. Revisión de código obligatoria
3. Build pasa sin errores
4. Tests pasan (si aplica)
5. Aprobación con ✓ de calidad
6. Solo entonces hacer merge a master

---

## 5. Commits y Mensajes

### 5.1 Reglas

- Formato: `tipo(dominio): descripción`
- Tipos permitidos: `feat`, `fix`, `chore`, `refactor`, `docs`, `test`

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

- Fallos transitorios (timeout, 5xx): reintentar hasta 3 veces con backoff exponencial
- Fallos de autenticación (401): no reintentar, reportar error
- Fallos de validación (400): no reintentar, mostrar mensaje al usuario
- Circuit breaker: si un dominio falla 5 veces en 30s, abrir circuito por 60s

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

- Cada día genera un archivo de log separado: `error-YYYY-MM-DD.log`
- Ubicación de logs: `C:\EPTechnologies\logs\` o configurable por ambiente
- Formato del log:
  ```
  [YYYY-MM-DD HH:mm:ss] [NIVEL] [DOMINIO] [METODO] Mensaje | Exception | StackTrace
  ```
- Información a registrar:
  - Timestamp exacto
  - Nivel del error (ERROR, WARNING, INFO)
  - Dominio afectado (Cartera, Inventario, Ventas, etc.)
  - Método que falló
  - Mensaje descriptivo del error
  - Exception completa (si existe)
  - Stack trace
  - Identificador de usuario (si aplica)
  - Id de documento o entidad involucrada (si aplica)
- Los logs no deben contener: contraseñas, tokens de API, datos sensibles
- Los logs son de solo lectura — nadie debe editarlos manualmente

---

## 7. Seguridad

### 7.1 Reglas

- **NUNCA** hardcodear credenciales, API keys o certificados en el código
- Secrets van en variables de entorno o archivos de configuración externos
- No commitear archivos `.env`, `appsettings*.json` con datos sensibles
- DIAN certificates: solo vía variables de entorno en runtime

---

## 8. Testing

### 8.1 Cobertura Mínima

- Coverage mínimo por dominio: **70%**
- Coverage mínimo para código nuevo: **80%**
- Archivos con coverage < 50% deben tener justificación documentada

### 8.2 Tipos de Tests

| Tipo | Alcance | Obligatorio |
|------|---------|-------------|
| Unit Tests | Métodos y clases aisladas | ✓ Sí |
| Integration Tests | Controllers y endpoints | ✓ Sí |
| Smoke Tests | Funcionalidad crítica (facturación, DIAN) | ✓ Sí |

### 8.3 Comandos

```bash
# Run all tests
dotnet test

# Run with coverage
dotnet test --collect:"XPlat Code Coverage"

# Run specific domain
dotnet test --filter "FullyQualifiedName~Cartera"
```

---

## 9. Convenciones de Código

### 9.1 Naming de Archivos

- Clases y enums: **PascalCase** → `CarteraApiClient.cs`, `DtoVersionAttribute.cs`
- Interfaces: **PascalCase** con prefijo `I` → `IContrato.cs`
- Tests: mismo nombre que la clase probada + sufijo `Tests` → `CarteraApiClientTests.cs`
- Clases parciales: nombre base + descripción → `EpServiciosTriggerClient.Inventario.cs`

### 9.2 Estructura de Clases

```
Orden recomendado dentro de una clase:
1. Campos privados (private)
2. Properties públicas
3. Constructores
4. Métodos públicos
5. Métodos privados
```

### 9.3 Límites

- Líneas por clase: **máximo 150** (usar partial class si excede)
- Líneas por método: **máximo 50** (dividir si excede)
- Parámetros por método: **máximo 5** (usar objeto si excede)

### 9.4 Usings

- Usings ordenados alfabéticamente
- Usings de `System` primero
- Usings de proyecto al final

### 9.5 Nombres de Métodos

- Verbos para métodos que hacen algo: `GetCarteraAsync`, `CrearPagoAsync`
- Sustantivos para propiedades: `EsVigente`, `TieneSaldo`
- Prefijos claros: `Get`, `Set`, `Create`, `Update`, `Delete`, `Calculate`

### 9.6 Comentarios

- Solo comentar **por qué**, no **qué** — el código debe ser auto-explicativo
- XML doc para métodos públicos de API: `/// <summary>...</summary>`

---

## 10. Política de Deprecación de DTOs

### 10.1 Cuándo Deprecar un DTO

- Cuando existe una versión nueva que lo reemplaza
- Cuando el campo ya no es usado por ningún cliente después de 2 releases

### 10.2 Proceso de Deprecación

1. **Marcar** el DTO con `[Obsolete]` attribute
2. **Documentar** en comments que versión lo reemplaza
3. **Notificar** al equipo (slack/email) que el DTO está deprecated
4. **Mantener** el DTO por al menos 2 releases antes de eliminar
5. **Eliminar** el DTO en la siguiente release mayor

### 10.3 Atributo de Deprecación

```csharp
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Property)]
public sealed class DtoDeprecatedAttribute : Attribute
{
    public string Version { get; }
    public string Replacement { get; }
    public DateTime SunsetDate { get; }
}
```

---

## 11. Refactorización de Clases Grandes

**Límite: 150 líneas por clase**

Cuando una clase exceda 150 líneas y va a seguir recibiendo código:
1. Convertir a `partial class`
2. Crear carpeta con el nombre de la clase
3. Organizar métodos en archivos parciales por responsabilidad

### Estructura de Archivos

```
EPC/Services/
└── EpServiciosTriggerClient/
    ├── EpServiciosTriggerClient.cs
    ├── EpServiciosTriggerClient.Inventario.cs
    ├── EpServiciosTriggerClient.Ventas.cs
    └── EpServiciosTriggerClient.Compras.cs
```

---

## 12. Propagación a Agentes

Una vez aprobado el cambio en `workep`:
- El archivo se sincroniza con los `AGENTS.md` de cada agente
- El agente recibe notificación del cambio
- El agente actualiza su comportamiento según las nuevas reglas

---

## Estructura de Repos

```
C:\EPTechnologies\EP              ← Proyecto principal (EPC)
C:\Users\Aethron\.mavis\workep\   ← Plans y docs compartidos
```

---

## Referencias

- Principios de desarrollo completos: `workep/principios-desarrollo-ep.md`
- Plan de mejoras: `workep/plans/plan-mejoras-resiliencia-bff-ep.md`

---

*Última actualización: 2026-06-03*
*Versión: 1.0*
*Repo: github.com/EP-Technologies/Workep*