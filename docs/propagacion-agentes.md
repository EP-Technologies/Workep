# Propagación de Reglas a Agentes

## Qué es

Cuando se aprueba un cambio en `workep`, las reglas se propagan automáticamente a todos los agentes (Mavis, Coder, General, Verifier).

## Cómo funciona

```
workep (oficial) → sincroniza → AGENTS.md de cada agente
                                - mavis/AGENTS.md
                                - coder/AGENTS.md
                                - general/AGENTS.md
                                - verifier/AGENTS.md
```

## Flujo simple

1. Cambio aprobado en workep
2. Script sincroniza a todos los AGENTS.md
3. Agente inicia sesión → lee nuevas reglas
4. Agente aplica las reglas en su trabajo

## Estructura local

```
C:\Users\Aethron\.mavis\
├── workep/
│   └── principios-desarrollo-ep.md  ← Referencia oficial
├── agents/
│   ├── mavis/AGENTS.md              ← Copia para Mavis
│   ├── coder/AGENTS.md              ← Copia para Coder
│   ├── general/AGENTS.md           ← Copia para General
│   └── verifier/AGENTS.md          ← Copia para Verifier
```

## Ejemplo

```
Desarrollador: "DTOs ahora requieren [DtoVersion]"
    ↓
Script sincroniza a todos los AGENTS.md
    ↓
Mavis inicia sesión → lee la nueva regla
    ↓
Mavis crea DTO con atributo correcto
```

## Objetivo

Todos los agentes usan las mismas reglas, sin importar quién las actualizó. Consistencia = código limpio.

---

*Última actualización: 2026-06-02*