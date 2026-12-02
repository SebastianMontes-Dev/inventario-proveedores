# Inventario de Proveedores

**Sistema web para gestionar productos, proveedores, precios y órdenes de compra.** Lleva el stock al día con cada entrada y salida, deja registro de cada movimiento y controla quién puede hacer qué según su rol.

![Java 17](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Spring Boot 3.5](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?logo=springboot&logoColor=white)
![Angular 17](https://img.shields.io/badge/Angular-17-DD0031?logo=angular&logoColor=white)
![MySQL 8](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Licencia MIT](https://img.shields.io/badge/licencia-MIT-0F766E)

> Proyecto de aprendizaje full stack: API REST en Spring Boot y SPA en Angular, en un mismo repositorio.

## El problema

En muchos negocios pequeños el inventario y las compras se llevan en hojas de cálculo: no se sabe con certeza cuánto stock queda, a qué precio vendió cada proveedor la última vez ni en qué estado está una orden. Este sistema centraliza esa información y actualiza el inventario a partir de las operaciones reales, no de ajustes manuales.

## Qué hace

- **Productos y stock.** Catálogo con stock actual y stock mínimo; la base rechaza cantidades negativas.
- **Proveedores y precios.** Registro de proveedores (con NIT obligatorio) e historial de precios por proveedor y producto; el último precio conocido autocompleta las órdenes.
- **Órdenes de compra.** Ciclo completo `BORRADOR → ENVIADA → RECIBIDA_PARCIAL → RECIBIDA` (o `CANCELADA`). Al recibir una orden, el stock se actualiza solo.
- **Entradas, salidas y movimientos.** Cada cambio de inventario queda como un movimiento consultable, con filtros por fecha.
- **Panel de control.** Indicadores calculados en el servidor (`/api/v1/dashboard`).
- **Usuarios y roles.** Tres roles (`ADMIN`, `GERENTE`, `ALMACENISTA`) con permisos por endpoint (`@PreAuthorize`).
- **Correos.** Plantillas Thymeleaf para bienvenida, alerta de stock bajo y orden despachada.

## Arquitectura

**Monorepo** con tres partes:

```
backend/    API REST en Spring Boot: controller → service → repository
frontend/   SPA en Angular 17 con componentes standalone y carga diferida por módulo
db/         esquema, datos semilla y scripts de mantenimiento de MySQL
```

- **Backend.** Diez controladores (`/api/v1/...`) que solo validan y delegan; la lógica de negocio vive en los servicios y la persistencia en repositorios Spring Data JPA. Los errores se responden desde un manejador global.
- **Autenticación.** JWT guardado en una cookie `HttpOnly` (no accesible desde JavaScript). Al iniciar, el frontend revalida la sesión contra el backend.
- **Base de datos.** El esquema lo gobiernan los scripts de `db/` (`schema.sql` y `data.sql` se cargan al crear el contenedor); Hibernate solo valida.

## Tecnologías

| Capa | Tecnología |
|---|---|
| Backend | Java 17, Spring Boot 3.5 (Web, Data JPA, Security, Validation), JJWT, Thymeleaf, Maven |
| Frontend | Angular 17, Angular Material, RxJS, TypeScript |
| Datos | MySQL 8, H2 para pruebas |
| Documentación de la API | SpringDoc OpenAPI (Swagger UI) |
| Calidad | JUnit 5, Spring Security Test, Jest |
| Infraestructura | Docker Compose |
| CI | GitHub Actions: un flujo para el backend y otro para el frontend |

## Cómo levantarlo

Requisitos: **Docker Desktop**, **JDK 17**, **Maven 3.9+** y **Node.js 18+**.

1. Base de datos (MySQL queda en el puerto **3307** del equipo, no el 3306):

   ```bash
   docker compose up -d
   ```

2. Backend. Necesita la variable `JWT_SECRET` (al menos 32 caracteres); la plantilla está en [`backend/.env.example`](backend/.env.example).

   ```bash
   cd backend
   mvn spring-boot:run
   ```

3. Frontend:

   ```bash
   cd frontend
   npm install
   npm start
   ```

| Servicio | Dirección |
|---|---|
| Aplicación web | http://localhost:4200 |
| API | http://localhost:8080/api/v1 |
| Swagger UI | http://localhost:8080/swagger-ui.html |

Los datos semilla crean un usuario administrador (`admin@inventario.local`). Si hace falta restablecer su clave, está el script [`db/reset-admin-password.sql`](db/reset-admin-password.sql).

## Pruebas

```bash
cd backend && mvn test     # unitarias y de integración, con H2 en memoria (sin Docker)
cd frontend && npm test    # Jest
```

El CI de GitHub Actions corre las dos suites en cada cambio.

## Documentación

- [Notas de la API](docs/openapi-notes.md) y [colección de Postman](docs/postman_collection.json)
- [Guía de contribución](CONTRIBUTING.md)
- [Historial de cambios](CHANGELOG.md)
- [Hoja de ruta](ROADMAP.md)

## Estado del proyecto

Funcional: la API y la SPA cubren productos, proveedores, precios, órdenes, movimientos, usuarios y panel de control. Lo que sigue (evaluación de proveedores, exportación a CSV y PDF, gráficos, pruebas de punta a punta) está en la [hoja de ruta](ROADMAP.md).

## Licencia

Distribuido bajo la licencia MIT. Ver [`LICENSE`](LICENSE).
