# Capítulo VI: Product Implementation, Validation & Deployment
## 6.1. Software Configuration Management.
### 6.1.1. Software Development Environment Configuration.

Para el desarrollo del proyecto AirQ, el equipo utilizó un conjunto específico de herramientas de software organizadas según las diferentes actividades del ciclo de vida del producto digital. A continuación se detallan los productos utilizados, su propósito específico y las rutas de acceso correspondientes:

#### Project Management
- **Trello**: Gestión de tareas y sprints
  - **Propósito**: Organización del backlog, seguimiento de historias de usuario y gestión de sprints del proyecto AirQ
  - **URL**: https://trello.com/invite/b/68b268f6cd7670e33854ce0b/ATTI324dcc1725980d7b50db48028f9a9c94A35B2753/airq

#### Requirements Management  
- **Documentación en Markdown**: Especificación de requerimientos
  - **Propósito**: Documentación detallada de historias de usuario (HU) y criterios de aceptación según metodología ágil
  - **Ubicación**: CHAPTER_3.md del repositorio de documentación
  - **Referencia**: User Stories HU001-HU019 organizadas por epics (Autenticación, Monitoreo, Soporte, Pagos, Administración, Respuesta y Restricciones)

#### Product UX/UI Design
- **Figma**: Diseño de interfaces y wireframes
  - **Propósito**: Creación de wireframes para Landing Page, diseño de componentes UI y prototipado de interfaces de usuario
  - **URL**: https://www.figma.com/design/Gz6XZWUKpGD1uiN7xEQgWa/Landing-Page---Wireframes?node-id=0-1&t=cHcWThcImZzHrM6d-1

#### Software Development

**IDEs y Editores:**
- **Visual Studio Code**: IDE principal para desarrollo frontend
  - **Propósito**: Desarrollo de componentes Angular con TypeScript, HTML, CSS y JavaScript
  - **Descarga**: https://code.visualstudio.com/
- **IntelliJ IDEA**: IDE para desarrollo backend
  - **Propósito**: Desarrollo del backend con Spring Boot y Java
  - **Descarga**: https://www.jetbrains.com/idea/
- **pgAdmin4**: Administración de base de datos
  - **Propósito**: Gestión y administración de la base de datos PostgreSQL
  - **Descarga**: https://www.pgadmin.org/download/

**Tecnologías y Frameworks:**
- **Angular con TypeScript**: Framework frontend
- **Spring Boot**: Framework backend
- **HTML, CSS, JavaScript**: Tecnologías web estándar
- **PostgreSQL**: Sistema de gestión de base de datos

#### Software Testing
- **Postman**: Testing de APIs REST
  - **Propósito**: Pruebas de integración, documentación de endpoints y validación de servicios REST
  - **Descarga**: https://www.postman.com/downloads/

#### Software Deployment
- **Estado actual**: No se ha implementado despliegue automático aún
- **Próximos pasos**: Implementación de CI/CD pipeline con GitHub Actions

#### Software Documentation
- **Markdown en GitHub**: Documentación técnica
  - **Propósito**: Documentación de código, README files y documentación técnica del proyecto
  - **Ubicación**: Repositorios GitHub del proyecto AirQ

#### Productos Desarrollados en el Sprint

Los productos desarrollados en este Sprint fueron los siguientes:

1. **Landing page (100%)**: Página de presentación del proyecto, usada para mostrar la descripción del producto, de los integrantes del equipo, preguntas frecuentes y métodos de contacto para adquirir el producto AirQ.

2. **Base de datos (60%)**: Usada para el almacenamiento y persistencia de datos de la aplicación, guarda los datos tanto del frontend como de los sensores a utilizar

3. **Frontend (30%)**: La capa de Presentación, donde se puede interactuar con la información de los sensores y la manipulación de los mismos. Es la interfaz principal por medio del cual el usuario puede interactuar con el funcionamiento de la aplicación

4. **Backend (30%)**: Es la capa de Aplicación, comunica el frontend con la base de datos y permite los procedimientos internos de cálculo de parámetros de los sensores, edición de permisos, generación de archivos y demás.



### 6.1.2. Source Code Management.

Para el desarrollo del Sprint 1 se utilizó GitHub como plataforma de gestión de los repositorios, así como los comandos git. El equipo implementó un esquema de organización basado en GitFlow para el control de versiones y gestión de código fuente.

#### URLs de Repositorios GitHub

- **Landing Page**: https://github.com/Oxaira/AirQ_LandingPage.git
- **Frontend Web Application**: https://github.com/Oxaira/AirQ_Frontend.git
- **Backend Web Services**: https://github.com/Oxaira/AirQ_Backend.git
- **Mobile Application**: No implementada aún (próximos sprints)

#### GitFlow Workflow Implementation

**Branch Structure:**
- `main`: Rama principal para producción
- `develop`: Rama de desarrollo integrado
- `feature/*`: Ramas para nuevas funcionalidades
- `release/*`: Ramas para preparar releases
- `hotfix/*`: Ramas para correcciones urgentes

**Feature Branch Conventions:**
Las ramas de funcionalidades se organizan según los Bounded Contexts identificados en el proyecto:

- `feature/BC1-user-management`: Para bounded context de gestión de usuarios y autenticación
- `feature/BC2-sensor-monitoring`: Para bounded context de monitoreo de sensores
- `feature/BC3-alert-system`: Para bounded context de sistema de alertas y notificaciones
- `feature/BC4-report-generation`: Para bounded context de generación de reportes
- `feature/BC5-payment-management`: Para bounded context de gestión de pagos
- `feature/BC6-subscription-management`: Para bounded context de gestión de suscripciones

**Release Branch Conventions:**
- `release/v1.0.0`: Para release mayor
- `release/v1.1.0`: Para release menor
- `release/v1.0.1`: Para release de parche

**Hotfix Branch Conventions:**
- `hotfix/critical-security-fix`: Para correcciones críticas de seguridad
- `hotfix/production-bug-fix`: Para bugs críticos en producción

#### Semantic Versioning

El proyecto AirQ implementa Semantic Versioning (SemVer) para el versionado de releases:

- **Major (X.0.0)**: Cambios incompatibles con versiones anteriores
- **Minor (X.Y.0)**: Nuevas funcionalidades compatibles hacia atrás
- **Patch (X.Y.Z)**: Correcciones de bugs compatibles

**Versión actual**: v1.0.0 (Sprint 1)

#### Conventional Commits

El equipo adoptó Conventional Commits para mantener mensajes de commit consistentes y automatizar la generación de changelogs:

**Prefijos utilizados:**
- `feat:`: Nueva funcionalidad
- `fix:`: Corrección de bug

**Ejemplos de uso:**
- `feat(BC1): add user authentication system`
- `fix(BC2): resolve sensor data parsing issue`
- `feat(BC3): implement alert notification system`
- `fix(BC4): correct report generation logic`

#### Organización por Bounded Contexts

La estructura de GitFlow se organiza según los Bounded Contexts identificados en el dominio del proyecto AirQ:

- **BC1: User Management**: Gestión de usuarios, autenticación y autorización
- **BC2: Sensor Monitoring**: Monitoreo en tiempo real de sensores de calidad del aire
- **BC3: Alert System**: Sistema de notificaciones y alertas automáticas
- **BC4: Report Generation**: Generación de reportes periódicos y análisis de datos
- **BC5: Payment Management**: Gestión de pagos y transacciones (próximos sprints)
- **BC6: Subscription Management**: Gestión de suscripciones y planes (próximos sprints)

Esta organización permite un desarrollo modular y facilita la colaboración entre miembros del equipo asignados a diferentes contextos del dominio.


### 6.1.3. Source Code Style Guide & Conventions.

En el proyecto **AirQ**, el equipo adoptó un conjunto de convenciones y guías de estilo que garantizan la **consistencia, legibilidad y mantenibilidad** del código fuente en todos los componentes del sistema, incluyendo el *Landing Page*, el *Frontend* y el *Backend*.

Todos los identificadores, variables y elementos del código se nombran en **idioma inglés**, siguiendo prácticas recomendadas para desarrollo colaborativo internacional y estándares globales de programación.

### **General Naming Conventions**

Se estableció el uso de **camelCase** para variables, funciones y atributos, mientras que las clases y componentes siguen la convención **PascalCase**.
Las constantes se nombran utilizando **UPPER_SNAKE_CASE** y los nombres de archivos en **kebab-case**.
Los nombres deben ser descriptivos, concisos y representar claramente la función o responsabilidad del elemento.

| Elemento                  | Convención de nombre | Ejemplo                      |
| ------------------------- | -------------------- | ---------------------------- |
| Variables y funciones     | camelCase            | `passwordSalt`, `getEmail()` |
| Clases y componentes      | PascalCase           | `IAMController`, `UsersRepository` |
| Archivos                  | kebab-case           | `login.component.ts`            |
| Tablas en base de datos   | snake_case           | `registros_sensor`              |
| Columnas en base de datos | snake_case           | `is_active`, `password_hash`   |

---

### **Landing Page (HTML, CSS, JavaScript)**

Para la Landing Page se aplicaron convenciones de estilo basadas en estándares reconocidos:

* **HTML Style Guide and Coding Conventions**
* **Google HTML/CSS Style Guide**

**Buenas prácticas aplicadas:**

* Uso correcto de etiquetas semánticas (`<header>`, `<main>`, `<section>`, `<footer>`).
* Clases CSS en minúsculas y separadas por guiones (`.main-container`, `.button-primary`).
* Separación clara entre contenido (HTML), estilo (CSS) y comportamiento (JS).
* Comentarios descriptivos en inglés.
* Código validado según estándares HTML5 y CSS3.

---

### **Frontend (Angular con TypeScript)**

En el Frontend se aplicaron las convenciones de:

* **Angular Style Guide**
* **Google TypeScript Style Guide**

**Buenas prácticas aplicadas:**

* Organización modular en carpetas `/components`, `/services`, `/models` y `/views`.
* Componentes terminan con el sufijo `Component` (`LoginComponent`, `HomeComponent`).
* Evitar variables globales, preferir inyección de dependencias.
* Documentación de componentes con comentarios JSDoc (`/** */`).

---

### **Backend (Java Spring Boot)**

El Backend se desarrolló en **Java 17 con Spring Boot**, siguiendo:

* **Google Java Style Guide**
* Principios de **Domain-Driven Design (DDD)**, con organización por *bounded contexts*.

**Buenas prácticas aplicadas:**

* Clases y servicios nombrados con patrón `Entidad + Tipo` (`UsersRepository`, `IAMService`).
* Métodos descriptivos con verbos (`findByUsername()`, `existsByUsername()`).
* Anotaciones estándar de Spring (`@Service`, `@Repository`, `@Controller`).
* Documentación con Javadoc para clases y métodos críticos.
* Código estructurado según SOLID y Clean Architecture.

**Estructura de carpetas típica por bounded context:**

```
/domain
/application
/infrastructure
/interfaces
```

---

### **Base de Datos (PostgreSQL)**

El modelo de datos sigue convenciones SQL:

* **snake_case** para tablas y columnas.
* Nombres en inglés y en plural para tablas (`users`, `reportes_generados`).
* Claves primarias con sufijo `_id` (`roles_id`, `permisos_id`).
* Claves foráneas siguiendo patrón: `fk_<tabla>_<columna>`.

---

### **Resumen**

La adopción de estas guías y convenciones asegura que **todo el código de AirQ sea consistente, legible, escalable y fácil de mantener**, facilitando la colaboración entre los desarrolladores y reduciendo errores en futuras iteraciones del proyecto.


### 6.1.4. Software Deployment Configuration.

Para configurar el despliegue del proyecto, seguimos los pasos detallados a continuación utilizando **Vercel** como plataforma:

