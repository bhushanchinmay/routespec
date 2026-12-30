# RouteSpec: API Versioning and Metadata Toolkit

RouteSpec is a NestJS and TypeScript toolkit for API versioning, version-specific response formatting, runtime route metadata, and OpenAPI documentation. It keeps version handling separate from business logic.

## Quick Start

### Prerequisites

- Node.js 20+
- npm 10+

### Install

```bash
npm install
```

### Run

```bash
# development
npm run start:dev

# production
npm run build
npm run start:prod
```

### Test

```bash
# unit
npm test -- --runInBand

# e2e
npm run test:e2e -- --runInBand

# build verification
npm run build
```

## API

### Users

- `GET /v1/users`
- `GET /v2/users`
- `GET /users` with optional `x-api-version: 1 | 2`

### Metadata

- `GET /_internal/routes`

### OpenAPI

- `GET /docs`
- `GET /docs-json`

## Design Decisions

Controllers contain no version handling. Three parts around them do that work:

1. **Middleware picks the version.** `VersionMiddleware` reads the version from the URL or the `x-api-version` header, then rewrites the path (`/v1/users` becomes `/users`) before routing.
2. **An interceptor shapes the response.** It formats the controller's result for the requested version, so one controller method serves every version.
3. **Decorators describe routes.** `@ApiInfo` attaches metadata to a handler. `/_internal/routes` finds those handlers at runtime with Nest's `DiscoveryService` and `Reflector`, so the list stays in step with the code.
