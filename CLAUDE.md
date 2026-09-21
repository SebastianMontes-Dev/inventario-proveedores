# inventario-proveedores

Sistema de gestión de inventario y proveedores. Monorepo con `backend/` (API REST), `frontend/` (SPA) y `db/` (scripts SQL). Repo joven (4 commits), pero el commit inicial ya trae una implementación funcional completa, no solo scaffolding — ver "Estado real" al final.

## Stack

- **Backend**: Spring Boot 3.5.14, Java 17, Spring Data JPA, Spring Security + JWT (cookie `HttpOnly`), Thymeleaf (emails), springdoc-openapi.
- **Frontend**: Angular 17.3 standalone components, Angular Material, RxJS, Jest.
- **DB**: MySQL 8, vía Docker, puerto **3307** en el host (no el 3306 por defecto) → mapeado a 3306 dentro del contenedor.
- **CodeGraph** ya inicializado en la raíz (`.codegraph/`, 102 archivos indexados, cubre backend + frontend) — úsalo para preguntas estructurales (quién llama a qué, impacto de un cambio) en vez de grep.
- `.mcp.json` define servidores MCP de MySQL (lee `inventario_db` en vivo) y GitHub, ambos desactivados hasta definir sus variables de entorno (ver comentarios del propio archivo).

## Comandos verificados

### Base de datos (Docker)
```bash
docker-compose up -d
```
Crea el contenedor `inventario-db`, expone MySQL en `localhost:3307`, y carga automáticamente `db/schema.sql` luego `db/data.sql` (montados como scripts de init de MySQL, solo corren en la creación del volumen).

### Backend (`backend/`)
No hay Maven Wrapper (`mvnw`/`mvnw.cmd`) en el repo — usar `mvn` del sistema (Maven 3.9+, Java 17), **no** `./mvnw` como sugiere el README.
```bash
mvn spring-boot:run     # levanta la API en :8080
mvn test                 # JUnit 5 + Spring Security Test, usa H2 en memoria (application-test.yml)
mvn clean package         # build
```
Swagger UI: `http://localhost:8080/swagger-ui.html`.

Config en `backend/src/main/resources/application.yml`, todo sobreescribible por variables de entorno (ver `backend/.env.example`, copiar a `backend/.env` o exportarlas):
- `DB_URL` (default ya apunta a `jdbc:mysql://localhost:3307/...` — correcto para el docker-compose; **ojo**: `backend/.env.example` trae `3306` en su plantilla, está desactualizado, usar 3307).
- `JWT_SECRET` obligatorio, mínimo 32 caracteres, el backend no arranca sin él.
- `CORS_ORIGINS` default `http://localhost:4200`.
- `AUTH_COOKIE_SECURE` / `AUTH_COOKIE_SAME_SITE` para la cookie de sesión.

### Frontend (`frontend/`)
```bash
npm install
npm start     # ng serve --host 0.0.0.0 --port 4200
npm run build # ng build
npm test      # jest
```

## Cómo se conectan frontend y backend

- No hay proxy de Angular CLI (`proxy.conf.json`): el frontend llama directo a una URL absoluta.
- `frontend/src/environments/environment.ts` → `apiUrl: 'http://localhost:8080/api/v1'`.
- El backend habilita CORS para `CORS_ORIGINS` (default `http://localhost:4200`).
- Autenticación: JWT en cookie `HttpOnly` (`AuthCookie`/`JwtAuthFilter` en `backend/.../security/`), no en `localStorage`. El frontend valida sesión al arrancar contra `GET /api/auth/session` (`APP_INITIALIZER`), ver `frontend/src/app/core/auth.service.ts` e `interceptors.ts`.

## `db/`

- `schema.sql`: DDL completo — tablas `users`, `productos`, `proveedores`, `precio_proveedor`, `ordenes_compra` + detalle, `movimientos_inventario`, con checks y FKs. Se monta como `01-schema.sql` en el init de MySQL.
- `data.sql`: datos semilla, se monta como `02-data.sql`.
- `migration-018-ruc-nit-obligatorio.sql`: migración suelta (sin herramienta de migraciones tipo Flyway/Liquibase — son scripts SQL manuales, no versionados por tooling).
- `reset-admin-password.sql`: utilidad de mantenimiento.
- No hay Flyway/Liquibase configurado en el backend (`ddl-auto: validate`, el esquema lo gobiernan los `.sql` de `db/`, no JPA).

## Estado real: implementado vs. roadmap

A pesar de solo 4 commits, el commit inicial (`Sistema de inventario y gestion de proveedores...`) ya trae una base funcional real, no un esqueleto vacío:
- **Backend implementado**: 10 controladores (auth, dashboard, productos, proveedores, precios, órdenes, entradas, salidas, movimientos, usuarios), capa de servicios, repositorios JPA, entidades, seguridad JWT + roles (`ADMIN`/`GERENTE`/`ALMACENISTA`), manejo global de excepciones, emails con Thymeleaf, tests (unitarios + integración con H2).
- **Frontend implementado**: módulos standalone lazy-loaded para dashboard, login, productos, proveedores, precios, órdenes, movimientos, usuarios, con diálogos de formulario y algún test spec.
- **Lo que es solo aspiracional** (según `ROADMAP.md`, todo con checkbox vacío salvo la config inicial): evaluación de proveedores por estrellas, exportación CSV/PDF, auditoría de acciones, dashboard analítico con gráficos, notificaciones de renovación de contratos, almacenamiento en la nube (S3/Azure), i18n, tests E2E, recomendaciones con IA, microservicios, API pública OAuth2, apps móviles nativas.
- El `README.md`/`CHANGELOG.md` usan tono "empresarial 1.0.0" que sobrevende un poco el estado — tratar como aspiracional en partes, no como changelog estrictamente auditado commit a commit.
