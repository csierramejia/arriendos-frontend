# arriendos-frontend

Monorepo del frontend del **Sistema de Gestión de Arriendos de GELSA**.

Esta versión inicial entrega la app **`erp-internal`** lista para desplegar, con una pantalla
de autenticación funcional y un dashboard placeholder al iniciar sesión. Sigue las decisiones
del *Documento Técnico Maestro* (Nx + React 18 + Vite + TypeScript + Tailwind + shadcn/ui +
React Router + Zod + React Hook Form).

## Estructura

```
arriendos-frontend/
├── apps/
│   └── erp-internal/                 React 18 + Vite 5
│       ├── src/
│       │   ├── app/                  App, router, providers
│       │   ├── pages/
│       │   │   ├── login/            Pantalla de login (foco de esta entrega)
│       │   │   ├── dashboard/        Dashboard placeholder post-login
│       │   │   ├── no-access/        Página 403
│       │   │   └── not-found/        Página 404
│       │   ├── styles/globals.css    Tailwind + tokens de diseño
│       │   └── main.tsx
│       ├── Dockerfile                Multi-stage (build con Vite + nginx)
│       ├── nginx.conf                Cabeceras de seguridad + SPA fallback
│       └── vite.config.ts
└── libs/
    ├── ui/components/                Botón, Input, Card, Alert, Spinner, ...
    └── shared/
        ├── auth/                     AuthProvider (mock + estructura Keycloak), ProtectedRoute
        ├── utils/                    cn(), sleep()
        └── validators/               Zod schemas (loginSchema)
```

## Stack confirmado

| Categoría     | Tecnología                         | Versión   |
| ------------- | ---------------------------------- | --------- |
| Runtime       | Node.js                            | 20.18 LTS |
| Package mgr   | pnpm                               | 9.12      |
| Monorepo      | Nx                                 | 19.8      |
| Lenguaje      | TypeScript                         | 5.6       |
| UI            | React 18 + Vite 5                  | 18.3 / 5.4|
| Routing       | React Router                       | 6.27      |
| Estado server | TanStack Query                     | 5.59      |
| Formularios   | React Hook Form + Zod              | 7.53 / 3.23 |
| Estilos       | Tailwind 3.4 + shadcn-style        | 3.4       |
| Iconos        | lucide-react                       | 0.453     |
| Build runtime | nginx                              | 1.27      |

## Prerrequisitos

- Node 20.18+ (`nvm install`) o usar el `.nvmrc`
- pnpm 9.12+ (`corepack enable && corepack prepare pnpm@9.12.0 --activate`)
- Docker (opcional, para verificar la imagen productiva)

## Puesta en marcha local

```bash
# 1. Instalar dependencias
pnpm install

# 2. Copiar variables de entorno
cp apps/erp-internal/.env.example apps/erp-internal/.env

# 3. Levantar el modo desarrollo
pnpm dev
# → http://localhost:5173
```

### Usuarios de prueba (modo `mock`)

| Usuario   | Contraseña     | Rol(es)                                     |
| --------- | -------------- | ------------------------------------------- |
| carolina  | carolina123    | ANALISTA-ARRIENDOS, COORDINACION-ARRIENDOS  |
| william   | william123     | ANALISTA-ARRIENDOS                          |
| admin     | admin123       | ADMIN-EMPRESA                               |

Al autenticarse el usuario va al **dashboard** que muestra su perfil, KPIs de ejemplo y los
módulos pendientes por construir.

## Verificación productiva con Docker

```bash
# Build + run en un solo paso (sirve en http://localhost:8080)
docker compose up --build

# Health check
curl http://localhost:8080/healthz
```

La imagen multi-stage compila con Vite y sirve los estáticos con **nginx no-root** en el
puerto 8080. Incluye cabeceras de seguridad alineadas al Blueprint: `X-Frame-Options`,
`X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`.

## CI

`/.github/workflows/ci.yml` corre en cada PR:

1. Lint + typecheck + build de la app.
2. Sube el bundle como artefacto.

En `push` a `main` adicionalmente publica la imagen Docker en GHCR con dos tags: `latest`
y `:{sha7}`.

## Integración con Keycloak (paso siguiente)

El `AuthProvider` está preparado: cambiando `VITE_AUTH_MODE=keycloak` en `.env` se activa
la rama destinada a integrar `react-oidc-context` apuntando al realm `arriendos`. La
estructura del `AuthUser` ya refleja los claims esperados del JWT (empresaId, roles,
zonasPermitidas, sptsPermitidas).

## Próximos pasos

1. **Integrar Keycloak** con `react-oidc-context`.
2. **Generar el SDK del backend** desde el OpenAPI de `api-arriendos` y publicarlo como
   `@gelsa/arriendos-api-client`.
3. **Crear `libs/feature/crear-local`** con el formulario multi-paso que reemplaza a
   AEL + Sineris + CbenWeb.
4. **Storybook** sobre `libs/ui/components` con stories y a11y addon.
5. **Tests E2E** con Playwright para el flujo de login.

## Documentos de referencia

- `Arquitectura-Sistema-Arriendos-GELSA.docx` (21 ADRs)
- `Documento-Tecnico-Maestro-Arriendos.docx` (sección 4 = Frontend)
- `Propuesta-Ejecutiva-Arriendos-GELSA.docx` (visión y alcance)

— *Hecho con foco operativo: una pantalla de login que despliega y sirve para validar el camino.*
