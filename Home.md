# Restaurant System — Wiki

Bienvenido/a/e a la wiki del proyecto **Restaurant System**.

---

## Índice
1. Resumen del proyecto  
2. Objetivos y alcance  
3. Stack tecnológico  
4. Estructura del repositorio  
5. Instalación y ejecución local  
6. Base de datos: modelo y migraciones  
7. API — Endpoints principales  
8. Frontend (Cliente de escritorio)  
9. Autenticación y autorización  
10. Tests, CI y calidad  
11. Docker y despliegue  
12. Contribuir  
13. Troubleshooting  
14. Contacto y mantenimiento  
15. Licencia  

---

## 1. Resumen del proyecto

**Restaurant System** es una aplicación diseñada para gestionar las operaciones esenciales de un restaurante, centrándose principalmente en:
- Gestión de la carta: actualización de productos (bebidas, aperitivos y platos principales) y precios.
- Autenticación básica del personal (cajeros / administradores).
- Toma de pedidos y facturación básica (generación de cuentas y recibos).

El proyecto sigue una **arquitectura de tres capas**, lo que favorece la escalabilidad, el mantenimiento y la separación de responsabilidades:

- **Middleware REST (Spring Boot)**  
  Gestiona la lógica de negocio, la persistencia y el acceso seguro a la base de datos.

- **Cliente de escritorio (Java Swing)**  
  Proporciona una interfaz gráfica destinada al personal del restaurante para la gestión de productos y la operación diaria.

- **Comunicación JSON (Jackson)**  
  Permite la serialización y deserialización de objetos entre cliente y servidor mediante una API RESTful.

---

## 2. Objetivos y alcance

### Alcance funcional actual
- Arquitectura basada en **MVC**.
- CRUD completo para:
  - Bebidas
  - Aperitivos
  - Platos principales
  - Cajeros
- Autenticación de usuarios.
- Gestión básica de precios y productos.
- Interfaz gráfica sencilla separada por roles.
- Base de datos relacional.
- Cobro de cuentas y expedición de recibos.

### Fuera de alcance (actualmente)
- Gestión avanzada de pedidos y control de stock.
- Roles y permisos avanzados.
- Seguridad basada en tokens (JWT, OAuth).
- Despliegue productivo en la nube.
- Histórico de facturación.
---

## 3. Stack tecnológico
El proyecto se apoya en una arquitectura orientada a servicios con el siguiente stack:
### Backend (Middleware)
- Lenguaje: Java
- Framework: Spring Boot
- API: RESTful (JSON)
- ORM: Spring Data JPA (Hibernate)
- Base de datos: MySQL
- Serialización: Jackson
- Build: Maven
- Tests: JUnit 5

### Frontend
- Tipo: Aplicación de escritorio
- Tecnología: Java Swing

### Infraestructura
- Contenedores: Docker
- Orquestación local: Docker Compose

---

## 4. Estructura del repositorio
La organización del repositorio refleja la separación entre cliente y servidor.

### Módulos principales

| Directorio | Contenido | Función |
|----------|----------|--------|
| `server` | Middleware REST (Spring Boot) | Lógica de negocio y persistencia |
| `src` | Cliente Java Swing | Interfaz gráfica y cliente HTTP |
| `db` | `init.sql` | Inicialización de la base de datos |
| `Docs` | Diagramas y documentación | Documentación técnica |

---

### Módulo `server` (Backend)

| Subdirectorio | Función |
|--------------|--------|
| `controller` | Controladores REST (`/api/*`) |
| `model` | Entidades JPA |
| `repo` | Repositorios Spring Data |

---

### Módulo `src` (Cliente)

| Subdirectorio | Función |
|--------------|--------|
| `app` | Lógica de UI y control de eventos |
| `middleware` | Cliente HTTP (`ApiClient`) |
| `resources/ui` | Formularios y recursos gráficos |

---

## 5. Instalación y ejecución local

El proyecto utiliza **Docker Compose** para la base de datos y **Maven** para los servicios Java.

### Requisitos
- JDK 17 o superior
- Maven 3.x
- Git
- Docker y Docker Compose

---

