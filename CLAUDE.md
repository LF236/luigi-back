# CLAUDE.md

Backend NestJS 12 (Bun, ESM, Vitest). Ver también `AGENTS.md` (paquetes first-party de Nest) — no duplicar.

## Recurso nuevo = seguir README.md

Estructura y convenciones: `README.md` (secciones "Mapa de directorios", "Responsabilidades", "Convenciones"). Checklist al crear un recurso/módulo:

1. Carpeta `src/<recurso>/` con `<recurso>.module.ts` + solo las capas necesarias (`application/{dto,use-cases}`, `domain/{entities,ports}`, `infrastructure/`, `interface/`).
2. Controller/resolver en raíz del módulo: solo adapta y delega.
3. Caso de uso por operación: `<verbo>-<recurso>.use-case.ts`, método `execute(...)`.
4. Integración externa: puerto `domain/ports/*.port.ts` + adaptador en `infrastructure/` + provider (`provide: token, useClass`) en el module.
5. Registrar módulo en `app.module.ts`; `exports`/`imports` para compartir providers.
6. Spec `*.spec.ts` junto al código (Vitest, `vi.fn()`).
7. Cerrar con `bun run lint` y `bun run test`.

## Reglas

- ESM: imports relativos con `.js`; `import.meta.dirname`.
- Nombres de carpeta canónicos: `use-cases/`, `infrastructure/`, `dto/`.
- Sin lógica de negocio en controllers/resolvers; sin crear carpetas vacías.
- Bun en vez de Node/npm/yarn.
