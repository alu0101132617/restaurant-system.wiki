# Restaurant System — Wiki (Primera versión, en profundidad)

Bienvenido/a a la primera versión en profundidad de la wiki del proyecto "restaurant-system". He preparado una página Home completa que cubre la visión general, cómo empezar, arquitectura, modelo de datos, API/Endpoints comunes, despliegue, pruebas, contribución y más. Si tu proyecto usa un stack distinto al ejemplo, dímelo y adapto esta wiki a las herramientas y comandos reales del repositorio. A continuación encontrarás la versión propuesta para la Home de la wiki.

---

## Índice
- Resumen del proyecto
- Objetivos y alcance
- Stack tecnológico (ejemplo)
- Estructura del repositorio
- Empezar (instalación y ejecución local)
- Base de datos: modelo y migraciones
- API (endpoints principales y ejemplos)
- Frontend (si aplica)
- Autenticación y autorización
- Tests, CI y calidad
- Docker & despliegue
- Contribuir
- Roadmap
- Solución de problemas (Troubleshooting)
- Contacto y licencias

---

## 1. Resumen del proyecto
Restaurant System es una aplicación diseñada para gestionar las operaciones esenciales de un restaurante, centrándose en la gestión de cartas (menús), precios, y usuarios (personal). El proyecto se ha migrado a una arquitectura moderna de 3-Capas, lo que garantiza la seguridad y la escalabilidad.

Proporciona:

- Middleware RESTful (Spring Boot): Maneja la lógica de negocio y el acceso seguro a la base de datos (gestión de precios, artículos y usuarios).
- Cliente de Escritorio (Java Swing): Una interfaz de usuario para el Cajero y el Administrador, utilizada para la toma de pedidos y la actualización de precios.
- Integración Jackson: Para la comunicación eficiente y tipada entre el cliente y el servidor mediante JSON.

---

## 2. Objetivos y alcance
- MVP: CRUD para restaurantes, menús, ítems, mesas, reservas y pedidos.
- Roles: Admin, Staff (cocina/servicio), Cliente.
- Gestión de estado de pedidos (pendiente, en preparación, servido, cancelado).
- Histórico de pedidos y facturación básica.
- Extensiones futuras: notificaciones en tiempo real, integración POS, analíticas, multi-sede.

---

## 3. Stack tecnológico
El proyecto está construido sobre una arquitectura orientada a servicios (middleware), utilizando el siguiente stack para el desarrollo y despliegue:

- Middleware (Backend): Java con Spring Boot (Microframework)
- API/Comunicación: RESTful API (JSON)
- Serialización/Deserialización: Jackson (Mapeo de objetos)
- Persistencia (ORM/Repository): Spring Data JPA (Hibernate)
- Base de Datos: MySQL
- Cliente (Frontend): Java Swing (Desktop GUI)
- Construcción/Dependencias: Maven
- Contenerización: Docker y Docker Compose
- Tests/Calidad: JUnit 5 (Backend)

---

## 4. Estructura del repositorio

El repositorio está organizado en módulos que reflejan la separación de la arquitectura (Cliente y Servidor), facilitando el desarrollo y la contenerización.

### Módulos Principales

| Directorio | Contenido | Rol |
| :--- | :--- | :--- |
| **`server`** | Código fuente del **Middleware REST** (Spring Boot). | Capa de Lógica de Negocio y Persistencia. |
| **`src`** | Código fuente de la **Aplicación Cliente** (Java Swing). | Capa de Presentación y `ApiClient`. |
| **`db`** | `./db/init.sql` | Scripts de inicialización de la base de datos (DDL/DML). |
| **`Docs`** | Diagramas y documentación profunda del proyecto. | Documentación técnica. |

### Detalle del Módulo `server` (Middleware)

