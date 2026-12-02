# luigi-back

Backend de Luigi. TypeScript + [NestJS](https://docs.nestjs.com) 12, Bun, ESM, Vitest, oxlint, prettier.

El código se agrupa primero por funcionalidad (módulo) y, dentro de cada módulo, por responsabilidad. Aplica Clean Code (separación de responsabilidades, nombres que expresan intención) con capas inspiradas en Clean Architecture.

## Comandos

```bash
bun install
bun run start:dev     # watch
bun run start         # normal
bun run build && bun run start:prod
bun run test          # unit (Vitest)
bun run test:e2e
bun run test:cov
bun run lint          # oxlint
bun run format        # prettier
```

Config en `.env` (ignorado por git). `PORT` por defecto 3000.

## Mapa de directorios

```text
src/
├── main.ts                     # Arranque de la aplicación web
├── app.module.ts               # Composición de la aplicación
├── cli.ts                      # Arranque de la CLI (si se agrega)
├── commands/                   # Adaptadores de entrada para la CLI
├── <recurso>/                  # Módulo organizado por capas
│   ├── <recurso>.module.ts
│   ├── <recurso>.controller.ts # y/o <recurso>.resolver.ts
│   ├── application/
│   │   ├── dto/
│   │   └── use-cases/
│   ├── domain/
│   │   ├── entities/
│   │   └── ports/
│   ├── infrastructure/
│   └── interface/
├── common/                     # Transversal, expuesto vía CommonModule
└── shared/                     # Código compartido (p. ej. excepciones)
```

- Agrupar por módulo deja entrada, orquestación y dependencias de una funcionalidad en la misma carpeta.
- `main.ts` configura app y validación global. `cli.ts` reutiliza el módulo raíz para ejecutar comandos con los providers de Nest.
- Una pieza usada por una sola funcionalidad vive en su módulo; solo lo transversal va a `common/` o `shared/`.
- Módulos simples pueden omitir capas que no necesitan (`domain/`, `interface/`…). No crear carpetas vacías.

## Responsabilidades dentro de un módulo

| Ubicación | Qué contiene | Por qué vive ahí |
| --- | --- | --- |
| Raíz del módulo | `*.module.ts`, `*.controller.ts`, `*.resolver.ts` | Puntos de entrada HTTP/GraphQL y registro de dependencias a la vista. |
| `application/` | Casos de uso y DTO de entrada (`Input`, `Args` de GraphQL incluidos) | Orquestación en operaciones con nombre explícito, invocables desde varios puntos de entrada. |
| `domain/` | Entidades y puertos (contratos) | Expresa qué necesita el módulo con tipos que admiten varias implementaciones. |
| `infrastructure/` | Implementaciones de puertos e integraciones técnicas (servicios externos, guardas, interceptores) | Aísla el código que cambia al sustituir una integración o ajustar el framework. |
| `interface/` | Tipos de salida GraphQL | Ubicación visible de lo que el resolver expone. |

`common/` agrupa piezas transversales (contexto de solicitud, generación de UUID…) que `CommonModule` expone a otros módulos. `shared/` contiene código reutilizable como excepciones.

## Flujo de una operación

Controller/resolver/comando CLI **adapta** la entrada (DTO/Input) y **delega** en `XxxUseCase.execute(...)`. El caso de uso orquesta y depende de puertos, no de implementaciones.

```text
controller | resolver | command ──► use-case.execute(dto) ──► Port (interfaz)
                                                                   ▲
                                              Module: { provide: 'XxxPort', useClass: XxxAdapter }
```

- El caso de uso recibe por constructor una dependencia tipada con la interfaz del puerto.
- El módulo vincula el token del puerto con su adaptador (`useClass`). Sustituir el adaptador = cambiar el provider; el caso de uso no cambia.
- Entre módulos: `exports` del que provee, `imports` del que consume.

## Convenciones para agregar código

Al crear un recurso nuevo, seguir estas reglas:

- Controladores y resolvers en la raíz del módulo (`.controller.ts`, `.resolver.ts`). Solo adaptan entrada/salida y delegan al caso de uso. Sin lógica de negocio.
- Casos de uso: nombre con verbo (`create-person.use-case.ts`), en `application/use-cases/`, punto de entrada `execute(...)`. Una operación por caso de uso.
- Puertos en `domain/ports/` con sufijo `.port.ts`; implementaciones en `infrastructure/`. Registrar provider en `.module.ts`.
- Tipos de entrada/salida: `.dto.ts`, `.input.ts`, `.args.ts` (entrada, en `application/dto/`) y `.graphql-type.ts` (salida, en `interface/`).
- Nombres que expresan intención; funciones pequeñas, una responsabilidad.
- Nombres de carpeta canónicos: `use-cases/`, `infrastructure/`, `dto/`.
- Entidades en `domain/entities/`.

### Proyecto ESM

- Imports relativos terminan en `.js` (`import { X } from './x.js'`).
- `__dirname` no existe: usar `import.meta.dirname`.
- Tests `*.spec.ts` junto al código; e2e en `test/`. Mocks con `vi.fn()`, no `jest.fn()`.
- Cubrir con tests enfocados el comportamiento que se cambia.

## Observabilidad

Instrumentado con NestJS Observe. Sin `OBSERVE_APP_KEY` no envía telemetría. Para enlazar: `npx @nestjs/observe link` (escribe las claves en `.env`).

## Recursos

- [Docs NestJS](https://docs.nestjs.com) · [índice para LLMs](https://docs.nestjs.com/llms.txt)
- `AGENTS.md`: guía para agentes sobre paquetes first-party de Nest.
