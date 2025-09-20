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

### 4.2.1. Bounded Context: <Bounded Context IAM>
#### 4.2.1.1. Domain Layer.
#### 4.2.1.2. Interface Layer.
#### 4.2.1.3. Application Layer.
#### 4.2.1.4. Infrastructure Layer.
#### 4.2.1.5. Bounded Context Software Architecture Component Level Diagrams.
#### 4.2.1.6. Bounded Context Software Architecture Code Level Diagrams.
#### 4.2.1.6.1. Bounded Context Domain Layer Class Diagrams.
#### 4.2.1.6.2. Bounded Context Database Design Diagram.

### 4.2.2. Bounded Context: <Bounded Context Subscription>
#### 4.2.2.1. Domain Layer.
#### 4.2.2.2. Interface Layer.
#### 4.2.2.3. Application Layer.
#### 4.2.2.4. Infrastructure Layer.
#### 4.2.2.5. Bounded Context Software Architecture Component Level Diagrams.
#### 4.2.2.6. Bounded Context Software Architecture Code Level Diagrams.
#### 4.2.2.6.1. Bounded Context Domain Layer Class Diagrams.
#### 4.2.2.6.2. Bounded Context Database Design Diagram.

### 4.2.3. Bounded Context: <Bounded Context Payment>
#### 4.2.3.1. Domain Layer.
#### 4.2.3.2. Interface Layer.
#### 4.2.3.3. Application Layer.
#### 4.2.3.4. Infrastructure Layer.
#### 4.2.3.5. Bounded Context Software Architecture Component Level Diagrams.
#### 4.2.3.6. Bounded Context Software Architecture Code Level Diagrams.
#### 4.2.3.6.1. Bounded Context Domain Layer Class Diagrams.
#### 4.2.3.6.2. Bounded Context Database Design Diagram.

### 4.2.4. Bounded Context: <Bounded Context User Profile>
#### 4.2.4.1. Domain Layer.
#### 4.2.4.2. Interface Layer.
#### 4.2.4.3. Application Layer.
#### 4.2.4.4. Infrastructure Layer.
#### 4.2.4.5. Bounded Context Software Architecture Component Level Diagrams.
#### 4.2.4.6. Bounded Context Software Architecture Code Level Diagrams.
#### 4.2.4.6.1. Bounded Context Domain Layer Class Diagrams.
#### 4.2.4.6.2. Bounded Context Database Design Diagram.

### 4.2.5. Bounded Context: <Bounded Context Content>
#### 4.2.5.1. Domain Layer.
#### 4.2.5.2. Interface Layer.
#### 4.2.5.3. Application Layer.
#### 4.2.5.4. Infrastructure Layer.
#### 4.2.5.5. Bounded Context Software Architecture Component Level Diagrams.
#### 4.2.5.6. Bounded Context Software Architecture Code Level Diagrams.
#### 4.2.5.6.1. Bounded Context Domain Layer Class Diagrams.
#### 4.2.5.6.2. Bounded Context Database Design Diagram.

### 4.2.6. Bounded Context: <Bounded Context Notification>
#### 4.2.6.1. Domain Layer.
#### 4.2.6.2. Interface Layer.
#### 4.2.6.3. Application Layer.
#### 4.2.6.4. Infrastructure Layer.
#### 4.2.6.5. Bounded Context Software Architecture Component Level Diagrams.
#### 4.2.6.6. Bounded Context Software Architecture Code Level Diagrams.
#### 4.2.6.6.1. Bounded Context Domain Layer Class Diagrams.
#### 4.2.6.6.2. Bounded Context Database Design Diagram.


### 4.2.X. Bounded Context: <Bounded Context Support>
#### 4.2.X.1. Domain Layer.
#### 4.2.X.2. Interface Layer.
#### 4.2.X.3. Application Layer.
#### 4.2.X.4. Infrastructure Layer.
#### 4.2.X.5. Bounded Context Software Architecture Component Level Diagrams.
#### 4.2.X.6. Bounded Context Software Architecture Code Level Diagrams.
#### 4.2.X.6.1. Bounded Context Domain Layer Class Diagrams.
#### 4.2.X.6.2. Bounded Context Database Design Diagram.