| Subdirectorio | Contiene | Función |
| :--- | :--- | :--- |
| `server/src/.../controller` | `*Controller.java` | **Recibe** peticiones HTTP, gestiona el *routing* (`/api/*`). |
| `server/src/.../middleware/model` | `*java` | **Modelos de Entidad** (DTOs) mapeados a la BBDD a través de JPA. |
| `server/src/.../repo` | `*Repository.java` | **Capa de acceso a datos** (Spring Data JPA / Repositorios). |

### Detalle del Módulo `src` (Cliente Java Swing)

| Subdirectorio | Contiene | Función |
| :--- | :--- | :--- |
| `src/main/.../app` | `adminProducts.java`, `Login.java`, `Frame1.java` | **Lógica de la Interfaz de Usuario (UI)** y *Event Handling*. |
| `src/main/.../middleware` | `ApiClient.java` | **Cliente HTTP** (comunicación RESTful con el servidor). |
| `src/main/resources/ui` | Archivos `.form` y recursos gráficos. | Recursos de interfaz y diseño. |

---

## 5. Empezar (Instalación y ejecución local)

El proyecto utiliza **Docker Compose** para la base de datos y **Maven** 
para los servicios de Java. El script `launch-system.sh` automatiza la 
secuencia de inicio.

### Requisitos

* **Java Development Kit (JDK):** Versión 17 o superior.
* **Apache Maven:** Versión 3.x.
* **Git**
* **Docker** y **Docker Compose** (Herramienta principal para levantar la 
BBDD).

### Clonar el repositorio

Ejecute el comando para obtener el código fuente:
```bash
git clone https://github.com/alu0101132617/restaurant-system.git
cd restaurant-system
```

### Inicio Automatizado (Método Recomendado)

Utilice el script lanzador para levantar y orquestar la Base de Datos, el 
Middleware y, opcionalmente, el Cliente:
```bash
# Permite la ejecución del script
chmod +x scripts/launch-system.sh

# Ejecuta todo el proceso: BBDD, espera a MySQL, arranca Server, comprueba 
Health, lanza Front
# (Nota: El script puede pedir 'sudo' para instalar Docker o 
docker-compose si no están)
bash scripts/launch-system.sh
```

ℹ️ **Nota del Proceso:** Este script garantiza que el Middleware (Spring 
Boot) solo arranca después de verificar que el contenedor 
`restaurant-mysql` está listo para aceptar conexiones. El script también 
verifica la salud de la API en el endpoint `/api/health` antes de intentar 
lanzar la interfaz gráfica (UI).

### Ejecución Manual (Pasos Detallados)

Para propósitos de depuración o desarrollo, puede lanzar cada componente 
individualmente:

#### A. Iniciar Base de Datos (MySQL)
```bash
docker compose up -d mysql
# Espere 5-10 segundos para que MySQL se inicialice completamente.
```

#### B. Arrancar el Middleware (Backend)
El servidor escuchará en: **http://localhost:8080**
```bash
cd server
mvn clean spring-boot:run
```

#### C. Arrancar el Cliente (Frontend Java Swing)
El cliente se conecta al puerto 8080 de la máquina anfitriona.
```bash
# Desde el directorio raíz del repositorio:
mvn -Dexec.mainClass=es.ull.esit.app.JavaApplication2 exec:java
```

### Variables de Entorno (Middleware)

El servidor Spring Boot lee su configuración de la base de datos desde los 
archivos de propiedades, no desde un archivo `.env` tradicional.

| Parámetro | Valor Típico | Ubicación | Descripción |
|----------------------|--------------------------------------|------------|----------------------|--------------------------------------|--------------------------|--------------------------------------------------------------------------|--------------------------------------------------------------|
| SERVER_PORT | 8080 | application.properties | Puerto de escucha de la 
API. |
| DATABASE_URL | jdbc:mysql://mysql:3306/project3 | application.properties 
| URL interna de Docker para la BBDD. |
| BASE_URL_CLIENTE | http://localhost:8080 | ApiClient.java | 
**IMPORTANTE:** URL utilizada por el Cliente Swing. |