### Clonar el repositorio
```bash
git clone https://github.com/alu0101132617/restaurant-system.git
cd restaurant-system

## 6. Base de datos: modelo y migraciones

La persistencia de datos se gestiona mediante **Spring Data JPA** (Hibernate) sobre una base de datos **MySQL**, evitando la necesidad de escribir consultas SQL directamente en el código del backend.

### Modelo de entidades

El modelo actual está orientado a la gestión del menú y a la autenticación básica del personal del restaurante.

| Entidad | Campos principales | Descripción |
|-------|------------------|-------------|
| `Drink` | `drinksId`, `itemDrinks`, `drinksPrice` | Representa las bebidas disponibles en la carta |
| `Appetizer` | `appetizersId`, `itemAppetizers`, `appetizersPrice` | Representa los aperitivos |
| `MainCourse` | `mainCourseId`, `itemMainCourse`, `mainCoursePrice` | Representa los platos principales |
| `Cashier` | `id`, `name` | Representa al personal (cajeros / administradores) |

### Migraciones y esquema

- La inicialización de la base de datos se realiza mediante el archivo `db/init.sql`
- Dicho archivo define:
  - La estructura inicial de las tablas (DDL)
  - Datos de ejemplo o datos semilla (DML), si aplica
- No se utilizan herramientas de versionado de esquema como Flyway o Liquibase
- La ejecución del script se realiza automáticamente al levantar el contenedor MySQL con Docker Compose

---

## 7. API — Endpoints principales

La API REST está implementada con **Spring Boot** y se expone en la siguiente URL base:
http://localhost:8080/api


### Autenticación y personal

| Endpoint | Método | Descripción |
|--------|--------|------------|
| `/login` | POST | Autenticación básica de cajeros mediante nombre |
| `/cashiers` | GET, POST | Listado y creación de cuentas de cajero |
| `/cashiers/{id}` | PUT, DELETE | Actualización o eliminación de un cajero |

### Gestión de productos (menú)

CRUD completo para cada tipo de producto:

- Bebidas: `/drinks`
- Aperitivos: `/appetizers`
- Platos principales: `/maincourses`

Cada recurso admite los métodos:
- `GET` (listar u obtener por ID)
- `POST` (crear)
- `PUT` (actualizar)
- `DELETE` (eliminar)

---

## 8. Frontend (Cliente de escritorio)

El frontend es una aplicación de escritorio desarrollada en **Java Swing**, diseñada para ser ligera y fácil de usar por el personal del restaurante.

### Pantallas principales

- `Login`: pantalla de acceso
- `Frame1`: menú principal y toma de pedidos
- `adminProducts`: gestión de artículos y precios

### Comunicación con el backend

- Protocolo: HTTP/REST
- Cliente HTTP: `java.net.http.HttpClient`
- Serialización/deserialización de datos: Jackson
- La lógica de comunicación está centralizada en la clase `ApiClient`

---

## 9. Autenticación y autorización

- Autenticación básica basada en la validación del usuario
- Roles simples:
  - **Admin**
  - **Cajero**
- La autorización se gestiona a nivel de interfaz
- Seguridad avanzada (JWT, OAuth, cifrado de contraseñas) pendiente de implementación

---

## 10. Tests, CI y calidad

- Tests unitarios implementados con **JUnit 5**
- Uso de **Spring Boot Test** para pruebas de integración
- Se testean principalmente:
  - Repositorios
  - Controladores
  - Lógica de negocio
- No existe actualmente una pipeline de CI automatizada

---

## 11. Docker y despliegue

- MySQL se ejecuta dentro de un contenedor Docker
- El archivo `docker-compose.yml` define el servicio de base de datos
- El backend y el frontend se ejecutan mediante Maven
- El despliegue está pensado para entornos locales o académicos

---

## 12. Contribuir

Para contribuir al proyecto:

1. Crear una rama:
   ```bash
   git checkout -b feature/<nombre>
2. Mantener commits pequeños y descriptivos  
3. Ejecutar los tests antes de abrir un Pull Request  
4. Actualizar la documentación si se modifica la API o el modelo de datos

---

## 13. Troubleshooting

Problemas comunes y posibles soluciones:

- **Connection refused**
  - Verificar que la base de datos MySQL esté en ejecución
  - Comprobar la configuración de conexión y las variables de entorno

- **La API no responde**
  - Asegurarse de que el backend esté activo y escuchando en el puerto `8080`

- **Errores de base de datos**
  - Revisar el archivo `db/init.sql`
  - Consultar los logs del contenedor correspondiente:
    ```bash
    docker logs <nombre_contenedor>
    ```

---

## 14. Contacto y mantenimiento

El mantenimiento del proyecto se gestiona mediante:
- Issues del repositorio
- Pull Requests

---

## 15. Licencia

La licencia del proyecto está pendiente de definir.  
Archivo recomendado: `LICENSE.md`

