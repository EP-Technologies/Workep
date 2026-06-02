# Workep

Repositorio de trabajo del equipo EP. Contiene planes, documentación y herramientas compartidas.

## Estructura

```
workep/
├── plans/          ← Roadmap de implementación y planes de trabajo
├── scripts/        ← Automatización y scripts útiles
└── README.md
```

## Planes Activos

### Plan de Mejoras de Resiliencia BFF
- **Estado:** Pendiente de iniciar
- **Objetivo:** Implementar retry logic, DTO versioning y circuit breakers
- **Ubicación:** `plans/plan-mejoras-resiliencia-bff-ep.md`

## Cómo usar

1. Clonar el repo:
   ```bash
   git clone https://github.com/marlito22/workep.git
   ```

2. Mantener actualizado:
   ```bash
   cd workep
   git pull origin main
   ```

3. Los planes están en `plans/` — consultar para saber qué se está trabajando.

## Sincronización con AGENTS.md

Los agentes del equipo (mavis, coder, general, verifier) tienen sus `AGENTS.md` en:
```
C:\Users\Aethron\.mavis\agents\<agente>\AGENTS.md
```

El contenido de `workep/plans/` se sincroniza a esos archivos manualmente o con scripts.

## Proyecto Principal

- **Repo:** `github.com/marlito22/EP`
- **Ubicación local:** `C:\EPTechnologies\EP`
- **Arquitectura:** BFF (Backend-for-Frontend) con DDD en EP.Servicios

## Principios de Desarrollo

Ver `plans/` para los planes activos.

---

*Última actualización: 2026-06-02*