---

## 6. Base de datos: modelo y migraciones

Modelo de datos (resumen conceptual — tablas principales)
- users: id, name, email, password_hash, role (admin/staff/client), created_at
- restaurants: id, name, address, phone, timezone
- branches (opcional): id, restaurant_id, name, address
- menus: id, restaurant_id, name, active
- menu_items: id, menu_id, name, description, price, available
- tables: id, branch_id, name/number, seats
- reservations: id, table_id, user_id, party_size, start_time, status
- orders: id, user_id, table_id (opcional), status, total, created_at
- order_items: id, order_id, menu_item_id, qty, price

ERD simplificado (texto)
Users —< Orders >— OrderItems >— MenuItems
Restaurants —< Menus —< MenuItems
Branches —< Tables —< Reservations

Migraciones
- Mantener migraciones versionadas (Sequelize-cli, TypeORM migrations, Flyway, etc.)
- Comandos típicos:
```bash
# Sequelize
npx sequelize db:migrate
npx sequelize db:seed:all
```

---

## 7. API — Endpoints principales (ejemplos REST)

Autenticación
- POST /api/auth/register
- POST /api/auth/login
- POST /api/auth/refresh
- POST /api/auth/logout

Usuarios
- GET /api/users (admin)
- GET /api/users/:id
- PUT /api/users/:id
- DELETE /api/users/:id

Restaurantes / Sedes / Menús
- GET /api/restaurants
- POST /api/restaurants
- GET /api/restaurants/:id
- GET /api/restaurants/:id/menus
- POST /api/restaurants/:id/menus

Menu items
- GET /api/menu-items
- POST /api/menu-items
- PUT /api/menu-items/:id
- DELETE /api/menu-items/:id

Mesas / Reservas / Pedidos
- GET /api/branches/:branchId/tables
- POST /api/branches/:branchId/reservations
- POST /api/orders
- GET /api/orders/:id
- PATCH /api/orders/:id/status

Ejemplo: crear pedido (curl)
```bash
curl -X POST "http://localhost:3000/api/orders" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "userId": 10,
    "tableId": 3,
    "items": [
      {"menuItemId": 5, "qty": 2},
      {"menuItemId": 7, "qty": 1}
    ]
  }'
```

Respuesta esperada (ejemplo)
```json
{
  "id": 123,
  "userId": 10,
  "status": "pending",
  "total": 24.50,
  "items": [
    {"menuItemId": 5, "qty": 2, "price": 8.0},
    {"menuItemId": 7, "qty": 1, "price": 8.5}
  ],
  "createdAt": "2025-11-26T10:00:00Z"
}
```

Documentación de la API
- Mantener OpenAPI/Swagger para que la API esté siempre documentada.
- Archivo sugerido: /backend/docs/openapi.yaml o /backend/swagger.json

---

## 8. Frontend (breve)
- Rutas principales: / (home), /menu, /order, /admin
- Roles: las vistas y permisos se controlan por rol (admin/staff/client)
- Comunicación con backend por fetch/axios. Autorización mediante Bearer token en encabezados.
- Recomendación: separar frontend y backend en proyectos o paquetes independientes.

---

## 9. Autenticación y autorización
- Autenticación: JWT con refresh tokens guardados en httpOnly cookies o almacenados en cliente (mejor usar cookies seguras).
- Autorizar rutas según role:
  - Admin: gestión completa
  - Staff: ver/gestionar pedidos, mesas
  - Client: crear pedidos, ver historial, reservar

Buenas prácticas:
- Hashear passwords con bcrypt (cost >= 10).
- Limitar intentos de login.
- Usar HTTPS en producción.

---

## 10. Tests, CI y calidad
Tests sugeridos:
- Unit tests para servicios/ lógica de negocio.
- Integration tests para endpoints (ej. Jest + Supertest).
- E2E tests (opcional) con Cypress.