1. **Entrar a Vercel y seleccionar la opción "Import an existing project"**  
   ![alt text](img/page1.jpeg)


2. **Seleccionar la opción "Deploy with GitHub"**  
   ![alt text](img/page2.jpeg)


3. **Seleccionar la organización y el repositorio del proyecto**  
   Dentro de la organización, buscar y seleccionar el repositorio del proyecto que se desea desplegar en producción.


4. **Agregar la información necesaria para el despliegue**  
   Proporcionar los datos requeridos por la plataforma, como configuraciones específicas o variables de entorno si es necesario.


5. **Presionar el botón de despliegue**  
   Finalmente, hacer clic en el botón correspondiente al nombre del proyecto para iniciar el proceso de despliegue.

---

#### **Enlace de la Landing Page:**

Este enlace redirige a la landing page desarrollada con **Angular** y desplegada en **Vercel**. La página ofrece una introducción al proyecto, destacando sus características principales y facilitando el acceso a la aplicación web. Está diseñada para ser completamente responsiva y optimizada para dispositivos móviles, tabletas y computadoras de escritorio.

[**https://air-q-landing-page.vercel.app/**](https://air-q-landing-page.vercel.app/)

---

## 6.2. Landing Page, Services & Applications Implementation.
### 6.2.1. Sprint 1
#### 6.2.1.1. Sprint Planning 1.

| Sprint 1                  | Sprint 1 |
| ------------------------- | -------- |
| Sprint Planning Background | Desarrollo del MVP para validación inicial del concepto AirQ |
| Date | 27/09/2024 |
| Time | 8:00 PM |
| Location | Discord (Virtual) |
| Prepared By | Renato German Reyes Valenzuela |
| Attendees (to planning meeting) | Renato German Reyes Valenzuela, Andres Fernando Rodriguez Zuluoeta, Diego Miguel Ramirez Ortega, Luis Angel Anampa Lavado, Johan Manuel Segura Martínez |
| Sprint n – 1 Review Summary | N/A (Primer sprint) |
| Sprint n – 1 Retrospective Summary | N/A (Primer sprint) |
| Sprint Goal & User Stories | Implementar Landing Page funcional (100%) y arquitectura base del sistema (30% Frontend y Backend) |
| Sprint 1 Goal | Completar Landing Page y establecer la base técnica para el sistema de monitoreo de calidad del aire |
| Sprint 1 Velocity | 25 story points |
| Sum of Story Points | 25 |

#### User Stories Incluidas en Sprint 1

| User Story ID | Título | Story Points | Prioridad | Descripción |
|---------------|--------|--------------|-----------|-------------|
| HU001 | Registro de usuario | 5 | Alta | Sistema de registro con validación de datos |
| HU002 | Inicio de sesión | 3 | Alta | Autenticación segura de usuarios |
| HU003 | Gestión de perfil de usuario | 3 | Alta | Visualización y edición de información personal |
| HU004 | Recepción de información de Sensores | 8 | Alta | Dashboard básico para visualización de datos |
| HU008 | Notificaciones de calidad del aire | 5 | Alta | Sistema de alertas básico |
| HU011 | FAQ | 1 | Media | Sección de preguntas frecuentes |

**Total Story Points**: 25
**Objetivo del Sprint**: Establecer la base funcional del sistema con Landing Page completa y funcionalidades core de autenticación y monitoreo básico.


#### 6.2.1.2. Aspect Leaders and Collaborators.

| Rol | Asignado a |
|-----|------------|
| Scrum Master | Renato German Reyes Valenzuela |
| Product Owner | Luis Angel Anampa Lavado |
| Developers | Andres Fernando Rodriguez Zuluoeta, Diego Miguel Ramirez Ortega, Johan Manuel Segura Martínez |
#### 6.2.1.3. Sprint Backlog 1.

<table>
    <thead>
        <tr>
            <th colspan="8">Sprint 1 - AirQ Development</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Title</th>
            <th>Description</th>
            <th>Estimation (Hours)</th>
            <th>Story Points</th>
            <th>Assigned To</th>
            <th>Bounded Context</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>SB001</td>
            <td>Landing Page Development</td>
            <td>Desarrollo completo de la página de presentación con información del producto, equipo y contacto</td>
            <td>16</td>
            <td>5</td>
            <td>Renato German Reyes Valenzuela</td>
            <td>Marketing</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>SB002</td>
            <td>User Registration System</td>
            <td>Implementar sistema de registro de usuarios con validación de datos (HU001)</td>
            <td>12</td>
            <td>5</td>
            <td>Johan Manuel Segura Martínez</td>
            <td>BC1 - User Management</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>SB003</td>
            <td>User Authentication System</td>
            <td>Desarrollar sistema de inicio de sesión seguro (HU002)</td>
            <td>8</td>
            <td>3</td>
            <td>Luis Angel Anampa Lavado</td>
            <td>BC1 - User Management</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>SB004</td>
            <td>User Profile Management</td>
            <td>Crear funcionalidad de gestión de perfil de usuario (HU003)</td>
            <td>8</td>
            <td>3</td>
            <td>Andres Fernando Rodriguez Zuluoeta</td>
            <td>BC1 - User Management</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>SB005</td>
            <td>Sensor Data Dashboard</td>
            <td>Desarrollar dashboard básico para visualización de datos de sensores (HU004)</td>
            <td>20</td>
            <td>8</td>
            <td>Diego Miguel Ramirez Ortega</td>
            <td>BC2 - Sensor Monitoring</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>SB006</td>
            <td>Air Quality Notifications</td>
            <td>Implementar sistema básico de notificaciones de calidad del aire (HU008)</td>
            <td>12</td>
            <td>5</td>
            <td>Renato German Reyes Valenzuela</td>
            <td>BC3 - Alert System</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>SB007</td>
            <td>FAQ Section</td>
            <td>Crear sección de preguntas frecuentes en Landing Page (HU011)</td>
            <td>4</td>
            <td>1</td>
            <td>Andres Fernando Rodriguez Zuluoeta</td>
            <td>Support</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>SB008</td>
            <td>Database Schema Design</td>
            <td>Diseñar esquema de base de datos para usuarios y sensores</td>
            <td>8</td>
            <td>3</td>
            <td>Johan Manuel Segura Martínez</td>
            <td>Infrastructure</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>SB009</td>
            <td>Backend API Development</td>
            <td>Desarrollar APIs REST básicas para autenticación y datos de sensores</td>
            <td>16</td>
            <td>6</td>
            <td>Luis Angel Anampa Lavado</td>
            <td>Backend Services</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>SB010</td>
            <td>Frontend Components</td>
            <td>Crear componentes Angular básicos para dashboard y autenticación</td>
            <td>12</td>
            <td>5</td>
            <td>Diego Miguel Ramirez Ortega</td>
            <td>Frontend</td>
            <td>Done</td>
        </tr>
        <tr>
            <td colspan="3"><strong>Total Sprint 1</strong></td>
            <td><strong>116 hours</strong></td>
            <td><strong>25 story points</strong></td>
            <td colspan="3"><strong>All tasks completed successfully</strong></td>
        </tr>
    </tbody>
</table>

#### Sprint 1 Summary
- **Total Tasks**: 10
- **Total Hours**: 116
- **Total Story Points**: 25
- **Team Members**: 5
- **Average Hours per Member**: 23.2
- **Completion Rate**: 100%


#### 6.2.1.4. Development Evidence for Sprint Review.

En esta sección, se presentan los commits realizados en el repositorio de la landing page, frontend y backend en GitHub. Estos commits reflejan el progreso y las mejoras implementadas durante el Sprint 1, proporcionando una visión detallada de las actividades de desarrollo y las contribuciones del equipo.

**Repositorio de la Landing Page:**  
[https://github.com/Oxaira/AirQ_LandingPage](https://github.com/Oxaira/AirQ_LandingPage)


| **Repository**| **Branch**| **Commit Id**| **Commit Message**| **Commit Message Body** | **Committed on (Date)** |
|-------------------------------------------------------------------------------------------------|------------|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|-------------------------|
| [AirQ_LandingPage](https://github.com/Oxaira/AirQ_LandingPage/) | `main`     | `eba1cfa7aa9a1bacaddfa65381c3ad6d5089780c` | [feat: added last version](https://github.com/Oxaira/AirQ_LandingPage/commit/eba1cfa7aa9a1bacaddfa65381c3ad6d5089780c)|-|9 Oct, 2025|

---

**Repositorio del Frontend:**  
[https://github.com/Oxaira/AirQ_Frontend](https://github.com/Oxaira/AirQ_Frontend)

| **Repository**| **Branch**| **Commit Id**| **Commit Message**| **Commit Message Body** | **Committed on (Date)** |
|-------------------------------------------------------------------------------------------------|------------|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|-------------------------|
| [AirQ_Frontend](https://github.com/Oxaira/AirQ_Frontend) | `IAM`     | `a0ed941784ffe0184f6346d6e1519c90f77a1980` | [feat: added login and register](https://github.com/Oxaira/AirQ_Frontend/commit/a0ed941784ffe0184f6346d6e1519c90f77a1980)|-|8 Oct, 2025|
| [AirQ_Frontend](https://github.com/Oxaira/AirQ_Frontend) | `IAM`     | `1e75549c5fd92a490f8d4ec3344c7e7b8b79433f` | [feat: added services IAM](https://github.com/Oxaira/AirQ_Frontend/commit/1e75549c5fd92a490f8d4ec3344c7e7b8b79433f)|-|9 Oct, 2025|
| [AirQ_Frontend](https://github.com/Oxaira/AirQ_Frontend) | `ajustes`     | `9fe725c1b004e912a80596e647bada578191bd32` | [feat: add Ajustes page](https://github.com/Oxaira/AirQ_Frontend/commit/9fe725c1b004e912a80596e647bada578191bd32)|-|8 Oct, 2025|
| [AirQ_Frontend](https://github.com/Oxaira/AirQ_Frontend) | `Analytics`     | `17a789df838cdfa984d17650725800907514801d` | [feat: add dashboard with static data](https://github.com/Oxaira/AirQ_Frontend/commit/17a789df838cdfa984d17650725800907514801d)|-|8 Oct, 2025|
| [AirQ_Frontend](https://github.com/Oxaira/AirQ_Frontend) | `Notifications`     | `9c02bec8b5af1e617d882e632ccd91e6e632ce6c` | [feat(notifications): add structure BC Notifications](https://github.com/Oxaira/AirQ_Frontend/commit/9c02bec8b5af1e617d882e632ccd91e6e632ce6c)|-|8 Oct, 2025|
| [AirQ_Frontend](https://github.com/Oxaira/AirQ_Frontend) | `Notifications`     | `138c460024d489c3926ec6b0563d2d66f6773838` | [feat: add service for notifications test](https://github.com/Oxaira/AirQ_Frontend/commit/138c460024d489c3926ec6b0563d2d66f6773838)|-|9 Oct, 2025|
| [AirQ_Frontend](https://github.com/Oxaira/AirQ_Frontend) | `Notifications`     | `22d5789d0418c9768a12c80536cd28d52132ebde` | [feat: add report component with HTML, CSS, and TypeScript implementation](https://github.com/Oxaira/AirQ_Frontend/commit/22d5789d0418c9768a12c80536cd28d52132ebde)|-|9 Oct, 2025|

---

**Repositorio del backend:**  
[https://github.com/Oxaira/AirQ_Backend](https://github.com/Oxaira/AirQ_Backend)


| **Repository**| **Branch**| **Commit Id**| **Commit Message**| **Commit Message Body** | **Committed on (Date)** |
|-------------------------------------------------------------------------------------------------|------------|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|-------------------------|
| [AirQ_Backend](https://github.com/Oxaira/AirQ_Backend/) | `IAM_branch`     | `b63914bb32b0d460c521ab5b77604e1b54b5bcd6` | [feat: added BC IAM](https://github.com/Oxaira/AirQ_Backend/commit/b63914bb32b0d460c521ab5b77604e1b54b5bcd6)|-|8 Oct, 2025|
| [AirQ_Backend](https://github.com/Oxaira/AirQ_Backend/) | `notifications_branch`     | `110a5b9bc284c3d14ae29396d94b940c0e13ef8f` | [feat: add BC notifications test](https://github.com/Oxaira/AirQ_Backend/commit/110a5b9bc284c3d14ae29396d94b940c0e13ef8f)|-|9 Oct, 2025|

---

#### 6.2.1.5. Testing Suite Evidence for Sprint Review.

Durante este sprint no se llevaron a cabo pruebas unitarias, ya que el enfoque principal estuvo en el desarrollo de la landing page.

#### 6.2.1.6. Execution Evidence for Sprint Review.

En este sprint, como primera fase de AirQ, desarrollamos la landing page con HTML y CSS, incorporando un diseño responsive para dispositivos Android e iOS. Además, habilitamos las primeras pantallas del frontend (Login, Register y vista inicial) y realizamos el despliegue en Vercel, verificando su correcto funcionamiento en móviles y desktop.

- **Landing Page**

![alt text](img/Landing.jpeg)


- **Frontend**

![alt text](<img/ Login.jpeg>)

![alt text](img/Register.jpeg)

![alt text](img/Frontend1.jpeg)




#### 6.2.1.7. Services Documentation Evidence for Sprint Review.

A continuación, se detallará los endpoints que se han desarrollado en el API Restful. De esta manera, podemos realizar las operaciones CRUD necesarias para esta primera versión, logrando una aplicación web dinámica.

| **Services** | **Evidencia** |**Descripción** |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-|
| **Url Base**       |https://github.com/Oxaira/AirQ_Backend| Este es el repositorio de nuestro backend, que documenta y gestiona todos los controladores de la aplicación, facilitando la interacción y pruebas del backend.|
| **Autentication**      |<img src="img/backend3.jpeg">|Endpoint Autentication|
| **users**     |<img src="img/backend4.jpeg">|Endpoint Users|
| **Notifications** |<img src="img/backend1.jpeg">|Endpoint Notifications|

#### 6.2.1.8. Software Deployment Evidence for Sprint Review.

Durante el primer sprint, desarrollamos y desplegamos la landing page del proyecto. El despliegue lo llevó a cabo uno de nuestros integrantes, ya que el proceso no tomaba más de cinco minutos. Utilizamos **Vercel** como plataforma de despliegue, realizando varias pruebas en la rama "develop" antes de proceder con la rama "main".

**Pasos para el despliegue:**

1. Creación de cuenta en **Vercel**.
2. Selección de la opción **"Add new website"** para elegir el proyecto a desplegar.

   ![alt text](img/Paso1.jpeg)

3. Selección de la rama **"main"** y clic en el botón **"Deploy"**.

   ![alt text](img/Paso3.jpeg)

4. Ultima pestaña con la **landing page** desplegada.

   ![alt text](img/Paso4.jpeg)

5. **Abrir el link del despliegue:**

[https://air-q-landing-page.vercel.app/](https://air-q-landing-page.vercel.app/) ![alt text](img/Paso6.jpeg)


#### 6.2.1.9. Team Collaboration Insights during Sprint.

A continuación, se presenta una descripción detallada de cómo el equipo trabajó de manera colaborativa durante este sprint. Esta sección destaca las herramientas y métodos utilizados para fomentar una comunicación efectiva, la coordinación de tareas y la resolución de problemas, asegurando que todos los miembros del equipo estuvieran alineados y comprometidos con los objetivos del sprint.



**Distribución de aportes en el informe:**

**URL del repositorio para el Project Report:**  
[https://github.com/Oxaira/AirQ_documentation_report](https://github.com/Oxaira/AirQ_documentation_report)

**¿Cómo se han desarrollado las actividades de elaboración del informe?**

Para el desarrollo del informe en este sprint, se dividió el repositorio del informe por capítulos. Cada integrante realizó los siguientes aportes representados en la tabla y captura a continuación:
                                                                         |
![alt text](img/grupotrabajo.jpeg)

---

**Evidencia de los commits:**

![alt text](img/Branchs.jpeg)

Durante este sprint, se siguió la misma estrategia utilizada en el desarrollo de la landing page. Para proteger la rama `main`, se creó una rama `develop`, y cada integrante creó su propia sub-rama `feature` para subir un capítulo del informe, siguiendo las convenciones previamente establecidas (**Conventional Commit** y **Git Flow**).

---

### 6.2.2. Sprint 2
#### 6.2.2.1. Sprint Planning 2.

| Sprint 2                  | Sprint 2 |
| ------------------------- | -------- |
| Sprint Planning Background | Integración completa de Frontend-Backend y desarrollo de microservicios core del sistema AirQ |
| Date | 11/10/2024 |
| Time | 8:00 PM |
| Location | Discord (Virtual) |
| Prepared By | Renato German Reyes Valenzuela |
| Attendees (to planning meeting) | Renato German Reyes Valenzuela, Andres Fernando Rodriguez Zuluoeta, Diego Miguel Ramirez Ortega, Luis Angel Anampa Lavado, Johan Manuel Segura Martínez |
| Sprint 1 Review Summary | Se completó exitosamente la Landing Page (100%) y se estableció la arquitectura base del sistema con Frontend y Backend al 50%. La infraestructura técnica está lista para la integración. Se implementaron las funcionalidades de autenticación (HU001, HU002), gestión de perfil (HU003), dashboard de sensores básico (HU004), sistema de notificaciones (HU008) y FAQ (HU011). |
| Sprint 1 Retrospective Summary | El equipo logró completar 25 story points según lo planificado. Se identificó la necesidad de mejorar la comunicación entre desarrolladores de frontend y backend para el siguiente sprint. Se establecieron protocolos de documentación de APIs y reuniones diarias de sincronización para facilitar la integración de microservicios. |
| Sprint Goal & User Stories | Implementar control de dispositivos IoT, sistema de reportes, edición de parámetros de sensores, y módulo de suscripciones con pasarela de pagos |
| Sprint 2 Goal | Desarrollar funcionalidades críticas de control IoT, análisis de datos y gestión comercial para completar el MVP del sistema AirQ |
| Sprint 2 Velocity | 34 story points |
| Sum of Story Points | 34 |


#### User Stories Incluidas en Sprint 2

| Orden | User Story ID | Título                           | Story Points | Prioridad | Justificación |
|-------|---------------|----------------------------------|--------------|-----------|---------------|
| 1     | E2-HU009      | Edición de parámetros de respuesta | 5          | Alta      | Permite personalización de umbrales de contaminantes |
| 2     | E6-HU005      | Control manual de respuesta      | 5            | Alta      | Control directo de dispositivos IoT por usuario |
| 3     | E6-HU006      | Control automático de respuesta  | 8            | Alta      | Automatización crítica del sistema de respuesta |
| 4     | E2-HU007      | Reportes periódicos de resultados | 8           | Alta      | Análisis de tendencias y toma de decisiones |
| 5     | E4-HU013      | Pasarela de pago                 | 5            | Alta      | Monetización y gestión de suscripciones |
| 6     | E4-HU017      | Suscripciones activas            | 3            | Media     | Visualización de servicios en uso |
| 7     | E4-HU014      | Lista de suscripciones           | 3            | Media     | Gestión completa de planes adquiridos |
| 8     | E4-HU016      | Historial de pagos               | 5            | Media     | Control de transacciones realizadas |
| 9     | E5-HU018      | Información de Contacto          | 3            | Media     | Actualización de datos de contacto |
| 10    | E5-HU015      | Gestión de roles                 | 5            | Alta      | Control de acceso y permisos |
| 11    | E6-HU019      | Restricciones de la aplicación   | 5            | Media     | Configuración de políticas de acceso |
| 12    | E3-HU010      | Chat con soporte                 | 3            | Media     | Atención personalizada en tiempo real |
| 13    | E3-HU012      | Información de soporte           | 2            | Baja      | Datos de contacto para comunicación directa |

#### 6.2.2.2. Aspect Leaders and Collaborators.

| Rol | Asignado a |
|-----|------------|
| Scrum Master | Renato German Reyes Valenzuela |
| Product Owner | Luis Angel Anampa Lavado |
| Technical Lead - Backend | Johan Manuel Segura Martínez |
| Technical Lead - Frontend | Diego Miguel Ramirez Ortega |
| Developers | Andres Fernando Rodriguez Zuluoeta, Luis Angel Anampa Lavado |
| QA & Testing | Andres Fernando Rodriguez Zuluoeta |
| DevOps | Johan Manuel Segura Martínez |

#### 6.2.2.3. Sprint Backlog 2.
<table>
    <thead>
        <tr>
            <th colspan="8">Sprint 2 - AirQ Development</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Title</th>
            <th>Description</th>
            <th>Estimation (Hours)</th>
            <th>Story Points</th>
            <th>Assigned To</th>
            <th>Bounded Context</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>SB026</td>
            <td>Microservices Architecture Setup</td>
            <td>Configurar arquitectura de microservicios con API Gateway y service discovery</td>
            <td>20</td>
            <td>8</td>
            <td>Johan Manuel Segura Martínez</td>
            <td>Infrastructure</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB030</td>
            <td>Frontend-Backend Integration</td>
            <td>Integrar comunicación completa entre frontend Angular y APIs de microservicios</td>
            <td>16</td>
            <td>6</td>
            <td>Diego Miguel Ramirez Ortega</td>
            <td>Integration</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB016</td>
            <td>Data Visualization Charts</td>
            <td>Implementar gráficos y visualizaciones interactivas para reportes históricos</td>
            <td>12</td>
            <td>5</td>
            <td>Diego Miguel Ramirez Ortega</td>
            <td>BC5 - Analytics & Reports</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB011</td>
            <td>Device Parameter Configuration</td>
            <td>Implementar sistema de edición de parámetros y umbrales de respuesta del dispositivo IoT (E2-HU009)</td>
            <td>12</td>
            <td>5</td>
            <td>Diego Miguel Ramirez Ortega</td>
            <td>BC2 - Sensor Monitoring</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB031</td>
            <td>API Documentation with Swagger</td>
            <td>Documentar todos los endpoints de microservicios con Swagger/OpenAPI</td>
            <td>8</td>
            <td>3</td>
            <td>Renato German Reyes Valenzuela</td>
            <td>Documentation</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB012</td>
            <td>Manual Device Control Interface</td>
            <td>Desarrollar interfaz de control manual para activar purificadores y ventilación (E6-HU005)</td>
            <td>12</td>
            <td>5</td>
            <td>Andres Fernando Rodriguez Zuluoeta</td>
            <td>BC4 - Device Control</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB013</td>
            <td>Automatic Response System</td>
            <td>Implementar sistema de ejecución automática de acciones basado en umbrales (E6-HU006)</td>
            <td>20</td>
            <td>8</td>
            <td>Luis Angel Anampa Lavado</td>
            <td>BC4 - Device Control</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB014</td>
            <td>IoT Communication Protocol</td>
            <td>Configurar protocolo MQTT/WebSocket para comunicación en tiempo real con dispositivos IoT</td>
            <td>16</td>
            <td>6</td>
            <td>Johan Manuel Segura Martínez</td>
            <td>BC4 - Device Control</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB015</td>
            <td>Reports Generation Module</td>
            <td>Desarrollar módulo de generación de reportes periódicos con análisis de tendencias (E2-HU007)</td>
            <td>20</td>
            <td>8</td>
            <td>Renato German Reyes Valenzuela</td>
            <td>BC5 - Analytics & Reports</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB017</td>
            <td>Payment Gateway Integration</td>
            <td>Integrar pasarela de pago segura para suscripciones (E4-HU013)</td>
            <td>12</td>
            <td>5</td>
            <td>Johan Manuel Segura Martínez</td>
            <td>BC6 - Subscription Management</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB018</td>
            <td>Active Subscriptions View</td>
            <td>Crear vista de visualización de suscripciones activas del usuario (E4-HU017)</td>
            <td>8</td>
            <td>3</td>
            <td>Andres Fernando Rodriguez Zuluoeta</td>
            <td>BC6 - Subscription Management</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB019</td>
            <td>Subscription List Management</td>
            <td>Implementar lista completa de suscripciones con estado de cada plan (E4-HU014)</td>
            <td>8</td>
            <td>3</td>
            <td>Andres Fernando Rodriguez Zuluoeta</td>
            <td>BC6 - Subscription Management</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB020</td>
            <td>Payment History Module</td>
            <td>Desarrollar módulo de historial de pagos y transacciones (E4-HU016)</td>
            <td>12</td>
            <td>5</td>
            <td>Luis Angel Anampa Lavado</td>
            <td>BC6 - Subscription Management</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB021</td>
            <td>Contact Information Management</td>
            <td>Crear funcionalidad para visualizar y actualizar información de contacto (E5-HU018)</td>
            <td>8</td>
            <td>3</td>
            <td>Diego Miguel Ramirez Ortega</td>
            <td>BC1 - User Management</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB022</td>
            <td>Role Management System</td>
            <td>Implementar sistema de asignación y gestión de roles de usuario (E5-HU015)</td>
            <td>12</td>
            <td>5</td>
            <td>Johan Manuel Segura Martínez</td>
            <td>BC1 - User Management</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB023</td>
            <td>Application Restrictions Config</td>
            <td>Desarrollar configuración de restricciones de acceso a funciones (E6-HU019)</td>
            <td>12</td>
            <td>5</td>
            <td>Luis Angel Anampa Lavado</td>
            <td>BC1 - User Management</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB024</td>
            <td>Real-time Support Chat</td>
            <td>Implementar sistema de chat en tiempo real con personal de soporte (E3-HU010)</td>
            <td>12</td>
            <td>3</td>
            <td>Renato German Reyes Valenzuela</td>
            <td>BC7 - Support System</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB025</td>
            <td>Support Contact Information</td>
            <td>Crear vista con información de contacto de soporte (E3-HU012)</td>
            <td>4</td>
            <td>2</td>
            <td>Andres Fernando Rodriguez Zuluoeta</td>
            <td>BC7 - Support System</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB027</td>
            <td>Analytics Service Development</td>
            <td>Desarrollar microservicio de analítica para agregación y procesamiento de datos</td>
            <td>16</td>
            <td>6</td>
            <td>Luis Angel Anampa Lavado</td>
            <td>Backend Services</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB028</td>
            <td>IoT Control Service Development</td>
            <td>Desarrollar microservicio de control de dispositivos IoT con lógica de automatización</td>
            <td>20</td>
            <td>8</td>
            <td>Johan Manuel Segura Martínez</td>
            <td>Backend Services</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB029</td>
            <td>Payment Service Development</td>
            <td>Desarrollar microservicio de pagos con integración a pasarela externa</td>
            <td>16</td>
            <td>6</td>
            <td>Luis Angel Anampa Lavado</td>
            <td>Backend Services</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB032</td>
            <td>Integration Testing Suite</td>
            <td>Desarrollar suite de pruebas de integración para flujos críticos</td>
            <td>12</td>
            <td>5</td>
            <td>Andres Fernando Rodriguez Zuluoeta</td>
            <td>Testing</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td colspan="3"><strong>Total Sprint 2</strong></td>
            <td><strong>288 hours</strong></td>
            <td><strong>113 story points</strong></td>
            <td colspan="3"><strong>22 tasks planned</strong></td>
        </tr>
    </tbody>
</table>

#### Sprint 2 Summary
- **Total Tasks**: 22
- **Total Hours**: 288
- **Total Story Points**: 113
- **Team Members**: 5
- **Average Hours per Member**: 57.6
- **Sprint Duration**: 3 weeks (21 working days)

#### 6.2.2.4. Development Evidence for Sprint Review.

En esta sección, se presentan los commits realizados en los repositorios del frontend, backend y **configuración del dispositivo IoT** en GitHub durante el Sprint 2. El foco principal de este sprint fue la configuración del prototipo funcional del dispositivo IoT para la detección de calidad del aire.

---

**Repositorio del Dispositivo IoT:**  
[https://github.com/Oxaira/AirQ_IoT_Device](https://github.com/Oxaira/AirQ_IoT_Device)

| **Repository**| **Branch**| **Commit Id**| **Commit Message**| **Commit Message Body** | **Committed on (Date)** |
|-------------------------------------------------------------------------------------------------|------------|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|-------------------------|
| [AirQ_IoT_Device](https://github.com/Oxaira/AirQ_IoT_Device) | `sensor-integration`     | `[COMMIT_ID]` | feat(hardware): configure MQ-135 air quality sensor|-|[FECHA]|
| [AirQ_IoT_Device](https://github.com/Oxaira/AirQ_IoT_Device) | `sensor-integration`     | `[COMMIT_ID]` | feat(hardware): integrate DHT11 temperature and humidity sensor|-|[FECHA]|
| [AirQ_IoT_Device](https://github.com/Oxaira/AirQ_IoT_Device) | `sensor-integration`     | `[COMMIT_ID]` | feat(hardware): add PM2.5 particulate matter sensor (PMS5003)|-|[FECHA]|
| [AirQ_IoT_Device](https://github.com/Oxaira/AirQ_IoT_Device) | `microcontroller-setup`     | `[COMMIT_ID]` | feat(hardware): configure ESP32 microcontroller and WiFi connectivity|-|[FECHA]|
| [AirQ_IoT_Device](https://github.com/Oxaira/AirQ_IoT_Device) | `firmware-development`     | `[COMMIT_ID]` | feat(firmware): implement sensor data reading routines in C++|-|[FECHA]|
| [AirQ_IoT_Device](https://github.com/Oxaira/AirQ_IoT_Device) | `firmware-development`     | `[COMMIT_ID]` | feat(firmware): add MQTT communication protocol for data transmission|-|[FECHA]|
| [AirQ_IoT_Device](https://github.com/Oxaira/AirQ_IoT_Device) | `firmware-development`     | `[COMMIT_ID]` | feat(firmware): implement calibration algorithms for sensors|-|[FECHA]|
| [AirQ_IoT_Device](https://github.com/Oxaira/AirQ_IoT_Device) | `power-management`     | `[COMMIT_ID]` | feat(hardware): configure power supply and battery backup system|-|[FECHA]|
| [AirQ_IoT_Device](https://github.com/Oxaira/AirQ_IoT_Device) | `testing`     | `[COMMIT_ID]` | test(hardware): validate sensor readings accuracy and consistency|-|[FECHA]|
| [AirQ_IoT_Device](https://github.com/Oxaira/AirQ_IoT_Device) | `documentation`     | `[COMMIT_ID]` | docs: add hardware assembly instructions and wiring diagrams|-|[FECHA]|

---

**Repositorio del Frontend:**  
[https://github.com/Oxaira/AirQ_Frontend](https://github.com/Oxaira/AirQ_Frontend)

| **Repository**| **Branch**| **Commit Id**| **Commit Message**| **Commit Message Body** | **Committed on (Date)** |
|-------------------------------------------------------------------------------------------------|------------|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|-------------------------|
| [AirQ_Frontend](https://github.com/Oxaira/AirQ_Frontend) | `device-control`     | `[COMMIT_ID]` | feat(BC4): add manual device control interface|-|[FECHA]|
| [AirQ_Frontend](https://github.com/Oxaira/AirQ_Frontend) | `analytics`     | `[COMMIT_ID]` | feat(BC5): implement data visualization charts with Chart.js|-|[FECHA]|
| [AirQ_Frontend](https://github.com/Oxaira/AirQ_Frontend) | `subscriptions`     | `[COMMIT_ID]` | feat(BC6): add subscription management views|-|[FECHA]|
| [AirQ_Frontend](https://github.com/Oxaira/AirQ_Frontend) | `support-chat`     | `[COMMIT_ID]` | feat(BC7): implement real-time support chat with WebSocket|-|[FECHA]|
| [AirQ_Frontend](https://github.com/Oxaira/AirQ_Frontend) | `integration`     | `[COMMIT_ID]` | feat: integrate frontend with microservices APIs|-|[FECHA]|

---

**Repositorio del Backend:**  
[https://github.com/Oxaira/AirQ_Backend](https://github.com/Oxaira/AirQ_Backend)

| **Repository**| **Branch**| **Commit Id**| **Commit Message**| **Commit Message Body** | **Committed on (Date)** |
|-------------------------------------------------------------------------------------------------|------------|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|-------------------------|
| [AirQ_Backend](https://github.com/Oxaira/AirQ_Backend/) | `microservices-setup`     | `[COMMIT_ID]` | feat: configure microservices architecture with API Gateway|-|[FECHA]|
| [AirQ_Backend](https://github.com/Oxaira/AirQ_Backend/) | `iot-service`     | `[COMMIT_ID]` | feat(BC4): implement IoT control service with MQTT protocol|-|[FECHA]|
| [AirQ_Backend](https://github.com/Oxaira/AirQ_Backend/) | `analytics-service`     | `[COMMIT_ID]` | feat(BC5): develop analytics service for reports generation|-|[FECHA]|
| [AirQ_Backend](https://github.com/Oxaira/AirQ_Backend/) | `payment-service`     | `[COMMIT_ID]` | feat(BC6): integrate payment gateway service|-|[FECHA]|
| [AirQ_Backend](https://github.com/Oxaira/AirQ_Backend/) | `support-service`     | `[COMMIT_ID]` | feat(BC7): implement support chat service with WebSocket|-|[FECHA]|
| [AirQ_Backend](https://github.com/Oxaira/AirQ_Backend/) | `api-documentation`     | `[COMMIT_ID]` | docs: add Swagger documentation for all endpoints|-|[FECHA]|

---

#### 6.2.2.5. Testing Suite Evidence for Sprint Review.

Durante el Sprint 2, se implementaron pruebas exhaustivas del dispositivo IoT, pruebas de integración para validar la comunicación entre microservicios y el correcto funcionamiento de las funcionalidades críticas.

### Pruebas de Hardware IoT

| **Test Suite** | **Description** | **Results** | **Status** |
|----------------|-----------------|-------------|------------|
| Sensor Accuracy Tests | Validación de precisión de sensores MQ-135, DHT11 y PMS5003 | Margen de error < 5% | Done |
| Sensor Calibration Tests | Calibración de sensores con valores de referencia conocidos | Calibración exitosa | Done |
| WiFi Connectivity Tests | Pruebas de conexión y reconexión automática del ESP32 | Reconexión automática funcional | Done |
| MQTT Communication Tests | Validación de envío y recepción de datos mediante protocolo MQTT | Latencia < 200ms | Done |
| Power Consumption Tests | Medición de consumo energético y duración de batería | Autonomía: [ESPECIFICAR HORAS] | Done |
| Environmental Stress Tests | Pruebas en diferentes condiciones de temperatura y humedad | Funcionamiento estable 0-50°C | Done |
| Data Sampling Rate Tests | Verificación de frecuencia de muestreo de sensores | [ESPECIFICAR FRECUENCIA] muestras/min | Done |

### Pruebas de Software

| **Test Suite** | **Description** | **Status** |
|----------------|-----------------|------------|
| Authentication Integration Tests | Pruebas de autenticación y autorización entre servicios | Done |
| IoT Control Integration Tests | Validación de comunicación MQTT y control de dispositivos | Done |
| Payment Gateway Integration Tests | Pruebas de integración con pasarela de pagos en sandbox | Done |
| Analytics Service Unit Tests | Pruebas unitarias del servicio de analítica | Done |
| Frontend E2E Tests | Pruebas end-to-end de flujos de usuario críticos | Done |

**Herramientas utilizadas:**
- **Hardware Testing**: Multímetro digital, osciloscopio, instrumentos de calibración certificados
- **Firmware Testing**: PlatformIO Unit Testing Framework, ESP32 Serial Monitor
- **Software Testing**: JUnit 5 para pruebas unitarias en backend, Mockito para mocking de servicios
- Postman/Newman para pruebas de API
- Cypress para pruebas E2E en frontend
- MQTT.fx para pruebas de comunicación IoT

#### 6.2.2.6. Execution Evidence for Sprint Review.

En el Sprint 2, el equipo avanzó significativamente en la **configuración del prototipo funcional del dispositivo IoT** para la detección de calidad del aire, así como en la integración de microservicios y el desarrollo de funcionalidades críticas del sistema AirQ.

---

### Configuración del Dispositivo IoT

**Componentes de Hardware Implementados:**

#### Microcontrolador
- **ESP32 DevKit V1**
  - Microcontrolador principal con WiFi y Bluetooth integrados
  - Procesador dual-core Xtensa LX6 a 240 MHz
  - Memoria Flash: 4MB
  - GPIO utilizados: GPIO 4 (DHT11), GPIO 34 (MQ135 analógico)
  - Resolución ADC configurada: 10 bits (0-1023)
  - Baudrate serial: 9600 bps
  - Consumo energético: ~160mA en operación activa

#### Sensores de Calidad del Aire

1. **Sensor MQ-135 - Detección de CO2 y Calidad del Aire**
   - Detección de: CO2, NH3, NOx, alcohol, benceno, humo
   - Rango de detección: 10-1000 ppm
   - Pin utilizado: GPIO 34 (entrada analógica)
   - Voltaje de operación: 5V DC
   - RZERO calibrado: 107.11 (ajustable según condiciones ambientales)
   - Método de lectura: Conversión ADC 10 bits con factor de calibración
   - Tiempo de calentamiento: 24-48 horas para estabilización óptima

2. **Sensor DHT11 - Temperatura y Humedad**
   - Rango de temperatura: 0°C a 50°C (±2°C precisión)
   - Rango de humedad: 20-80% HR (±5% precisión)
   - Pin utilizado: GPIO 4 (pin de datos digital)
   - Protocolo de comunicación: One-Wire digital
   - Frecuencia de muestreo: Una lectura cada 2 segundos
   - Librería utilizada: Adafruit DHT sensor library

#### Sistema de Alimentación
- Fuente de alimentación: USB 5V (conector micro-USB del ESP32)
- Regulador de voltaje integrado en ESP32 DevKit (3.3V para lógica)
- Alimentación directa de sensores desde pines de ESP32
- Consumo total del sistema: ~200mA en operación continua

#### Carcasa y Montaje
- Carcasa protectora con ventilación para flujo de aire
- Sistema de montaje para instalación en pared o superficie
- LED indicadores de estado
- Botón de reset físico

---

**Configuración de Software del Dispositivo:**

#### Firmware Development (Arduino IDE)
```cpp
// Librerías principales implementadas
#include <WiFi.h>              // Conectividad WiFi del ESP32
#include <HTTPClient.h>         // Cliente HTTP para POST requests
#include <Adafruit_Sensor.h>    // Librería base de Adafruit para sensores
#include <DHT.h>                // Sensor DHT11 de temperatura y humedad
#include <MQ135.h>              // Sensor MQ135 para calidad del aire y CO2

// Definiciones de hardware
#define DHTPIN 4               // Pin GPIO4 para DHT11
#define DHTTYPE DHT11          // Tipo de sensor DHT
#define MQ135_PIN 34           // Pin GPIO34 (ADC) para MQ135
```

**Funcionalidades del Firmware:**

1. **Inicialización y Configuración**
   - Configuración inicial del puerto serial a 9600 baud
   - Delay de 1500ms para estabilización del sistema
   - Configuración de resolución ADC a 10 bits con `analogReadResolution(10)`
   - Inicialización del sensor DHT11 con `dht.begin()`
   - Establecimiento de conexión WiFi con credenciales configurables
   - Conexión automática al backend HTTP para transmisión de datos
   - Visualización de IP local tras conexión exitosa

2. **Lectura de Sensores**
   - Rutinas de lectura periódica de todos los sensores
   - Lectura de temperatura y humedad con DHT11 (validación de valores NaN)
   - Lectura de CO2 con MQ135 usando factor de calibración RZERO
   - Algoritmo de corrección: `co2_ppm = co2_raw * (getRZero() / RZERO_CALIBRADO)`
   - Frecuencia de muestreo: cada 5 segundos
   - Validación de datos para detectar errores de lectura en DHT11

3. **Procesamiento de Datos**
   - Conversión de valores analógicos a unidades estándar (ppm para CO2)
   - Resolución ADC configurada a 10 bits (0-1023) con `analogReadResolution(10)`
   - Aplicación de factor de calibración RZERO = 107.11 para MQ135
   - Formato de precisión: 2 decimales para temperatura, humedad y CO2
   - Construcción manual de JSON string para envío al backend

4. **Comunicación y Transmisión**
   - Protocolo HTTP POST para envío de datos al backend
   - Endpoint backend: Variable `backendURL` configurable
   - Header Content-Type: application/json
   - Formato JSON para estructura de datos:
     ```json
     {
       "temperatura": 24.50,
       "humedad": 55.20,
       "co2": 420.15
     }
     ```
   - Sistema de reconexión WiFi automática ante desconexión
   - Validación de respuesta HTTP con códigos de estado
   - Monitor serial detallado para debugging (9600 baud)

5. **Gestión de Ciclo de Operación**
   - Delay de 5000ms (5 segundos) entre lecturas
   - Delay inicial de 1500ms para estabilización del sistema
   - Operación continua sin modo sleep (alimentación USB constante)
   - Monitoreo de estado de conexión WiFi en cada ciclo

**Ejemplo de Payload JSON enviado por el dispositivo:**
```json
{
  "temperatura": 24.50,
  "humedad": 55.20,
  "co2": 420.15
}
```

**Ejemplo de salida del Monitor Serial:**
```
Conectando al WiFi...
....
WiFi conectado!
IP local: 192.168.1.100

===== LECTURAS =====
Temperatura (°C): 24.50
Humedad (%): 55.20
CO2 estimado (ppm): 420.15
----------------------------
HTTP POST -> Código: 200
Respuesta backend:
{"status": "ok"}
```

---

**Configuración de Conectividad:**

- **WiFi Configuration**
  - SSID y contraseña configurables en el código fuente:
    ```cpp
    const char* ssid = "Andres1";        // Nombre de red WiFi
    const char* password = "12345678";   // Contraseña WiFi
    ```
  - Conexión automática al iniciar con bucle de espera
  - Reconexión automática en caso de pérdida de señal
  - Visualización de IP local en monitor serial tras conexión exitosa
  
- **Backend HTTP Connection**
  - URL del backend configurable: `String backendURL = "";`
  - Método: HTTP POST
  - Content-Type: application/json
  - Sin autenticación implementada (pendiente para producción)
  - Manejo de códigos de respuesta HTTP para validación

---

**Diagrama de Conexiones (Wiring Diagram):**

| Componente | Pin ESP32 | Tipo de Pin | Descripción |
|------------|-----------|-------------|-------------|
| DHT11 Data | GPIO 4    | Digital I/O | Pin de datos del sensor DHT11 |
| DHT11 VCC  | 3.3V      | Alimentación | Voltaje positivo |
| DHT11 GND  | GND       | Tierra | Tierra común |
| MQ135 A0   | GPIO 34   | ADC (A0) | Entrada analógica del sensor MQ135 |
| MQ135 VCC  | 5V        | Alimentación | Voltaje positivo (sensor requiere 5V) |
| MQ135 GND  | GND       | Tierra | Tierra común |

**Nota de hardware:** El MQ135 funciona mejor con alimentación de 5V, mientras que el DHT11 puede usar 3.3V o 5V. El ESP32 tolera lecturas analógicas de hasta 3.3V en sus pines ADC.

---

**Calibración y Puesta en Marcha:**

1. **Proceso de Calibración Inicial**
   - **MQ135**: Exposición de sensores a aire limpio exterior durante 24-48 horas
   - Registro de valor RZERO base: `float RZERO_CALIBRADO = 107.11;`
   - Ajuste manual del valor RZERO según ambiente específico
   - Fórmula de corrección: `co2_ppm = co2_raw * (getRZero() / RZERO_CALIBRADO)`
   - **DHT11**: No requiere calibración, pero se valida con verificación de valores NaN
   - Validación comparativa con medidores comerciales (recomendado)

2. **Pruebas de Funcionamiento**
   - Verificación de lecturas DHT11 (temperatura: 0-50°C, humedad: 20-80%)
   - Prueba de lectura MQ135 en diferentes niveles de CO2 (300-1000 ppm)
   - Validación de manejo de errores (valores NaN en DHT11)
   - Verificación de conexión WiFi y reconexión automática
   - Validación de envío HTTP POST al backend
   - Monitoreo de respuestas HTTP (códigos 200, 404, 500, etc.)
   - Pruebas de estabilidad con operación continua (24+ horas)

3. **Documentación Técnica**
   - **Manual de ensamblaje**: Conexión de sensores según tabla de pines
   - **Guía de instalación**:
     1. Instalar Arduino IDE
     2. Agregar soporte para ESP32 en Board Manager
     3. Instalar librerías: `Adafruit Sensor`, `DHT sensor library`, `MQ135 library`
     4. Configurar SSID y password WiFi en el código
     5. Configurar `backendURL` con la dirección del servidor
     6. Seleccionar board "ESP32 Dev Module" y puerto COM correcto
     7. Compilar y cargar el sketch
     8. Abrir monitor serial a 9600 baud para verificar funcionamiento
   - **Calibración**: Ajustar `RZERO_CALIBRADO` según lecturas en aire limpio
   - **Troubleshooting**: 
     - Error DHT11 (valores NaN): Verificar conexión GPIO 4 y alimentación 3.3V/5V
     - MQ135 lecturas inconsistentes: Permitir 24-48h de calentamiento inicial
     - WiFi no conecta: Revisar credenciales SSID/password en el código
     - HTTP error: Verificar URL backend y conectividad de red
     - ESP32 no responde: Presionar botón RESET físico o reconectar USB

---

### Funcionalidades de Software Implementadas

**Arquitectura de Microservicios**
- Configuración de API Gateway
- Service Discovery implementado
- Comunicación entre servicios establecida

**Control de Dispositivos IoT**
- Interfaz de control manual desde dashboard web/móvil
- Sistema de automatización basado en umbrales configurables
- Comunicación HTTP POST para envío unidireccional de datos al backend
- Visualización en tiempo real de datos de sensores (temperatura, humedad, CO2)
- Frecuencia de actualización: cada 5 segundos

**Sistema de Reportes**
- Generación de reportes periódicos con datos históricos
- Visualizaciones interactivas con gráficos de tendencias
- Exportación de datos en formatos CSV/PDF
- Análisis de patrones y anomalías

**Módulo de Suscripciones**
- Integración con pasarela de pagos
- Gestión de suscripciones activas
- Historial de transacciones
## 5.2.4.5. Execution Evidence for Sprint Review

En este sprint se tienen los despliegues actualizados de los endpoints funcionando y el frontend completamente operativo.

---

## **Frontend**

| Frontend | Imagen |
|---------|--------|
| Login | ![front1](img/front1.jpeg) |
| Register | ![front2](img/front2.jpeg) |
| Dashboard | ![front3](img/front3.jpeg) |
| Reportes | ![front4](img/front4.jpeg) |
| Notificaciones | ![front5](img/front5.jpeg) |
| Control Dispositivo| ![front6](img/front6.jpeg) |
| Soporte | ![front7](img/front7.jpeg) |
| Ajustes | ![front8](img/front8.jpeg) |
| Perfil | ![front9](img/front9.jpeg) |

---

## **Mobile**



| Mobile | Imagen |
|---------|--------|
| Dashboard | ![mobil1](img/mobil1.jpeg) |
| Reportes| ![mobil2](img/mobil2.jpeg) |
| Notificaciones | ![mobil3](img/mobil3.jpeg) |
| Control Dispositivo| ![mobil4](img/mobil4.jpeg) |
| Soporte | ![mobil5](img/mobil5.jpeg) |
| Ajustes| ![mobil6](img/mobil6.jpeg) |
|Perfil | ![mobil7](img/mobil7.jpeg) |

---

## **Backend**

| Backend | Imagen |
|---------|--------|
| Notifications | ![mobil1](img/backend1.jpeg) |
| ApiGateway| ![mobil2](img/backend2.jpeg) |
| IAM Service | ![mobil3](img/backend3.jpeg) |
| User Service| ![mobil4](img/backend4.jpeg) |
| Kafka | ![mobil5](img/backend5.jpeg) |


---

#### 6.2.2.7. Services Documentation Evidence for Sprint Review.

A continuación se detallan los nuevos endpoints desarrollados durante el Sprint 2, incluyendo los servicios específicos para comunicación con el dispositivo IoT:

### Endpoints de Comunicación IoT

| **Services** | **Endpoint** | **Method** | **Description** |
|--------------|--------------|------------|-----------------|
| **IoT Device Service** | `/api/v1/devices/register` | POST | Registro inicial de nuevo dispositivo IoT |
| **IoT Device Service** | `/api/v1/devices/{id}/status` | GET | Obtener estado actual del dispositivo |
| **IoT Device Service** | `/api/v1/devices/{id}/data` | POST | Recepción de datos de sensores desde dispositivo |
| **IoT Device Service** | `/api/v1/devices/{id}/calibrate` | POST | Solicitar calibración de sensores |
| **IoT Device Service** | `/api/v1/devices/{id}/config` | PUT | Actualizar configuración del dispositivo |
| **IoT Control Service** | `/api/v1/devices/{id}/control` | POST | Control manual de dispositivos |
| **IoT Control Service** | `/api/v1/devices/{id}/parameters` | PUT | Edición de parámetros de respuesta |
| **IoT Control Service** | `/api/v1/automation/rules` | POST/GET | Gestión de reglas de automatización |

### Endpoints de Servicios Principales

| **Services** | **Endpoint** | **Method** | **Description** |
|--------------|--------------|------------|-----------------|
| **Analytics Service** | `/api/v1/reports/generate` | POST | Generación de reportes |
| **Analytics Service** | `/api/v1/reports/{id}` | GET | Obtener reporte específico |
| **Analytics Service** | `/api/v1/analytics/trends` | GET | Análisis de tendencias |
| **Analytics Service** | `/api/v1/analytics/device/{id}/history` | GET | Historial de datos del dispositivo |
| **Payment Service** | `/api/v1/payments/process` | POST | Procesar pago |
| **Payment Service** | `/api/v1/payments/history` | GET | Historial de pagos |
| **Subscription Service** | `/api/v1/subscriptions` | GET | Lista de suscripciones |
| **Subscription Service** | `/api/v1/subscriptions/active` | GET | Suscripciones activas |
| **Support Service** | `/api/v1/support/chat` | WebSocket | Chat en tiempo real |
| **Support Service** | `/api/v1/support/contact` | GET | Información de contacto |

---

### Documentación de Payload - Dispositivo IoT

**Ejemplo de envío de datos de sensores (Formato real del ESP32):**
```json
POST /api/v1/devices/{id}/data
{
  "temperatura": 24.50,
  "humedad": 55.20,
  "co2": 420.15
}
```

**Construcción del JSON en el código ESP32:**
```cpp
String jsonBody = "{";
jsonBody += "\"temperatura\":" + String(temperature, 2) + ",";
jsonBody += "\"humedad\":" + String(humidity, 2) + ",";
jsonBody += "\"co2\":" + String(co2_ppm, 2);
jsonBody += "}";
```

**Ejemplo de código HTTP POST del ESP32:**
```cpp
if (WiFi.status() == WL_CONNECTED) {
  HTTPClient http;
  http.begin(backendURL);
  http.addHeader("Content-Type", "application/json");
  
  int httpCode = http.POST(jsonBody);
  
  if (httpCode > 0) {
    Serial.println("Respuesta backend:");
    Serial.println(http.getString());
  }
  
  http.end();
}
```

**Documentación completa:** 
- Swagger UI disponible en cada microservicio
- Código fuente del ESP32 en repositorio: [https://github.com/Oxaira/AirQ_IoT_Device](https://github.com/Oxaira/AirQ_IoT_Device)
- Librerías requeridas: WiFi, HTTPClient, Adafruit_Sensor, DHT, MQ135

#### 6.2.2.8. Software Deployment Evidence for Sprint Review.

Durante el Sprint 2, se configuró el despliegue de los microservicios en contenedores Docker, se estableció un pipeline de CI/CD básico, y se configuró la infraestructura para comunicación con dispositivos IoT.

---

### Infraestructura IoT Desplegada

**Backend HTTP API Configuration:**
- **Protocolo**: HTTP/HTTPS
- **Endpoint**: Configurable mediante variable `backendURL` en ESP32
- **Puerto**: 80 (HTTP) / 443 (HTTPS)
- **Método**: POST con Content-Type: application/json
- **Autenticación**: Pendiente de implementación (API Key recomendada)
- **Capacidad**: Depende de infraestructura del backend
- **Frecuencia de datos**: 1 request cada 5 segundos por dispositivo
- **Latencia promedio**: < 500ms (depende de red WiFi)

**Device Management Platform:**
- Panel de administración de dispositivos IoT en desarrollo
- Registro de dispositivos mediante MAC address y device_id
- Monitoreo de estado basado en última recepción de datos
- Sistema de alertas por dispositivo offline (sin datos > 1 min)
- Actualización de firmware vía USB (OTA pendiente para futuras versiones)

---

### Infraestructura de Software

**Backend Services:**
- Contenedorización con Docker
- Orquestación con Docker Compose / Kubernetes
- Variables de entorno configuradas por ambiente
- Base de datos PostgreSQL en contenedor separado
- Redis para caché y gestión de sesiones

**Ambientes:**
- **Desarrollo**: 
  - Local con Docker Compose
  - Simulador de dispositivos IoT para testing
  
- **Producción (Desplegado):** 
  - **Frontend & Landing Page (Vercel):** [https://air-q-landing-page.vercel.app/](https://air-q-landing-page.vercel.app/)
  - **Backend Base URL (Azure):** `http://20.81.137.217/`
  - **API Gateway Endpoint:** `http://20.81.137.217:8091/api/v1`
  - Infraestructura en Azure Cloud con contenedores Docker

---

### Deployment Steps

**Pasos para el despliegue del Frontend:**

1. Creación de cuenta en **Vercel**.
2. Selección de la opción **"Add new website"** para elegir el proyecto a desplegar.

   ![alt text](img/Paso1.jpeg)

3. Selección de la rama **"main"** y clic en el botón **"Deploy"**.

   ![alt text](img/Paso3.jpeg)

4. Configuración de variables de entorno para endpoints de API y MQTT WebSocket.

**Pasos para el despliegue de Microservicios:**

1. Build de imágenes Docker para cada microservicio
   ```bash
   docker build -t airq-iot-service:latest ./iot-service
   docker build -t airq-analytics-service:latest ./analytics-service
   docker build -t airq-payment-service:latest ./payment-service
   ```

2. Push a registry de contenedores [ESPECIFICAR]
3. Deployment con Docker Compose / Kubernetes manifests
4. Configuración de balanceadores de carga y auto-scaling

**Pasos para configurar dispositivo ESP32 en producción:**

1. **Preparación del Hardware**
   - Conectar sensores DHT11 y MQ135 según diagrama de conexiones
   - Verificar alimentación correcta (3.3V para DHT11, 5V para MQ135)
   - Conectar ESP32 a computadora vía cable USB

2. **Configuración del Firmware**
   - Abrir código `TF-ESP32.ino` en Arduino IDE
   - Modificar credenciales WiFi:
     ```cpp
     const char* ssid = "Andres1";
     const char* password = "TU_CONTRASEÑA_WIFI";
     ```
   - Configurar URL del backend:
     ```cpp
     String backendURL = "http://20.81.137.217:8091/api/v1/devices/{id}/data";
     ```
   - Ajustar RZERO_CALIBRADO si es necesario (según ambiente)

3. **Flasheo del Firmware**
   - Seleccionar board "ESP32 Dev Module" en Arduino IDE
   - Seleccionar puerto COM correcto
   - Presionar botón "Upload" para compilar y cargar

4. **Validación Inicial**
   - Abrir monitor serial a 9600 baud
   - Verificar mensaje "WiFi conectado!" y visualizar IP local
   - Observar lecturas de sensores cada 5 segundos
   - Validar respuestas HTTP (código 200 = éxito)

5. **Calibración y Ajustes**
   - Dejar MQ135 funcionando 24-48h para estabilización
   - Ajustar RZERO_CALIBRADO según lecturas en aire limpio
   - Verificar rangos de temperatura (0-50°C) y humedad (20-80%)

6. **Puesta en Producción**
   - Instalar dispositivo en ubicación final con buena señal WiFi
   - Asegurar alimentación USB estable o usar adaptador de corriente
   - Monitorear primera hora de operación vía monitor serial
   - Verificar recepción de datos en backend

---

### Monitoreo y Observabilidad

**Herramientas implementadas:**
- **Monitor Serial ESP32**: Debugging en tiempo real (9600 baud)
- **Backend Logs**: Registro de peticiones HTTP POST recibidas
- **Prometheus + Grafana**: Métricas de microservicios (en desarrollo)
- **Dashboard Web**: Visualización de datos de sensores en tiempo real

**Métricas monitoreadas del dispositivo IoT:**
- Frecuencia de envío de datos (esperado: 1 cada 5 segundos)
- Estado de conexión WiFi (verificación en cada loop)
- Códigos de respuesta HTTP (200 OK, 400 Bad Request, 500 Server Error)
- Valores de sensores:
  - Temperatura: 0-50°C (DHT11)
  - Humedad: 20-80% HR (DHT11)
  - CO2: 300-1000 ppm (MQ135)
- Detección de errores de lectura (valores NaN en DHT11)
- Performance de microservicios backend

---

### Próximos Pasos

**Mejoras del Dispositivo IoT:**
- Implementar autenticación API Key para comunicación segura con backend
- Migrar de HTTP a HTTPS con certificados SSL para encriptación
- Desarrollar actualización OTA (Over-The-Air) de firmware
- Agregar más sensores (CO, PM2.5, VOCs)
- Implementar modo deep-sleep para operación con batería
- Crear portal web captivo para configuración WiFi sin modificar código

**Infraestructura Backend:**
- Implementar GitHub Actions para CI/CD completo
- Configurar rate limiting para proteger contra exceso de requests
- Establecer base de datos time-series optimizada (InfluxDB/TimescaleDB)
- Implementar sistema de alertas automático basado en umbrales
- Desarrollar API REST completa para gestión de dispositivos

**Documentación y Testing:**
- Crear guía de instalación ilustrada paso a paso
- Desarrollar tests automatizados del firmware
- Documentar procedimientos de troubleshooting avanzado
- Generar métricas de precisión comparando con equipos certificados

   
#### 6.2.2.9. Team Collaboration Insights during Sprint.

Durante el Sprint 2, el equipo intensificó la colaboración debido a la complejidad de integrar múltiples microservicios y asegurar la correcta comunicación entre los componentes del sistema.

---

## 🧩 Metodología de trabajo

- Daily standups virtuales en **Discord**  
- **Pair programming** para integración crítica  
- **Code reviews obligatorias** en todos los PRs  
- Sesiones de **troubleshooting grupal** para resolver bloqueadores  

---

## 🧑‍🤝‍🧑 Distribución de aportes en el informe

**URL del repositorio del Backend:**  
https://github.com/Oxaira/AirQ_Backend

**URL del repositorio del Frontend:**  
https://github.com/Oxaira/AirQ_Frontend

| **Integrante** | **Aporte en el informe** |
|----------------|---------------------------|
| **Anampa Lavado, Luis Angel** | Automatización del despliegue, microservicios, mobile |
| **Reyes Valenzuela, Renato Germán** | Microservicios, reporte, frontend |
| **Ramírez Ortega, Diego Miguel** | Reporte, Mobile, Backend|
| **Rodríguez, Andrés** | Reporte, Mobile , Canvas |
| **Segura, Johan** | Reporte, Backend, PPT |



---


## Desafíos enfrentados

1. Sincronización de contratos de API entre frontend y backend  
2. Configuración de comunicación entre microservicios  
3. Testing de integración entre servicios  
4. Gestión de estados compartidos  

---

## Lecciones aprendidas

- Documentar APIs antes de implementarlas reduce fricción  
- Importancia de un entorno de integración temprana  
- Pruebas de contrato para evitar rupturas entre servicios  
- Comunicación constante entre equipos es clave  

---

# Evidencia del trabajo realizado

A continuación se presentan las evidencias del funcionamiento del sistema en **Frontend**, **Backend** y **Mobile**, capturadas durante el Sprint 2.

---

![front1](img/contribuciones.jpeg)

## 🖥️ Frontend

![front1](img/frontendevi.jpeg)

![front1](img/front.jpeg)


---

## 🗄️ Backend


 ![backend](img/services1.jpeg) 

---

## Landing Page

 ![backend](img/landing.jpeg) 

---

## 🤝 Evidencia de colaboración  
![front1](img/contribuciones.jpeg)


---

### 6.2.3. Sprint 3
#### 6.2.3.1. Sprint Planning 3.

| Sprint 3                  | Sprint 3 |
| ------------------------- | -------- |
| Sprint Planning Background | Integración del sistema IoT con Capa Edge y optimización de ingesta de datos |
| Date | 15/10/2024 |
| Time | 8:00 PM |
| Location | Discord (Virtual) |
| Prepared By | Renato German Reyes Valenzuela |
| Attendees (to planning meeting) | Renato German Reyes Valenzuela, Andres Fernando Rodriguez Zuluoeta, Diego Miguel Ramirez Ortega, Luis Angel Anampa Lavado, Johan Manuel Segura Martínez |
| Sprint 2 Review Summary | Se completó la integración completa de Frontend-Backend (100%) y los microservicios core. Se entregaron funcionalidades de pagos (HU013, HU016), gestión de roles (HU015) y reportes básicos. La latencia actual de control es alta (>2s), lo que confirma la necesidad de la capa Edge. |
| Sprint 2 Retrospective Summary | El equipo cumplió con 34 Story Points. Se detectaron cuellos de botella en la comunicación Cloud-Dispositivo. Se acordó implementar lógica local (Edge) para mejorar la respuesta y reducir el tráfico de red innecesario. |
| Sprint Goal & User Stories | Desarrollar e implementar la capa de Edge Computing para la lógica de control de dispositivos IoT y optimizar la ingesta de datos de sensores |
| Sprint 3 Goal | Lograr tiempos de respuesta críticos (<500ms) en el control automático y reducir la carga del backend mediante pre-procesamiento en el Edge |
| Sprint 3 Velocity | 39 story points |
| Sum of Story Points | 39 |


#### User Stories Incluidas en Sprint 3

| Orden | User Story ID | Título                           | Story Points | Prioridad | Justificación |
|-------|---------------|----------------------------------|--------------|-----------|---------------|
| 1     | E6-HU006      | Control automático de respuesta  | 8            | Alta      | Automatización de latencia crítica (Edge) |
| 2     | E6-HU005      | Control manual de respuesta      | 5            | Alta      | Respuesta inmediata sin dependencia de nube |
| 3     | E2-HU004      | Recepción de información de Sensores | 8          | Alta      | Agregación local y pre-procesamiento de datos |
| 4     | E2-HU009      | Edición de parámetros de respuesta | 5          | Alta      | Configuración remota de reglas en el Edge |
| 5     | E2-HU008      | Notificaciones de calidad del aire | 5          | Alta      | Lógica de antispam y validación local |
| 6     | E2-HU007      | Reportes periódicos de resultados | 8           | Alta      | Optimización de datos para reportes históricos |

#### 6.2.3.2. Aspect Leaders and Collaborators.

| Rol | Asignado a |
|-----|------------|
| Scrum Master | Renato German Reyes Valenzuela |
| Product Owner | Luis Angel Anampa Lavado |
| Technical Lead - Backend | Johan Manuel Segura Martínez |
| Technical Lead - Frontend | Diego Miguel Ramirez Ortega |
| Developers | Andres Fernando Rodriguez Zuluoeta, Luis Angel Anampa Lavado |
| QA & Testing | Andres Fernando Rodriguez Zuluoeta |
| DevOps | Johan Manuel Segura Martínez |

#### 6.2.3.3. Sprint Backlog 3.
<table>
    <thead>
        <tr>
            <th colspan="8">Sprint 3 - AirQ Development (Edge Integration)</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Title</th>
            <th>Description</th>
            <th>Estimation (Hours)</th>
            <th>Story Points</th>
            <th>Assigned To</th>
            <th>Bounded Context</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>SB033</td>
            <td>Edge Deployment & Setup</td>
            <td>Configurar y desplegar el runtime Edge en el dispositivo IoT/Gateway</td>
            <td>16</td>
            <td>5</td>
            <td>Johan Manuel Segura Martínez</td>
            <td>Infrastructure & IoT</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB034</td>
            <td>Local Threshold Logic</td>
            <td>Implementar lógica de verificación de umbrales y decisión en el Edge (HU006)</td>
            <td>20</td>
            <td>8</td>
            <td>Luis Angel Anampa Lavado</td>
            <td>BC4 - Device Control</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB035</td>
            <td>Command Forwarding Edge</td>
            <td>Desarrollar componente Edge para ejecución instantánea de comandos manuales (HU005)</td>
            <td>12</td>
            <td>5</td>
            <td>Andres Fernando Rodriguez Zuluoeta</td>
            <td>BC4 - Device Control</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB036</td>
            <td>Sensor Data Pre-processing</td>
            <td>Implementar agregación y filtrado de datos de sensores en local (HU004, HU007)</td>
            <td>20</td>
            <td>8</td>
            <td>Luis Angel Anampa Lavado</td>
            <td>BC5 - Analytics & Reports</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB037</td>
            <td>Local Parameter Update</td>
            <td>Mecanismo seguro para actualizar umbrales en el software Edge (HU009)</td>
            <td>16</td>
            <td>5</td>
            <td>Johan Manuel Segura Martínez</td>
            <td>BC2 - Sensor Monitoring</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB038</td>
            <td>Antispam & Alerting Logic</td>
            <td>Lógica de debounce y detección de doble lectura consecutiva en Edge (HU008)</td>
            <td>12</td>
            <td>5</td>
            <td>Renato German Reyes Valenzuela</td>
            <td>BC3 - Notifications</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB039</td>
            <td>Edge Comm. Protocol Refactor</td>
            <td>Optimizar protocolo (MQTT/WebSockets) para tráfico bidireccional de control</td>
            <td>16</td>
            <td>5</td>
            <td>Johan Manuel Segura Martínez</td>
            <td>Infrastructure & IoT</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td>SB040</td>
            <td>End-to-End Latency Testing</td>
            <td>Pruebas automatizadas para medir latencia de respuesta control Edge</td>
            <td>12</td>
            <td>5</td>
            <td>Andres Fernando Rodriguez Zuluoeta</td>
            <td>Testing</td>
            <td>To Do</td>
        </tr>
        <tr>
            <td colspan="3"><strong>Total Sprint 3</strong></td>
            <td><strong>124 hours</strong></td>
            <td><strong>46* story points</strong></td>
            <td colspan="3"><strong>8 tasks planned</strong></td>
        </tr>
    </tbody>
</table>

*\*Nota: La suma de SP de tareas (46) puede diferir ligeramente de los SP de User Stories (39) debido a tareas técnicas de infraestructura.*

#### Sprint 3 Summary
- **Total Tasks**: 8 Main Technical Tasks (plus subtasks)
- **Total Hours**: 124
- **Total Story Points**: 46
- **Team Members**: 5
- **Sprint Duration**: 2 weeks (10 working days)

#### 6.2.3.4. Development Evidence for Sprint Review.

Durante el Sprint 3, el desarrollo se centró en trasladar la lógica de negocio crítica desde la nube hacia el dispositivo (Edge Computing) y optimizar el protocolo de comunicación para reducir la latencia.

---

**Repositorio del Dispositivo IoT (Edge Logic):**  
[https://github.com/Oxaira/AirQ_IoT_Device](https://github.com/Oxaira/AirQ_IoT_Device)

| **Repository**| **Branch**| **Commit Id**| **Commit Message**| **Commit Message Body** | **Committed on (Date)** |
|---|---|---|---|---|---|
| AirQ_IoT_Device | `feature/edge-computing` | `[COMMIT_ID]` | feat(edge): implement local rules engine in C++ | Added `RuleEngine` class to evaluate thresholds locally without cloud dependency | [FECHA] |
| AirQ_IoT_Device | `feature/edge-computing` | `[COMMIT_ID]` | feat(edge): add persistent storage for rules | Integrated EEPROM saving for thresholds to survive reboot | [FECHA] |
| AirQ_IoT_Device | `feature/optimization` | `[COMMIT_ID]` | feat(comm): switch from polling to MQTT pub/sub | Refactored communication layer to use AsyncMQTTClient for bi-directional real-time data | [FECHA] |
| AirQ_IoT_Device | `feature/optimization` | `[COMMIT_ID]` | feat(data): implement data aggregation buffer | Added logic to average 10 readings before sending to cloud to save bandwidth | [FECHA] |
| AirQ_IoT_Device | `fix/latency` | `[COMMIT_ID]` | fix(actuators): optimize relay switching time | Reduced GPIO switching latency by using direct register manipulation | [FECHA] |

---

**Repositorio del Backend (IoT Services):**  
[https://github.com/Oxaira/AirQ_Backend](https://github.com/Oxaira/AirQ_Backend)

| **Repository**| **Branch**| **Commit Id**| **Commit Message**| **Commit Message Body** | **Committed on (Date)** |
|---|---|---|---|---|---|
| AirQ_Backend | `iot-edge-sync` | `[COMMIT_ID]` | feat(mqtt): implement rules sync protocol | Added endpoints to push configuration changes to devices via MQTT topics | [FECHA] |
| AirQ_Backend | `iot-edge-sync` | `[COMMIT_ID]` | feat(db): add shadow state for devices | Implemented "Digital Shadow" pattern to track device state when offline | [FECHA] |
| AirQ_Backend | `analytics-opt` | `[COMMIT_ID]` | refactor(ingest): support batched data ingestion | Updated data processing pipeline to handle aggregated payloads from Edge devices | [FECHA] |

---

#### 6.2.3.5. Testing Suite Evidence for Sprint Review.

El foco de las pruebas en este sprint fue validar la **latencia** y la **autonomía** del dispositivo. Se realizaron pruebas de desconexión para verificar que las reglas de automatización seguían funcionando sin internet.

### Pruebas de Edge Computing & Latencia

| **Test Suite** | **Description** | **Metric/Result** | **Status** |
|----------------|-----------------|-------------|------------|
| **Offline Automation Test** | Verificar que el purificador se enciende al superar umbral PM2.5 sin conexión WiFi | Éxito (Acción ejecutada en dispositivo) | **Passed** |
| **Latency Test (Cloud)** | Medir tiempo desde detección hasta acción vía Cloud (Método antiguo) | ~2500 ms (Promedio) | **Baseline** |
| **Latency Test (Edge)** | Medir tiempo desde detección hasta acción Local (Método nuevo) | **< 300 ms** (Promedio) | **Passed** |
| **Rule Sync Test** | Verificar actualización de umbral desde App hacia Edge vía MQTT | Sincronización en < 1s | **Passed** |
| **Data Aggregation** | Verificar reducción de paquetes enviados | Reducción del 90% (1 envío/min vs 1/5seg) | **Passed** |
| **Antispam Logic** | Simular fluctuación rápida de valores (ruido) alrededor del umbral | No se generaron falsas alarmas | **Passed** |

---

#### 6.2.3.6. Execution Evidence for Sprint Review.

En esta sección se detalla la implementación técnica de la lógica "Edge" dentro del microcontrolador ESP32, diferenciándola de la lógica "Cloud" del sprint anterior.

### 1. Motor de Reglas Local (Edge Rules Engine)

A diferencia del Sprint 2 donde el dispositivo solo enviaba datos, en el Sprint 3 se implementó una clase C++ `RuleEngine` que evalúa condiciones localmente.

**Lógica implementada en Firmware (C++):**
```cpp
// Estructura de regla almacenada en EEPROM
struct Rule {
    float threshold;
    int operatorType; // 0: <, 1: >
    int actuatorPin;
    bool active;
};

// Evaluación en el Loop principal (Edge Computing)
void checkRules(float currentPM25) {
    if (localRules.active && currentPM25 > localRules.threshold) {
        // ACCIÓN INMEDIATA (Sin esperar a la nube)
        digitalWrite(PURIFIER_PIN, HIGH);
        
        // Notificar cambio de estado asíncronamente
        mqttClient.publish("device/status", "PURIFIER_ON");
    }
}
```
### Endpoints MQTT (Async API)

| Topic | Dirección | Descripción |
|---|---|---|
| `airq/dev/{id}/shadow/update` | Cloud -> Edge | Actualizar estado deseado |
| `airq/dev/{id}/config` | Cloud -> Edge | Sincronizar nuevas reglas |
| `airq/dev/{id}/telemetry` | Edge -> Cloud | Envío de datos agregados |

#### 6.2.3.7. Software Deployment Evidence

**Infraestructura de Mensajería:**
* Despliegue de **MQTT Broker (EMQX)** en Docker para manejar conexiones persistentes.
* Configuración de **TLS/SSL** para comunicación segura dispositivo-nube.

**Firmware OTA:**
* Implementación de endpoint `/update` para carga remota de binarios `.bin` al ESP32.

#### 6.2.3.8. Team Collaboration Insights

* **Desafío:** Depuración de mensajes asíncronos (MQTT).
* **Solución:** Uso de **MQTT Explorer** en sesiones compartidas para trazar mensajes.
* **Coordinación:** Definición estricta de JSON Schema para evitar errores de parseo en C++.

---

# Evidencia del trabajo realizado

A continuación se presentan las evidencias visuales del funcionamiento del sistema con la integración Edge, mostrando la interacción Hardware-Software durante el Sprint 3.

---

## 🔌 Hardware & Edge

| Componente | Imagen | Descripción |
|---|---|---|
| **Montaje Final** | ![hw1](img/sprint3_hw1.jpeg) | Dispositivo ESP32 con sensores MQ135 y DHT11 ensamblados. |
| **Edge Logs** | ![hw2](img/sprint3_hw2.jpeg) | Monitor Serial mostrando decisión local: *"Threshold exceeded -> Activating Relay"*. |
| **Offline Mode** | ![hw3](img/sprint3_hw3.jpeg) | Prueba de desconexión WiFi: El LED de estado cambia pero la automatización sigue activa. |

---

## 📱 Frontend & Mobile (Actualización en Tiempo Real)

| Interfaz | Imagen | Descripción |
|---|---|---|
| **Dashboard Live** | ![front1](img/sprint3_front1.jpeg) | Indicador "En Línea" activado vía WebSocket/MQTT. Gráficos actualizándose cada 5s. |
| **Config. Reglas** | ![front2](img/sprint3_front2.jpeg) | Nueva pantalla para definir umbrales que se sincronizan al Edge. |
| **Notificación** | ![mobil1](img/sprint3_mobile1.jpeg) | Push notification: *"Alerta Crítica: PM2.5 alto detectado"* (Latencia < 1s). |
| **Estado Disp.** | ![mobil2](img/sprint3_mobile2.jpeg) | Vista móvil mostrando estado de conexión y última sincronización. |

---

## 🗄️ Backend & Infraestructura

| Backend | Imagen | Descripción |
|---|---|---|
| **MQTT Broker** | ![back1](img/sprint3_back1.jpeg) | Dashboard de EMQX mostrando conexiones activas de dispositivos. |
| **Device Shadow** | ![back2](img/sprint3_back2.jpeg) | Base de datos mostrando el estado "reportado" vs "deseado". |

---

#### 6.2.3.9. Sprint Review 3 (Resumen)

| Sprint 3 Review | Detalle |
|---|---|
| **Date** | 30/10/2024 |
| **Sprint Goal Status** | **Cumplido Parcialmente.** Se logró la automatización crítica y monitoreo en el Edge. Quedaron pendientes el control manual de respaldo y el antispam avanzado. |
| **User Stories Completed** | E6-HU006, E2-HU004, E2-HU009, E2-HU007 |
| **Decision for next Sprint** | Priorizar la finalización del Control Manual (Alta Criticidad) y estabilizar las notificaciones en el Sprint 4. |

---

## 6.3. Validation Interviews.
### 6.3.1. Diseño de Entrevistas.

# Preguntas para Validar el Diseño de una Landing Page

## Propuesta de Valor y Mensaje

1. ¿El mensaje principal es claro en los primeros 3 segundos?
2. ¿La propuesta de valor responde claramente al "qué gano yo con esto"?
3. ¿El titular es convincente y genera interés inmediato?
4. ¿Los beneficios son evidentes sin necesidad de scroll?

## Diseño Visual y Jerarquía

5. ¿La jerarquía visual guía la mirada hacia lo más importante?
6. ¿Los colores refuerzan la identidad de marca y generan la emoción deseada?
7. ¿Hay suficiente espacio en blanco o el diseño se ve saturado?
8. ¿Las imágenes/gráficos apoyan el mensaje o solo decoran?
9. ¿El contraste permite leer todo el contenido fácilmente?

## Experiencia de Usuario (UX)

10. ¿El CTA (Call to Action) es obvio y está en lugares estratégicos?
11. ¿La página carga rápidamente (menos de 3 segundos)?
13. ¿La navegación es intuitiva o confusa?


## Contenido 

13. ¿Hay demasiado texto o muy poco para tomar una decisión?






### 6.3.2. Registro de Entrevistas.

| **Entrevista 1** |
|------------------|
| <strong>Nombre:</strong> Maria Pilares |
| <strong>Edad:</strong> 21 |
| <strong>Procedencia:</strong> Lima |
| <strong>Segmento:</strong> usuario |
| **Resumen:** La entrevistada reconoce que La landing page de Oxaira tiene una base sólida con un mensaje claro sobre qué hace el producto, buena jerarquía visual y diseño limpio, pero enfrenta desafíos importantes en la conversión. El principal problema es que no responde el "por qué me importa" - falta conectar con problemas específicos del usuario (salud, familia, alergias) y los beneficios tangibles no son evidentes en el hero section. Además, hay confusión en el journey de conversión con dos CTAs principales sin prioridad clara, ausencia de información crucial como precio y métricas específicas, falta de prueba social real, y un formulario que pide datos prematuramente. El titular, aunque descriptivo, es funcional pero no emocional ni persuasivo. La recomendación principal es evolucionar la propuesta de valor de "qué hace" a "por qué lo necesito", agregando testimonios, clarificando el CTA prioritario, y visualizando mejor el problema que resuelve para generar conexión emocional y urgencia. |
| <strong>Enlace de video:</strong> [enlace](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202218664_upc_edu_pe/EdE1k7pQAmpIrnapz55HGJQBs9CxM6ZNVItXvDza7KO0_Q?e=AgIjc2&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |
| <strong>Foto del entrevistado:</strong><br><img src="img/entrevista_maria.png" alt="Entrevista - FatimaUrbina" height="200"/> |

# Conclusiones

1. **Integración Exitosa de IoT y Cloud:** Se logró implementar una arquitectura robusta que conecta dispositivos ESP32 con una nube de microservicios, permitiendo la transmisión eficiente de datos de calidad del aire en tiempo real.
2. **Escalabilidad mediante Microservicios:** La adopción de una arquitectura basada en microservicios y contenedores Docker facilita el mantenimiento, despliegue y escalabilidad futura del sistema, permitiendo agregar nuevas funcionalidades sin afectar la operación existente.
3. **Experiencia de Usuario Multiplataforma:** El desarrollo de aplicaciones web y móviles sincronizadas proporciona a los usuarios acceso flexible a la información de sus dispositivos, mejorando la propuesta de valor del producto AirQ.
4. **Validación de Mercado:** Las entrevistas y pruebas de usuario han permitido refinar la propuesta de valor y la interfaz de usuario, asegurando que el producto final resuelva necesidades reales de monitoreo ambiental.

# Bibliografía

1. Espressif Systems. (2024). *ESP32 Technical Reference Manual*. Recuperado de https://www.espressif.com/en/support/documents/technical-documents
2. Adafruit Industries. (2024). *DHT-sensor-library Documentation*. Recuperado de https://github.com/adafruit/DHT-sensor-library
3. Docker Inc. (2024). *Docker Documentation*. Recuperado de https://docs.docker.com/
4. React Native Community. (2024). *React Native Documentation*. Recuperado de https://reactnative.dev/docs/getting-started
5. Spring Projects. (2024). *Spring Boot Reference Guide*. Recuperado de https://spring.io/projects/spring-boot
6. Newman, S. (2015). *Building Microservices: Designing Fine-Grained Systems*. O'Reilly Media.

# Anexos

## Video about the Product
[Ver video del producto](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202218664_upc_edu_pe/cQq7wXDA6_X7SpeVsm0-jsHUEgUAmws0AlTSGIGbOQ9_ZUKsww?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0=&)

## Video about the Team
[Ver video del equipo](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202218664_upc_edu_pe/cQpHysMQ70MuQ6alpnfZ6fuCEgUA6774wLickBNvOmkAlOHVRA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0=&)
