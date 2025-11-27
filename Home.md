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

| Parámetro | Valor Típico | Ubicación | Descripción |
| :--- | :--- | :--- | :--- |
| `SERVER_PORT` | `8080` | `application.properties` | Puerto de escucha de la API. |
| `DATABASE_URL` | `jdbc:mysql://mysql:3306/project3` | `application.properties` | URL interna de Docker para la BBDD. |
| **`BASE_URL_CLIENTE`** | `http://localhost:8080` | `ApiClient.java` | **IMPORTANTE:** URL utilizada por el Cliente Swing para conectar. |

---

## 6. Base de datos: modelo y migraciones

El acceso a la base de datos se gestiona a través de **Spring Data JPA** (Hibernate), eliminando la necesidad de escribir *queries* SQL directas en el código del servidor.

### Modelo de Entidades (Actual)

El modelo actual se centra en el inventario y la autenticación básica del personal. Las entidades se mapean a tablas en **MySQL**.

| Entidad (JPA Model) | Campos Clave | Rol |
| :--- | :--- | :--- |
| **`Drink`** | `drinksId`, `itemDrinks`, `drinksPrice` | Inventario de Bebidas. |
| **`Appetizer`** | `appetizersId`, `itemAppetizers`, `appetizersPrice` | Inventario de Aperitivos. |
| **`MainCourse`** | `mainCourseId`, `itemMainCourse`, `mainCoursePrice` | Inventario de Platos Principales. |
| **`Cashier`** | `id`, `name` | Autenticación del personal (Cajeros). |

### Migraciones y Esquema

En este proyecto, las migraciones se gestionan mediante el archivo **`db/init.sql`** ejecutado por Docker Compose, que define el esquema inicial (DDL) y posiblemente datos semilla (DML).

* **Proveedor:** MySQL
* **Archivos:** El esquema y los datos iniciales se definen en el script `db/init.sql`.
* **Comandos de migración típicos (No aplica):** No se utilizan herramientas como Flyway o Liquibase; la inicialización se realiza directamente a través de Docker y el archivo `init.sql`.
---

## 7. API — Endpoints principales (Referencia REST)

La API (Middleware Spring Boot) opera en `http://localhost:8080/api/` y gestiona las operaciones de inventario y autenticación de personal.

### Autenticación y Personal (Cajeros)

| Recurso | Método | Descripción | Uso en el Cliente |
| :--- | :--- | :--- | :--- |
| `/api/login` | **POST** | Verifica la existencia del **Cajero** por nombre y gestiona el acceso. | `Login.java` |
| `/api/cashiers` | `GET` / `POST` | **Administración** de las cuentas de Cajero (CRUD). | Sólo para la gestión interna de Administradores. |
| `/api/cashiers/{id}` | `PUT` / `DELETE` | Actualizar o eliminar una cuenta de Cajero. | - |

### Gestión de Ítems (Productos del Menú)

El sistema soporta un CRUD completo para las tres categorías principales del menú.

| Recurso | Método | Descripción | Uso Principal |
| :--- | :--- | :--- | :--- |
| `/api/drinks` | `GET` / `POST` | Obtener listado o crear una nueva Bebida. | `adminProducts.java` / `Frame1.java` |
| `/api/drinks/{id}` | `GET` / `PUT` / `DELETE` | Leer, actualizar o eliminar una Bebida específica. | `adminProducts.java` |
| `/api/appetizers` | `GET` / `POST` | Obtener listado o crear un nuevo Aperitivo. | `adminProducts.java` / `Frame1.java` |
| `/api/appetizers/{id}` | `GET` / `PUT` / `DELETE` | Leer, actualizar o eliminar un Aperitivo específico. | `adminProducts.java` |
| `/api/maincourses` | `GET` / `POST` | Obtener listado o crear un nuevo Plato Principal. | `adminProducts.java` / `Frame1.java` |
| `/api/maincourses/{id}` | `GET` / `PUT` / `DELETE` | Leer, actualizar o eliminar un Plato Principal. | `adminProducts.java` |

### Documentación de la API

La documentación se puede generar automáticamente utilizando las herramientas de Spring Boot:

* **Herramienta Sugerida:** Mantener **OpenAPI/Swagger** para que la API esté siempre documentada.
* **Archivo Sugerido:** Generar `backend/docs/openapi.yaml` o `backend/swagger.json`.
---

## ## 8. Frontend

El *frontend* es una aplicación de escritorio desarrollada en **Java Swing** y está diseñado para ser ligero, con interfaces separadas por rol.

### Estructura de Vistas (Pantallas)

Las "rutas" en esta aplicación de escritorio están gestionadas mediante la visibilidad de ventanas (`JFrame`):

* **Acceso:** `Login` (Punto de entrada).
* **Principal:** `AdminLogin` / `Cashier` (Menú principal según el rol).
* **Gestión:** `adminProducts` (Gestión de precios y artículos).
* **Operación:** `Frame1` (Toma de pedidos / Menú).

### Roles y Permisos

Los permisos y la navegación están controlados por el rol de usuario autenticado:

* **Admin:** Acceso a `adminProducts` (CRUD de precios) y `Frame1` (Menú).
* **Cajero:** Acceso a `Frame1` (Menú) y `Info` (Acerca de).

### Comunicación con el Backend

* **Protocolo:** La comunicación se realiza mediante **HTTP/REST**.
* **Mecanismo:** Se utiliza la clase **`ApiClient.java`** (basada en el `java.net.http.HttpClient`) para la comunicación.
* **Datos:** Los datos se transfieren como **objetos tipados** (`Drink`, `Appetizer`) gracias a la serialización/deserialización de **Jackson**.
* **Autorización:** (Pendiente de implementación segura). Actualmente, el cliente confía en la API tras la autenticación inicial.

### Principio de Diseño

La separación del *frontend* y el *backend* se logra mediante el uso de **módulos de Maven independientes** (`server` y `src`), cumpliendo con la recomendación de diseño.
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