Ejemplo comandos:
```bash
npm run test
npm run test:watch
```

CI (GitHub Actions) — flujo mínimo:
- Ejecutar linters (ESLint / Prettier)
- Ejecutar tests
- Construir imagen Docker (opcional)
- Publicar artefactos / desplegar a staging

Ejemplo de job simple (GitHub Actions):
- checkout
- setup Node
- npm install
- npm test

---

## 11. Docker & despliegue

Ejemplo docker-compose (esqueleto):
```yaml
version: "3.8"
services:
  db:
    image: postgres:14
    environment:
      POSTGRES_DB: restaurant
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - db_data:/var/lib/postgresql/data
  backend:
    build: ./backend
    env_file:
      - ./backend/.env
    ports:
      - "3000:3000"
    depends_on:
      - db
  frontend:
    build: ./frontend
    ports:
      - "5173:5173"
    depends_on:
      - backend

volumes:
  db_data:
```

Despliegue (opciones):
- Docker container en VPS / Docker Swarm
- Kubernetes (GKE / EKS / AKS)
- Platform as a Service: Heroku, Render, Fly.io (ajustar configuración)
- Usar CI para construir imágenes y desplegar a registry (Docker Hub, GitHub Packages, ECR)

---

## 12. Contribuir
Guía rápida:
1. Fork y crear rama feature/bugfix: git checkout -b feature/nombre-corto
2. Mantener commits pequeños y claros.
3. Ejecutar tests localmente antes de PR.
4. Abrir Pull Request contra main/develop con descripción y pasos para reproducir.
5. Incluir screenshots o logs si aplica.

Requisitos para PR:
- Tests que cubran la funcionalidad añadida o modificada.
- Linter pasado (ESLint/Prettier).
- Documentación actualizada si hay cambios en API o DB.

Plantilla de issues y PRs (recomendado) en .github/ISSUE_TEMPLATE/ y PULL_REQUEST_TEMPLATE.md

---

## 13. Roadmap (sugerido)
Prioridades para próximas iteraciones:
- Autenticación social (Google, Apple)
- Notificaciones en tiempo real (WebSockets)
- Integración con pasarelas de pago
- Módulo de facturación e informes
- Multi-idioma (i18n)

---

## 14. Troubleshooting (problemas comunes)
- "Error: connection refused" -> comprobar que PostgreSQL está arriba y variables de entorno DB correctas.
- Migrations no detectadas -> revisar carpeta migrations y comando usado; verificar conexión a la DB.
- Tokens inválidos -> revisar secrets y hora del servidor (timezone).

Logs útiles:
- backend logs (stdout/stderr)
- docker logs <container>

---

## 15. Contacto y mantenimiento
- Mantenedor principal: <nombre o usuario del repo>
- Canales: Issues del repo (usar plantillas), PRs para cambios.
- En caso de emergencia: crear issue con etiqueta "bug" y "high priority".

---

## 16. Licencia
Añadir la licencia del proyecto (MIT, Apache-2.0, etc.). Archivo recomendado: LICENSE.md en la raíz del repo.

---

## Anexos — Ejemplos útiles

Ejemplo de script para seed (Node):
```js
// scripts/seed.js (esquema genérico)
const db = require('./models');
async function seed() {
  await db.sequelize.sync({ force: true });
  await db.User.create({ name: 'Admin', email: 'admin@example.com', password: '...' , role: 'admin' });
  // ...
  console.log('Seed complete');
  process.exit(0);
}
seed();
```

Checklist antes de lanzar a producción:
- [ ] Tests con cobertura mínima
- [ ] Revisiones de seguridad básicas (dependabot, npm audit)
- [ ] Logs y métricas configuradas
- [ ] Backups de DB automatizados
- [ ] HTTPS y headers de seguridad (HSTS, CORS, CSP)

---
