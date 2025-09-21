# CAPITULO 1: INTRODUCCIÓN
## 1.1 Startup Profile




### 1.1.1 Descripción del Startup
Oxaira es una startup que busca innovar en el campo de desarrollo de soluciones con tecnologías IOT (Internet of Things) con aplicaciones y dispositivos que promueven la calidad de vida para la comunidad. En este sentido, nos comprometemos a utilizar los conocimientos adquiridos a lo largo de nuestra formación profesional, junto a las buenas prácticas para cumplir con el objetivo. A partir de lo descrito previamente presentamos a los miembros del equipo y el producto a presentar.
### 1.1.2 Perfiles de integrantes del equipo

|Foto del integrante | Nombre y Apellido | Codigo | Descripción de la carrera | Perfil Profesional |
| -------- | --------- | --------- | ---------- | ------------ |
| <img src="img/renato-profile.JPG"> | Renato German Reyes Valenzuela | U20221B471 | La carrera de Ingeniería de Software en la UPC prepara a los estudiantes para poder desarrollar, mantener y gestionar soluciones basadas en Software | Soy Renato German Reyes Valenzuela, estudiante del 8vo ciclo de la carrera de Ingenieria de Software en la Universidad Peruana de Ciencias Aplicadas, a lo largo de la carrera adquirí habilidades para el desarrollo tanto de aplicaciones de Escritorio en C, C++, Java, Python; desarrollo y gestión de Base de Datos relacionales y no relacionales; Desarrollo de aplicaciones Web fullstack: Frontend (Vue, Angular, React, HTML, CSS y JavaScript); Backend (Java, python y C#) y gestión y administración de Bases de datos y Dispositivos cloud|
|<img src="img/andres.jpg">|Andres Fernando Rodriguez Zuluoeta|U202124213|La carrera de Ingeniería de Software de la UPC brinda las herramientas para que los alumnos conciban, desarrollen y lideren la implementación de sistemas software.|Tengo 21 años, tengo conocimiento de lenguaje de programación como C ++ y Python. Me considero una persona centrada y responsable al momento de realizar trabajos en equipo.||
|<img src="img/Diego_Ramirez.jpeg"> |Diego Miguel Ramirez Ortega| U202123548 | La Ingeniería de Software de la UPC prepara a los estudiantes para crear, desarrollar y dirigir la implementación de sistemas software. |Mi nombre es Diego Ramirez, tengo 22 años y estoy estudiando la carrera de Ingeniería de Software. Tengo conocimiento en C++, python y edición de vídeo. Estoy comprometido a completar las tareas que se me asignen a tiempo y apoyar en lo que pueda en el proyecto.||
|<img src="img/Luis_Angel.jpeg">| Luis Angel Anampa Lavado|u202218664|La carrera de Ingeniería de Software de la UPC brinda las bases para diseñar y construir soluciones de software de calidad.|Soy Luis Anampa, estudiante de Ing. de Software. Manejo Python, Angular y Spring Boot. Me gusta aprender nuevas tecnologías y trabajar en equipo.||
||Johan Manuel Segura Martínez|u201910377|La carrera de Ingeniería de Software en la UPC forma ingenieros capaces de diseñar, implementar y escalar soluciones confiables y centradas en el usuario, integrando buenas prácticas de ingeniería, metodologías ágiles y servicios en la nube.|Estudiante de 9.º ciclo con enfoque en desarrollo full-stack y analítica de datos. Experiencia en PHP (Laravel), Angular, JavaScript/TypeScript, HTML/CSS, Node.js y Python; manejo de bases de datos relacionales (SQL Server, PostgreSQL). He trabajado en microservicios, APIs REST, integración con frontend moderno y construcción de dashboards. Intereses en IoT. Proactivo, orientado a resultados y a la mejora continua del código y la experiencia de usuario.||
## 1.2 Solution Profile
AirQ es una propuesta de solución tecnológica orientada a enfrentar los problemas de evaluación de la calidad del aire en Lima, una de las ciudades más contaminadas del Perú y de América Latina. La propuesta busca monitorear ambientes cerrados utilizando dispositivos basados en IoT, capaces de capturar y transmitir datos sobre la calidad del aire en tiempo real. Posteriormente, los datos son procesados mediante una arquitectura en tres capas (presentación, aplicación y datos) para organizar la información y generar respuestas que faciliten la toma de decisiones en salud, confort y seguridad ambiental.

### 1.2.1 Antecedentes y problemáticas  

- **Who (Quién):**  
  - Habitantes de Lima expuestos a altos niveles de contaminación.  
  - Instituciones educativas, centros de salud, oficinas y hogares que requieren controlar la calidad del aire en ambientes cerrados.  
  - Autoridades municipales y organismos de salud ambiental que necesitan información confiable y accesible.  

- **What (Qué):**  
  - Problemas de exposición a contaminantes como **PM2.5, PM10, dióxido de nitrógeno, monóxido de carbono y ozono**, los cuales afectan directamente la salud respiratoria y cardiovascular.  
  - Falta de sistemas accesibles y en tiempo real para monitorear la calidad del aire en espacios cerrados.  
  - Limitada conciencia ciudadana respecto al impacto de la contaminación en la salud.  

- **When (Cuándo):**  
  - Actualmente, en un contexto de incremento de enfermedades respiratorias en Lima (asma, bronquitis, alergias).  
  - En temporadas críticas, como el invierno limeño (mayo a septiembre), cuando la concentración de contaminantes tiende a aumentar por condiciones atmosféricas adversas.  
  - En ambientes laborales o escolares donde la exposición diaria prolongada puede generar efectos crónicos.  

- **How (Cómo):**  
  - A través de un **dispositivo IoT** que recoge información ambiental mediante sensores especializados.  
  - Comunicación de los datos hacia una **plataforma central** mediante redes inalámbricas seguras.  
  - Procesamiento de la información en la **capa de aplicación** y visualización de resultados en la **capa de presentación** (app/web).  
  - Generación de **alertas y reportes** que permitan acciones preventivas (ventilación, purificación, restricciones de exposición).  

- **How much (Cuánto):**  
  - Los costos iniciales pueden variar según el número de dispositivos IoT instalados, pero la propuesta se plantea como **escalable y accesible** en comparación con equipos tradicionales de monitoreo (que suelen ser costosos y poco prácticos).  
  - La inversión en AirQ se traduce en **ahorros en salud pública**, reducción de gastos médicos asociados a enfermedades respiratorias y mejora en la productividad y bienestar de los usuarios.  
  - Se proyecta un modelo de **implementación modular**, que permita a instituciones y hogares empezar con un número reducido de dispositivos y expandir según la necesidad.  

  
### 1.2.2 Lean UX Process  

#### 1.2.2.1 Lean UX Problem Statements  
Los principales problemas que justifican la propuesta de AirQ se identifican de la siguiente manera:  

1. **Falta de monitoreo accesible y en tiempo real de la calidad del aire en espacios cerrados.**  
   - Los equipos actuales son costosos, poco prácticos y no están diseñados para uso cotidiano en hogares, oficinas o instituciones educativas.  

2. **Ausencia de datos confiables que respalden la toma de decisiones sobre salud y confort ambiental.**  
   - La población y las instituciones carecen de información objetiva y oportuna sobre contaminantes críticos como PM2.5, CO o NO₂.  

3. **Baja conciencia ciudadana sobre los efectos de la contaminación del aire en la salud.**  
   - Muchas personas desconocen el impacto de la exposición prolongada a contaminantes, lo que retrasa medidas preventivas y genera mayor gasto en salud.  

---

#### 1.2.2.2 Lean UX Assumptions  
En base al problema identificado, se plantean las siguientes suposiciones:  

- **Usuarios:**  
  - Los habitantes de Lima y las instituciones están dispuestos a usar un sistema de monitoreo si este es intuitivo, confiable y asequible.  

- **Necesidades:**  
  - Los usuarios valoran recibir alertas y reportes en tiempo real para poder tomar medidas inmediatas (ej. ventilar un ambiente o activar un purificador).  
  - Prefieren soluciones tecnológicas simples de implementar y con un mantenimiento mínimo.  

- **Negocio:**  
  - Existe un mercado potencial en instituciones educativas, de salud y empresas, dado que la salud ambiental se relaciona directamente con productividad y bienestar.  
  - Los clientes estarán dispuestos a invertir en una solución modular y escalable que reduzca riesgos en salud y costos médicos.  

- **Tecnología:**  
  - Es posible implementar un sistema IoT de bajo costo y confiable que integre sensores ambientales con transmisión de datos en la nube.  
  - Los usuarios confían en aplicaciones móviles/web para interactuar con el sistema y tomar decisiones basadas en información.  

---

#### 1.2.2.3 Lean UX Hypothesis Statements  
A partir de las suposiciones, se formulan hipótesis que guiarán el diseño y validación:  

1. **Si** proporcionamos un dispositivo IoT accesible que mida en tiempo real la calidad del aire,  
   **entonces** los usuarios podrán identificar y reducir su exposición a contaminantes,  
   **porque** tendrán información confiable y accionable al alcance de la mano.  

2. **Si** diseñamos una plataforma web/app con alertas claras y reportes visuales,  
   **entonces** los usuarios tomarán decisiones preventivas de manera más rápida,  
   **porque** entenderán fácilmente el estado del aire y las recomendaciones.  

3. **Si** ofrecemos un modelo modular y escalable,  
   **entonces** instituciones y hogares adoptarán progresivamente el sistema,  
   **porque** podrán ajustarlo a su presupuesto y necesidades específicas.  

4. **Si** generamos conciencia sobre la relación entre calidad del aire y salud,  
   **entonces** aumentará la disposición de los usuarios a invertir en la solución,  
   **porque** reconocerán el valor en términos de bienestar y ahorro en salud.  

#### 1.2.2.4 Lean UX Canvas – AirQ


<img src="./img/LeanUxCanvas.JPG">

## 1.3 Segmento Objetivo

Para el desarrollo de **AirQ** se han identificado dos segmentos objetivos principales que orientarán la validación del problema y de la propuesta de valor:

### **1. Instituciones educativas**  
- **Perfil:** Colegios, universidades e institutos donde estudiantes y docentes pasan varias horas en aulas cerradas con escasa ventilación. La comunidad educativa está expuesta a altos niveles de dióxido de carbono y condiciones ambientales que afectan la concentración y la salud.  
- **Necesidades:** Contar con herramientas que permitan monitorear la calidad del aire en tiempo real dentro de las aulas, especialmente niveles de CO₂, humedad y temperatura, con alertas que faciliten decisiones rápidas para ventilar o activar sistemas de purificación.  
- **Motivación:** Mejorar el rendimiento académico, proteger la salud de los estudiantes y docentes, y crear conciencia sobre la importancia del aire limpio en espacios donde se pasa gran parte del día.  

### **2. Instituciones corporativas**  
- **Perfil:** Empresas que operan en oficinas cerradas donde los colaboradores permanecen largas jornadas expuestos a aire viciado por falta de ventilación o exceso de uso de aire acondicionado. Se trata de organizaciones que buscan cuidar la salud y productividad de sus empleados.  
- **Necesidades:** Disponer de un sistema confiable que muestre indicadores de calidad del aire, emita alertas preventivas y genere reportes para respaldar la toma de decisiones de infraestructura y salud ocupacional.  
- **Motivación:** Incrementar el bienestar y la productividad laboral, reducir el ausentismo por problemas de salud asociados al aire interior y demostrar compromiso con el cuidado del ambiente laboral.  

