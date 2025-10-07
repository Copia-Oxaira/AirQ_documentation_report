# CAPITULO IV: Solution Software Design

## 4.1. Strategic-Level Domain-Driven Design
### 4.1.1. Design-LevelEvent Storming

Para la elaboración del EventStorming, el equipo se organizó para encontrar una primera aproximación almodelado del dominio de nuestro proyecto.

Más detalle en: [Miro](https://miro.com/app/board/uXjVJF8TGBw=/?share_link_id=973173365533)

<img src= "img/Event_Storming.jpg">

#### 4.1.1.1. Candidate Context Discovery.

A partir del EventStorming realizado en Miro, nuestro equipo llevó a cabo una sesión de Candidate ContextDiscovery para identificar los bounded contexts de nuestra solución. Utilizamos principalmente la técnicalook-for-pivotal-events durante la sesión.

| Contexto candidato             | Descripción (alcance del dominio)                                                                 | Historias de Usuario que lo sustentan |
|--------------------------------|--------------------------------------------------------------------------------------------------|---------------------------------------|
| **Identity & Access (IAM)**    | Registro, inicio/cierre de sesión, recuperación/cambio de contraseña, gestión de perfil/contacto. Provee identidad y `claims` a todo el sistema. | US001, US002, US003, US018 |
| **Gestión de Roles & Restricciones** | Administración de roles (usuario, admin, soporte) y políticas de acceso por plan de suscripción. | US015, US019 |
| **IoT & Control de Respuesta** | Ingesta de datos desde dispositivos, ejecución de acciones manuales/automáticas y edición de parámetros de respuesta. | US005, US006, US008, US009 |
| **Notificaciones**             | Envío de alertas inmediatas, recordatorios y retorno a nivel seguro con antispam/debounce.       | US008 |
| **Reportes & Insights**        | Generación y distribución de reportes (PDF/Excel) con métricas y tendencias periódicas.           | US007 |
| **Facturación & Suscripciones**| Pasarela de pago, listado de suscripciones, historial de pagos, estado de suscripciones activas. | US013, US014, US016, US017 |
| **Soporte & Autoayuda**        | Atención al usuario vía chat, FAQ y datos de contacto de soporte.                                | US010, US011, US012 |

---

#### 4.1.1.2. Domain Message Flows Modeling

Los Domain Message Flows modelan las interacciones entre los diferentes bounded contexts, mostrandocómo se comunican entre sí mediante comandos, eventos y consultas. A continuación, presentamos los flujosde mensaje para cuatro escenarios clave de nuestra aplicación:

| Comando              | Evento(s) resultante(s)                     | Productor              | Consumidor(es)                        |
|----------------------|----------------------------------------------|------------------------|---------------------------------------|
| `RegisterUser`         | `UserRegistered`                              | IAM                    | Roles & Restricciones, Auditoría      |
| `LoginUser`            | `LoginSucceeded` / `LoginFailed`                | IAM                    | Auditoría                             |
| `UpdateProfile`        | `UserProfileUpdated`                          | IAM                    | Auditoría                             |
| `UpdateContactInfo`    | `ContactInfoUpdated`                          | IAM                    | Notificaciones                        |
| `AssignRole`           | `RoleAssigned`                                | Roles & Restricciones  | IAM, Auditoría                        |
| `SetRestriction`       | `RestrictionApplied`                          | Roles & Restricciones  | Frontend, Auditoría                   |
| `UploadReading`        | `ReadingUploaded`                             | IoT                    | Reglas, Reportes                      |
| `TriggerManualAction`  | `ManualActionExecuted` / `ManualActionFailed`   | IoT                    | Auditoría, Historial                  |
| `TriggerAutoAction`    | `AutoActionExecuted` / `AutoActionFailed`       | IoT                    | Notificaciones, Auditoría             |
| `UpdateThreshold`      | `ThresholdUpdated`                            | IoT                    | Auditoría                             |
| `RaiseAlert`           | `AlertRaised`                                 | IoT/Notificaciones     | Usuario, Auditoría                    |
| `GenerateReport`       | `ReportGenerated`                             | Reportes               | Usuario, Notificaciones               |
| `SendReport`           | `ReportSent`                                  | Reportes               | Usuario, Auditoría                    |
| `MakePayment`          | `PaymentSucceeded` / `PaymentFailed`            | Facturación            | Suscripciones, Auditoría              |
| `UpdateSubscription`   | `SubscriptionUpdated`                         | Suscripciones          | Frontend, Notificaciones              |
| `RecordPayment`        | `PaymentRecorded`                             | Facturación            | Auditoría                             |
| `OpenChat`             | `ChatOpened`                                  | Soporte                | Auditoría                             |
| `ChatFailed`           | `ChatUnavailable`                             | Soporte                | Auditoría                             |

---

#### 4.1.1.3. Bounded Context Canvases.

Los Bounded Context Canvases son herramientas visuales que nos permiten documentar las característicasfundamentales de cada contexto delimitado, capturando su propósito estratégico, modelo de dominio,lenguaje ubicuo, políticas y relaciones con otros contextos. A continuación, presentamos los canvases paranuestros cuatro bounded contexts identificados, que nos ayudaron a definir claramente las responsabilidadesy límites de cada uno.

| Contexto                        | Propósito                                                              | Responsabilidades principales                                      | Entidades / Aggregates                     | Eventos emitidos                                                                 |
|---------------------------------|------------------------------------------------------------------------|----------------------------------------------------------------------|--------------------------------------------|----------------------------------------------------------------------------------|
| **Identity & Access (IAM)**     | Autenticar/autorizar usuarios y gestionar perfiles.                     | Registro, login/logout, recuperación de credenciales, edición de datos de contacto. | User, Credential, Session, ContactInfo     | UserRegistered, LoginSucceeded, LoginFailed, UserProfileUpdated, ContactInfoUpdated |
| **Gestión de Roles & Restricciones** | Asignar roles y aplicar restricciones por suscripción/rol.             | Gestión de permisos, control de features premium.                    | Role, RestrictionPolicy                     | RoleAssigned, RestrictionApplied                                                 |
| **IoT & Control de Respuesta**  | Gestionar dispositivos, ingesta de lecturas, ejecutar acciones manuales/automáticas. | Lecturas, umbrales, reglas, historial de acciones.                   | Device, Reading, Rule, Action, Threshold    | ReadingUploaded, ManualActionExecuted, AutoActionExecuted, ThresholdUpdated, AlertRaised |
| **Notificaciones**              | Comunicar alertas, recordatorios y retornos a seguro.                   | Push/email, antispam, preferencias de usuario.                       | Notification, Alert, Reminder               | AlertRaised, NotificationSent, NotificationFailed                                |
| **Reportes & Insights**         | Componer y distribuir reportes periódicos.                              | Generación de PDF/Excel, almacenamiento histórico.                   | Report, Metric                              | ReportGenerated, ReportSent                                                      |
| **Facturación & Suscripciones** | Procesar pagos y controlar suscripciones.                               | Transacciones, historial, planes activos.                            | Payment, Subscription                       | PaymentSucceeded, SubscriptionUpdated, PaymentRecorded                           |
| **Soporte & Autoayuda**         | Resolver dudas de usuarios vía chat/FAQ.                                | Chat, base de FAQs, datos de contacto.                               | ChatSession, FAQEntry                       | ChatOpened, ChatUnavailable                                                      |

---

### 4.1.2. Context Mapping.

Después de identificar nuestros bounded contexts a través del EventStorming, procedimos a analizar lasrelaciones entre ellos para desarrollar un context mapping efectivo. Este proceso fue crucial para entendercómo los diferentes contextos interactúan entre sí y para definir claramente sus responsabilidades y límites


| Origen (Upstream)        | Destino (Downstream)     | Tipo de relación             | Estilo de integración          | Motivo/Contrato                                         |
|---------------------------|--------------------------|------------------------------|--------------------------------|---------------------------------------------------------|
| **IAM**                  | Todos                    | Conformist                  | OIDC/JWT + Webhooks            | Todos aceptan identidad/claims tal como IAM los publica. |
| **Roles & Restricciones**| Frontend                 | Customer/Supplier           | REST + JWT Claims              | Habilita/limita funcionalidades según rol/plan.         |
| **IoT**                  | Reportes                 | Customer/Supplier           | Stream de lecturas + ETL       | Datos crudos procesados en métricas/insights.           |
| **IoT**                  | Notificaciones           | Partnership                 | Pub/Sub eventos `alert.*`      | SLA de baja latencia para alertas críticas.             |
| **Facturación**          | Suscripciones            | Customer/Supplier + ACL     | REST + eventos `billing.*`     | Estado de pago actualiza features habilitados.          |
| **Reportes**             | Notificaciones           | Customer/Supplier           | Evento `report.ready`          | Aviso de disponibilidad de reporte.                     |
| **Soporte**              | IAM                      | Conformist                  | REST                           | Chat vinculado a identidad del usuario.                 |
| **Todos**                | Auditoría                | Conformist                  | Event-sourcing ligero          | Trazabilidad completa.                                  |

---

## Diagrama lógico
<img src="img/context_mapping.jpeg">

### 4.1.3. Software Architecture.
#### 4.1.3.1. Software Architecture System Landscape Diagram.
<img src="img/landscapeDiagram.JPG">

#### 4.1.3.2. Software Architecture Context Level Diagrams.
<img src="img/ContextDiagram.JPG">

#### 4.1.3.2. Software Architecture Container Level Diagrams.
<img src="img/ContainerDiagram.JPG">

#### 4.1.3.3. Software Architecture Deployment Diagrams.
<img src="img/DeploymentDiagram.JPG">


## 4.2. Tactical-Level Domain-Driven Design

### 4.2.1. Bounded Context: < Bounded Context IAM >
#### 4.2.1.1. Domain Layer.

* **Entidades principales**

  * `User`: representa a un usuario autenticado.
  * `Role`: define los permisos y accesos.
  * `Permission`: reglas específicas de autorización.
  * `AuthToken`: credenciales temporales (JWT o similar).

* **Servicios de dominio**

  * `AuthenticationService`: lógica de login/registro.
  * `AuthorizationService`: validación de permisos y roles.

* **Value Objects**

  * `Email`, `PasswordHash`.

---

#### 4.2.1.2. Interface Layer

* **Controladores REST**

  * `AuthController` → `/auth/register`, `/auth/login`
  * `RoleController` → `/roles`

* **DTOs**

  * `RegisterRequest`, `LoginRequest`, `AuthResponse`, `RoleDTO`.

---

#### 4.2.1.3. Application Layer

* **Casos de uso**

  * `RegisterUserCommand`
  * `LoginUserCommand`
  * `AssignRoleCommand`

* **Puertos (interfaces)**

  * `UserRepositoryPort`
  * `TokenProviderPort`

---

#### 4.2.1.4. Infrastructure Layer

* **Adaptadores**

  * `JpaUserRepository`
  * `JwtProvider`
  * `BCryptPasswordEncoder`

* **Persistencia**

  * Tabla `users`
  * Tabla `roles`
  * Tabla `permissions`
  * Tabla intermedia `user_roles`


#### 4.2.1.5. Bounded Context Software Architecture Component Level Diagrams.

<img src="img/BC1_Component.JPG">

#### 4.2.1.6. Bounded Context Software Architecture Code Level Diagrams.
#### 4.2.1.6.1. Bounded Context Domain Layer Class Diagrams.

<img src="img/BC1_ClassDiagram.JPG">

#### 4.2.1.6.2. Bounded Context Database Design Diagram.

<img src="img/BC1_DatabaseDiagram.JPG">

### 4.2.2. Bounded Context: <Bounded Context Subscription>
#### 4.2.2.1. Domain Layer.

### 4.2.2. Bounded Context: Subscription Management
#### 4.2.2.1. Domain Layer.
**Propósito:** Gestionar el ciclo de vida de las suscripciones (crear, activar, renovar, suspender, cancelar) y exponer el estado/plan vigente para habilitar o restringir funcionalidades.

**Aggregates / Entidades**
- **Subscription**: `id`, `userId`, `planId`, `status` (PENDING|ACTIVE|SUSPENDED|CANCELLED|EXPIRED), `startAt`, `endAt`, `renewalPolicy` (AUTO|MANUAL), `lastPaymentId`.
- **Plan**: `planId`, `name`, `price` (Money), `currency`, `billingCycle` (MONTHLY|YEARLY), `features[]`, `limits{ key:value }`.
- **FeatureFlag** (opcional catálogo): `code`, `description`, `isPremium`, `constraints`.

**Value Objects (opcionales)**
- **Money**: `amount`, `currency`.
- **Period**: `startAt`, `endAt`.

**Servicios de Dominio**
- **SubscriptionPolicyService**: reglas de activación/renovación/suspensión, cálculo de expiración.

**Eventos de Dominio (emitidos)**
- `SubscriptionCreated`, `SubscriptionActivated`, `SubscriptionRenewed`, `SubscriptionSuspended`, `SubscriptionCancelled`, `SubscriptionExpired`, `SubscriptionUpdated`.

**Comandos (use cases)**
- `CreateSubscription(userId, planId)`
- `ActivateSubscription(subscriptionId, paymentId?)`
- `RenewSubscription(subscriptionId)`
- `SuspendSubscription(subscriptionId, reason)`
- `CancelSubscription(subscriptionId)`
- `UpdateSubscriptionPlan(subscriptionId, newPlanId)`

#### 4.2.2.2. Interface Layer.
**APIs (REST/GraphQL sugeridos)**
- **Queries**
  - `GET /subscriptions` → lista todas las suscripciones del usuario (US014).
  - `GET /subscriptions/active` → lista suscripciones activas (US017).
  - `GET /plans` → lista de planes disponibles.
- **Commands**
  - `POST /subscriptions` → crea suscripción con `userId`, `planId`.
  - `POST /subscriptions/{id}:activate`
  - `POST /subscriptions/{id}:renew`
  - `POST /subscriptions/{id}:suspend`
  - `POST /subscriptions/{id}:cancel`
  - `PATCH /subscriptions/{id}/plan` → cambiar plan.

**Mensajería**
- **In**: `payment.succeeded`, `payment.failed` (desde Payment Management).
- **Out**: `subscription.*` (para Roles & Restricciones y Notificaciones).

**DTOs**
- `SubscriptionViewDTO`, `PlanViewDTO`.

#### 4.2.2.3. Application Layer.
**Servicios de Aplicación**
- **SubscriptionAppService**
  - Orquesta casos de uso.
  - Maneja consistencia con pagos (idempotencia por `lastPaymentId`).
  - Publica eventos `subscription.*`.

**Handlers**
- **PaymentSucceededHandler**: activa/renueva suscripción.
- **PaymentFailedHandler**: deja suscripción en `PENDING` o dispara suspensión si corresponde.

**Transaccionalidad**
- Outbox/Transactional Events para publicar `subscription.*` sin perder eventos.

#### 4.2.2.4. Infrastructure Layer.
**Adapters / Repositorios**
- `SubscriptionRepository`, `PlanRepository`.
- **Event Bus** (Kafka/RabbitMQ) para `subscription.*`.
- **Outbox** (tabla `outbox_events`).
- **Persistencia**: PostgreSQL.

**Observabilidad**
- Métricas: altas/renovaciones/suspensiones por periodo.
- Trazas: correlación por `subscriptionId` y `userId`.



#### 4.2.2.5. Bounded Context Software Architecture Component Level Diagrams.
<img src= "img/Subscription%20Management%20—%20Component%20Level.png">

#### 4.2.2.6. Bounded Context Software Architecture Code Level Diagrams.
#### 4.2.2.6.1. Bounded Context Domain Layer Class Diagrams.
<img src= "img/Subscription%20Management%20—%20Class%20Diagram.png">

#### 4.2.2.6.2. Bounded Context Database Design Diagram.
<img src= "img/Subscription%20Management%20—%20ER.png">


### 4.2.3. Bounded Context: Payment Management
#### 4.2.3.1. Domain Layer.
**Propósito:** Orquestar el checkout con el PSP, registrar transacciones, emitir comprobantes y exponer el historial de pagos.

**Aggregates / Entidades**
- **Payment**: `paymentId`, `userId`, `subscriptionId`, `amount` (Money), `currency`, `method`, `status` (INITIATED|SUCCEEDED|FAILED), `pspRef`, `createdAt`, `updatedAt`.
- **Receipt**: `paymentId`, `receiptNumber`, `issuedAt`, `pdfUrl|blobRef`.
- **CheckoutSession** (transitoria): `sessionId`, `userId`, `subscriptionId`, `expiresAt`, `pspSessionRef`.

**Eventos de Dominio**
- `PaymentInitiated`, `PaymentSucceeded`, `PaymentFailed`, `PaymentRecorded`, `ReceiptGenerated`.

**Servicios de Dominio**
- **PaymentPolicy**: idempotencia por `pspRef`, validaciones de monto/moneda.

**Comandos (use cases)**
- `MakePayment(userId, subscriptionId, planSnapshot)`
- `RecordPayment(pspRef, status, amount, currency)` *(webhook)*
- `RequestReceipt(paymentId)`

#### 4.2.3.2. Interface Layer.
**APIs (REST sugeridos)**
- **Commands**
  - `POST /payments/checkout` → crea sesión de pago y redirige al PSP (US013).
  - `POST /payments/webhook` → endpoint para notificaciones del PSP.
  - `POST /payments/{id}/receipt` → genera/descarga comprobante.
- **Queries**
  - `GET /payments/history` → historial de pagos del usuario (US016).

**Mensajería**
- **Out**: `payment.succeeded`, `payment.failed`, `payment.recorded` (para Subscription Management y Auditoría).
- **In**: notificaciones **server-to-server** del PSP (webhook).

**DTOs**
- `PaymentViewDTO`, `ReceiptDTO`, `CheckoutSessionDTO`.

#### 4.2.3.3. Application Layer.
**Servicios de Aplicación**
- **PaymentAppService**
  - Crea **checkout** con el PSP (tarjeta/billetera).
  - Procesa **webhooks** con idempotencia (`pspRef`).
  - Publica eventos `payment.*`.
  - Dispara generación de **Receipt** si `SUCCEEDED`.

**Handlers**
- **WebhookHandler**: valida firma/secret del PSP, registra y actualiza `Payment.status`.

**Transaccionalidad**
- Outbox para asegurar publicación de `payment.*` tras confirmar persistencia.

#### 4.2.3.4. Infrastructure Layer.
**Adapters / Integraciones**
- **PSPClient** (Stripe/MercadoPago/Culqi, etc.): creación de sesiones, validación de firma de webhook.
- `PaymentRepository`, `ReceiptRepository`, `CheckoutSessionStore`.
- **Storage** de comprobantes: S3/Blob + `pdfUrl`.
- **Event Bus** (Kafka/RabbitMQ) + **Outbox**.
- **DB**: PostgreSQL.

**Seguridad / Cumplimiento**
- No almacenar PAN/CVV (PCI-DSS). Usar **tokens** del PSP.
- Webhook con **firma HMAC** y rotación de secrets.

#### 4.2.3.5. Bounded Context Software Architecture Component Level Diagrams.
<img src= "img/Payment%20Management%20—%20Component%20Level.png">

#### 4.2.3.6. Bounded Context Software Architecture Code Level Diagrams.
#### 4.2.3.6.1. Bounded Context Domain Layer Class Diagrams.
 <img src= "img/Payment%20Management%20—%20Class%20Diagram.png">
 
#### 4.2.3.6.2. Bounded Context Database Design Diagram.
<img src= "img/Payment%20Management%20—%20ER.png">

### 4.2.4. Bounded Context: User Profile <Bounded Context User Profile>

#### 4.2.4.1. Domain Layer.
Se identificaron en la capa del dominio un entidad/aggregate esencial para la gestion del perfil del usuario:

**Aggregate User:**
| Nombre | Tipo              | Propósito                                               |
|--------|-------------------|---------------------------------------------------------|
| User   | Aggregate/Entity  | Define los datos a modificar en el perfil del usuario. |

**Atributos de User:**
| Nombre   | Tipo de dato | Visibilidad | Propósito                                     |
|----------|--------------|-------------|-----------------------------------------------|
| Id       | Long         | Private     | Identificador único del usuario dentro del Sistema. |
| UserName | String       | Private     | Nombre de usuario único.                      |
| Password | String       | Private     | Contraseña cifrada para autenticación.        |
| Email    | String       | Private     | Correo electrónico asociado.                  |
| PhoneNumber    | int       | Private     | Numero de contacto del usuario                 |
| Role    | Enum       | Private     | Rol del usuario                |

**Métodos de User:**
| Nombre          | Tipo de retorno | Visibilidad | Propósito                                                |
|-----------------|-----------------|-------------|----------------------------------------------------------|
| updateProfile   | Void            | Public      | Actualiza los datos del Usuario                          |
| getProfile      | User            | Public      | Retorna los datos del perfil del usuario                 |
| changePassword  | Void            | Public      | Permite modificar la contraseña del usuario              |





#### 4.2.4.2. Interface Layer.

**Clase UserController:**

| Nombre | Tipo              | Propósito                                               |
|--------|-------------------|---------------------------------------------------------|
| UserController   | Controller  | Permite acceder y modificar atributos del usuario autenticado en la plataforma.. |


**Métodos de UserController:**
| Nombre        | Tipo de retorno | Visibilidad | Propósito                                     |
|---------------|-----------------|-------------|-----------------------------------------------|
| getProfile    | IActionResult   | Public      | Retorna los datos del usuario autenticado.    |
| upgradeToPremium  | IActionResult   | Public      | Cambia el tipo de cuenta del usuario a Premium.   |
| changePassword  | IActionResult   | Public      | Cambia la contraseña del usuario autenticado.   |

#### 4.2.4.3. Application Layer.
### 4.2.4.3. Application Layer

**Patrón:** CQRS liviano con *Use Cases* orquestando el dominio.

**Use Cases (Commands/Queries):**
- `GetProfileQuery` → `UserProfileDto`
- `UpdateProfileCommand` → `UserProfileDto`
- `ChangePasswordCommand` → `void`

**Orquestación (ejemplos):**
- **UpdateProfileCommandHandler**
  1. Carga `User` por `UserId` (Repo).
  2. Invoca `user.updateProfile(newEmail, newUserName, newPhone)`.
  3. Verifica unicidad (`UserUniquenessChecker`).
  4. Persiste (transacción).
  5. Publica `UserProfileUpdated`.

- **ChangePasswordCommandHandler**
  1. Carga `User`.
  2. `user.changePassword(current, new, passwordPolicy, hasher)`.
  3. Persiste y publica `UserPasswordChanged`.

**Servicios/Policies de aplicación:**
- `PasswordHasher` (Argon2id/bcrypt)
- `PasswordPolicy` (complejidad, historial opcional)
- `UserUniquenessChecker` (consulta por username/email)
- `AuditService` (graba eventos de auditoría)
- `Mapper` (Domain → DTO)

**Eventos de Dominio:**
- `UserProfileUpdated { userId, changedFields }`
- `UserPasswordChanged { userId}`

**Cross-cutting:**
- Autorización: *Owner* o *Admin* para auditoría.
- Idempotencia (vía `If-Match` ETag opcional).
- Observabilidad: métricas `user_profile_update_total`, latencias.


#### 4.2.4.4. Infrastructure Layer.
**Persistencia:**
- `UserRepository` (ORM: Prisma/EF/Hibernate).
- Tabla `users` (ver diagrama DB).
- Índices únicos: `user_name`, `email`.
- Tabla `password_reset_tokens` (opcional futuro).

#### 4.2.4.5. Bounded Context Software Architecture Component Level Diagrams.
<img src='img/B4_UserCont_Component.png'>

#### 4.2.4.6. Bounded Context Software Architecture Code Level Diagrams.

#### 4.2.4.6.1. Bounded Context Domain Layer Class Diagrams.

<img src = 'img/B4_UserCont_DomainDiagram.png'>

#### 4.2.4.6.2. Bounded Context Database Design Diagram.

<img src = 'img/B4_UserCont_DataBaseDiagram.png'>

### 4.2.5. Bounded Context: <Bounded Context Content>
#### 4.2.5.1. Domain Layer.
- **Entidades principales:**
  - `ContentRestriction`: define políticas y reglas sobre qué contenido puede ser accedido según rol, suscripción o condiciones del sistema.
  - `ContentResource`: representa un recurso o material disponible (ej. guía, documento, módulo).
  - `Policy`: conjunto de reglas aplicables sobre los contenidos.

- **Agregados:**
  - `ContentPolicyAggregate`: agrupa restricciones y reglas que determinan la visibilidad de materiales.
  
- **Servicios de dominio:**
  - `ContentAccessService`: determina si un usuario puede acceder a un recurso en base a suscripción, rol y restricciones.
  - `RestrictionValidationService`: valida políticas aplicadas a usuarios.

- **Eventos de dominio:**
  - `RestrictionApplied`
  - `RestrictionUpdated`
  - `ContentAccessDenied`

#### 4.2.5.2. Interface Layer.

- **REST API Endpoints:**
  - `GET /content/resources/{id}` → obtener recurso si el usuario tiene permisos.
  - `POST /content/restrictions` → crear una nueva restricción.
  - `PUT /content/restrictions/{id}` → modificar restricción.
  - `GET /content/restrictions` → listar restricciones aplicadas.

- **DTOs (Data Transfer Objects):**
  - `ContentResourceDTO { id, title, type, accessLevel }`
  - `RestrictionDTO { id, type, condition, value }`
  - `PolicyDTO { id, restrictions[] }`

- **Adaptadores:**
  - REST Controller → traduce requests HTTP en comandos.
  - DTO Mapper → transforma entidades ↔ DTOs.

#### 4.2.5.3. Application Layer.

- **Casos de uso:**
  - `ApplyRestrictionCommand`
  - `UpdateRestrictionCommand`
  - `GetContentResourceQuery`
  - `ListRestrictionsQuery`

- **Servicios de aplicación:**
  - `ContentRestrictionAppService`: orquesta la lógica de aplicación de restricciones.
  - `ContentAccessAppService`: consulta y valida acceso a materiales.

- **Manejadores de comandos/eventos:**
  - `ApplyRestrictionHandler`
  - `UpdateRestrictionHandler`
  - `ContentAccessDeniedHandler`

#### 4.2.5.4. Infrastructure Layer.

- **Persistencia:**
  - Repositorios:  
    - `ContentResourceRepository` (ej. tablas `content_resources`)  
    - `RestrictionRepository` (ej. tablas `restrictions`)  
    - `PolicyRepository` (ej. tablas `policies`)  

- **Integraciones:**
  - Conexión con **IAM BC** para validar roles y permisos.
  - Conexión con **Subscription BC** para validar estado de la suscripción activa.
  
- **Proveedores externos:**
  - Base de datos relacional (PostgreSQL / MySQL).
  - Cache (Redis) para validar accesos rápidos.

#### 4.2.5.5. Bounded Context Software Architecture Component Level Diagrams.

<img src="img/BC5_ComponentDiagram.JPG">

#### 4.2.5.6. Bounded Context Software Architecture Code Level Diagrams.
#### 4.2.5.6.1. Bounded Context Domain Layer Class Diagrams.

<img src="img/BC5_ClassDiagram.JPG">

#### 4.2.5.6.2. Bounded Context Database Design Diagram.

<img src="img/BC5_DatabaseDiagram.JPG">

### 4.2.6. Bounded Context: <Bounded Context Notification>

En este contexto, **AirQ** define los elementos fundamentales para la gestión de **notificaciones y comunicación** dentro del producto.

Este Bounded Context se encarga de:
* Entregar información relevante a los usuarios.
* Enviar alertas internas (*in-app*) y externas (*correo electrónico*).
* Garantizar que los usuarios reciban recordatorios y avisos oportunos relacionados con la **calidad del aire** y otros eventos importantes.

Este contexto está directamente relacionado con la **experiencia del usuario**, ya que asegura la difusión de mensajes críticos como alertas ambientales, recordatorios de suscripción y actualizaciones de estado.

---

#### 4.2.6.1. Domain Layer.

La capa de dominio encapsula las reglas de negocio relacionadas con notificaciones:

* **Notification** : entidad que representa una notificación, con atributos:

  * `notificationId`
  * `userId`
  * `message`
  * `type`
  * `status`
  * `createdAt`

* **NotificationId**: objeto de valor que encapsula el identificador único de la notificación.

* **NotificationType**: enumeración → `IN_APP`, `EMAIL`, `ALERT`.

* **NotificationStatus**: enumeración → `PENDING`, `SENT`, `READ`.

* **AlertRule** : entidad que define condiciones para generar notificaciones automáticas (ejemplo: *cuando la calidad del aire supere cierto umbral*).

* **NotificationAggregate**: agregado raíz que asegura consistencia en la creación y actualización de notificaciones.

* **NotificationFactory**: fábrica que crea instancias válidas de `Notification`.

* **INotificationRepository**: interfaz para persistencia y consulta de notificaciones.

* **INotificationDomainService**: servicio de dominio que encapsula lógica transversal (ej. programación de recordatorios, validación de duplicados).

---

#### 4.2.6.2. Interface Layer.

Capa que expone la funcionalidad al exterior:

* **NotificationController**: controlador REST para:

  * Crear notificaciones.
  * Listar notificaciones de un usuario.
  * Marcar como leídas.

* **CommunicationController**: controlador REST para envío de correos y recordatorios externos.

**DTOs principales:**

* `CreateNotificationRequest` → datos para crear una notificación.
* `SendEmailRequest` → destinatario, asunto y cuerpo del correo.
* `NotificationResponse` → datos devueltos al cliente con la info de la notificación.

---

#### 4.2.6.3. Application Layer.

Coordina los casos de uso del dominio:

**Commands:**

* `CreateNotificationCommand` → crear una notificación (*in-app* o alerta).
* `SendEmailCommand` → enviar un correo.
* `MarkNotificationAsReadCommand` → actualizar estado a *READ*.

**Handlers:**

* `CreateNotificationHandler` → crea y persiste notificaciones.
* `SendEmailHandler` → orquesta el envío de correos.
* `MarkNotificationAsReadHandler` → actualiza estado de notificaciones.

**Events:**

* `NotificationCreatedEvent`
* `NotificationSentEvent`
* `NotificationReadEvent`

**Event Handler:**

* `NotificationEventHandler` → escucha eventos y dispara acciones (ej. alertas automáticas cuando la calidad del aire es crítica).

---

#### 4.2.6.4. Infrastructure Layer.

Implementación de persistencia y servicios externos:

* **NotificationRepositoryPostgres** → implementación de `INotificationRepository` en PostgreSQL.
* **EmailSenderSMTP** → servicio para envío de correos electrónicos (SMTP, SendGrid, Mailgun).
* **InAppNotificationService** → entrega notificaciones internas mediante WebSockets o Firebase.
* **SchedulerService** → programación de recordatorios periódicos (ej. alertas diarias de calidad del aire).

---

#### 4.2.6.5. Bounded Context Software Architecture Component Level Diagrams.

<img src="img/BoundedContextNotification_ArchitectureComponentLevelDiagrams.png">

#### 4.2.6.6. Bounded Context Software Architecture Code Level Diagrams.
#### 4.2.6.6.1. Domain Layer Class Diagram

<img src="img/BoundedContextNotification_LayerClassDiagram.png">

#### 4.2.6.6.2. Database Design Diagram

<img src="img/BoundedContextNotification_DatabaseDesignDiagram.png">

### 4.2.7. Bounded Context: <Bounded Context Support>
#### 4.2.7.1. Domain Layer.

El **Domain Layer** define las entidades, objetos de valor y servicios de dominio que representan el conocimiento central del contexto de soporte.

## Clases principales

- **SupportRequest**
  - Representa una solicitud de soporte en el chat.
  - Atributos: `id`, `userId`, `message`, `timestamp`, `status`.

- **FAQ**
  - Representa una pregunta frecuente y su respuesta.
  - Atributos: `id`, `question`, `answer`, `category`.

- **SupportContact**
  - Representa la información de contacto del equipo de soporte.
  - Atributos: `id`, `phone`, `email`, `hours`.

- **SupportService**
  - Servicio de dominio que gestiona las solicitudes de soporte, FAQs y datos de contacto.
  - Métodos: `createSupportRequest`, `getFAQs`, `getSupportContacts`.


#### 4.2.7.2. Interface Layer.

El **Interface Layer** se encarga de exponer los endpoints de interacción entre los usuarios y el sistema de soporte.

## Elementos principales

- **SupportController**
  - Proporciona endpoints REST o GraphQL.
  - Métodos: `startChat(userId, message)`, `getFAQs()`, `getContactInfo()`.

#### 4.2.7.3. Application Layer.

El **Application Layer** contiene la lógica de casos de uso del sistema de soporte.

## Servicios principales

- **ChatService**
  - Maneja la comunicación en tiempo real entre usuario y soporte.
  - Métodos: `sendMessage(userId, message)`, `receiveMessage(supportId, message)`.

- **FAQService**
  - Gestiona las consultas sobre preguntas frecuentes.
  - Métodos: `listFAQs()`, `searchFAQ(query)`.

- **ContactInfoService**
  - Expone la información de contacto del soporte.
  - Métodos: `getSupportContacts()`.


#### 4.2.7.4. Infrastructure Layer.

El **Infrastructure Layer** se encarga de la persistencia de datos y la integración con otros sistemas de soporte.

## Repositorios principales

- **SupportRepository**
  - Persiste las solicitudes de soporte.
  - Métodos: `saveRequest(SupportRequest)`, `findByUserId(userId)`.

- **FAQRepository**
  - Persiste y recupera preguntas frecuentes.
  - Métodos: `findAll()`, `findByCategory(category)`.

- **ContactRepository**
  - Persiste y recupera datos de contacto.
  - Métodos: `findAll()`.

#### 4.2.7.5. Bounded Context Software Architecture Component Level Diagrams.

<img src="img/BC7_ComponentDiagram.JPG">

#### 4.2.7.6. Bounded Context Software Architecture Code Level Diagrams.
#### 4.2.7.6.1. Bounded Context Domain Layer Class Diagrams.

<img src="img/BC7_ClassDiagram.JPG">

#### 4.2.7.6.2. Bounded Context Database Design Diagram.

<img src="img/BC7_DatabaseDiagram.JPG">



