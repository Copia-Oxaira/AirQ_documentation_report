# CAPITULO III: Requirements Specification

## 3.1. User Stories

### Lista de User Stories
<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Registro de usuario</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimacion</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">HU001</span></th>
  </thead>
  <tr>
    <td colspan="4"><b>User Story:</b><br>  
      <span> Como nuevo usuario,
Quiero registrarme con mis datos personales y correo electrónico
Para poder crear una cuenta y acceder a la plataforma </span>
    </td>
    
  </tr>
  <tr>
    <td colspan="4">
      <b>Acceptance Criteria:</b><br>
      <span> - Escenario 1: Registro exitoso
Dado que el usuario quiere unirse a la plataforma,
Cuando complete el formulario con datos válidos,
Entonces se crea su cuenta y recibe un correo de confirmación. </span><br><br>
    <span> - Escenario 2: Registro fallido
Dado que el usuario ingresa datos inválidos,
Cuando intente registrarse,
Entonces el sistema muestra mensajes de error claros. </span>
    </td>
  </tr>
</table>
<br>

<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Inicio de sesión</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimacion</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">HU002</span></th>
  </thead>
  <tr>
    <td colspan="4"><b>User Story:</b><br>  
      <span> Como usuario registrado,
Quiero iniciar sesión con mi correo y contraseña,
Para acceder a mi cuenta de forma segura </span>
    </td>
    
  </tr>
  <tr>
    <td colspan="4">
      <b>Acceptance Criteria:</b><br>
      <span> - Escenario 1: Inicio exitoso
Dado que el usuario tiene credenciales correctas,
Cuando las ingrese y presione “Iniciar sesión”,
Entonces accede a su perfil y dashboard. </span><br><br>
    <span> - Escenario 2: Inicio fallido
Dado que el usuario ingresa credenciales incorrectas,
Cuando intente iniciar sesión,
Entonces recibe un mensaje de error que indica “usuario o contraseña inválida”. </span>
    </td>
  </tr>
</table>
<br>

<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Gestión de perfil de usuario</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimacion</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">HU003</span></th>
  </thead>
  <tr>
    <td colspan="4"><b>User Story:</b><br>  
      <span> Como usuario autenticado,
Quiero ver y editar mi información de perfil,
Para mantener mis datos actualizados </span>
    </td>
    
  </tr>
  <tr>
    <td colspan="4">
      <b>Acceptance Criteria:</b><br>
      <span> - Escenario 1: Visualización de perfil
Dado que el usuario ha iniciado sesión,
Cuando acceda a “Mi perfil”,
Entonces verá su información registrada. </span><br><br>
    <span> - Escenario 2: Edición de perfil
Dado que el usuario desea actualizar sus datos,
Cuando haga clic en “Editar” y guarde cambios,
Entonces la nueva información se muestra correctamente en el perfil. </span>
    </td>
  </tr>
</table>
<br>

<table> 
    <thead> 
        <th><b>Title</b><br><span style="font-weight: 200">Recepción de información de Sensores</span></th> 
        <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th> 
        <th><b>Estimate</b><br><span style="font-weight: 200">5 pts</span></th> 
        <th><b>Story ID</b><br><span style="font-weight: 200">HU004</span></th> 
    </thead> 
    <tr> 
        <td colspan="4"><b>User Story:</b><br> 
            <span>Como usuario de AirQ, quiero que el sensor de calidad de aire envíe datos periódicos a las aplicaciones móviles y web y poder visualizarlas en tiempo real en un dashboard.</span> 
        </td> 
    </tr>
    <tr> 
        <td colspan="4"> 
            <b>Acceptance Criteria:</b><br> 
            <span>- Escenario 1: Recepción de datos en tiempo real<br> 
            <b>Dado</b> que el sensor está encendido y vinculado a un ambiente,<br> 
            <b>Cuando</b> el sensor envía lecturas periódicas de calidad de aire,<br> 
            <b>Entonces</b> la aplicación recibe los datos y los muestra en el dashboard sin retrasos perceptibles.</span>
            <br><br> 
            <span>- Escenario 2: Visualización en el dashboard<br> 
            <b>Dado</b> que existen lecturas recibidas de un sensor,<br> 
            <b>Cuando</b> el usuario accede al dashboard,<br> 
            <b>Entonces</b> visualiza los valores actualizados de calidad de aire (ej. CO₂, PM2.5, humedad, temperatura).</span>
            <br><br> 
            <span>- Escenario 3: Manejo de pérdida de conexión<br> 
            <b>Dado</b> que el sensor pierde conexión,<br> 
            <b>Cuando</b> el dashboard intenta actualizar la información,<br> 
            <b>Entonces</b> muestra un estado “Sin conexión” y mantiene la última lectura recibida.</span>
            <br><br> 
            <span>- Escenario 4: Registro histórico de lecturas<br> 
            <b>Dado</b> que el sensor envía lecturas periódicas,<br> 
            <b>Cuando</b> el usuario consulta el historial del ambiente,<br> 
            <b>Entonces</b> encuentra un registro de las mediciones con timestamp y valores reportados.</span> 
        </td> 
    </tr> 
</table> <br>


<table> 
    <thead> 
      <th><b>Title</b><br><span style="font-weight: 200">Control manual de respuesta</span></th> 
      <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th> <th><b>Estimate</b><br><span style="font-weight: 200">5 pts</span></th> 
      <th><b>Story ID</b><br><span style="font-weight: 200">HU005</span></th> 
    </thead> 
    <tr> 
      <td colspan="4"><b>User Story:</b><br> 
      <span>Como usuario de AirQ, quiero activar manualmente medidas de respuesta (p. ej., encender purificador o activar ventilación) desde la app/web, para reducir mi exposición a contaminantes cuando lo necesite.</span> 
      </td> 
    </tr>
    <tr> 
      <td colspan="4"> 
          <b>Acceptance Criteria:</b><br> 
          Escenario 1: Visualización de acciones disponibles<br> 
          <b>Dado</b> que estoy autenticado y hay un dispositivo asociado al ambiente,<br> <b>Cuando</b> ingreso al panel “Acciones”,<br> 
          <b>Entonces</b> visualizo las acciones manuales disponibles según las capacidades del dispositivo.<br><br> 
          Escenario 2: Ejecución exitosa de acción<br> 
          <b>Dado</b> que el dispositivo está en línea y el purificador está apagado,<br> <b>Cuando</b> toco “Encender purificador”,<br> 
          <b>Entonces</b> el estado cambia a “Encendido” y veo la confirmación “Purificador encendido”.<br><br> 
          Escenario 3: Registro en historial<br> <b>Dado</b> que ejecuté una acción manual,<br> <b>Cuando</b> consulto el historial del ambiente,<br> <b>Entonces</b> encuentro un evento con acción, usuario, timestamp y resultado.</span><br><br> 
          Escenario 4: Error por dispositivo no disponible<br> 
          <b>Dado</b> que el dispositivo está fuera de línea,<br> 
          <b>Cuando</b> intento “Activar ventilación”,<br> 
          <b>Entonces</b> veo “No se pudo ejecutar la acción. Dispositivo sin conexión.” y no se altera el estado.
      </td> 
    </tr> 
</table> <br>

<table> 
    <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Control automático de respuesta</span></th> 
    <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th> <th><b>Estimate</b><br><span style="font-weight: 200">8 pts</span></th> <th><b>Story ID</b><br><span style="font-weight: 200">HU006</span></th>
    </thead> 
    <tr>
    <td colspan="4"><b>User Story:</b><br> <span>Como usuario de AirQ, quiero que se ejecuten acciones automáticas cuando un contaminante supere su umbral, para mitigar riesgos sin intervención constante.</span> 
    </td>
    </tr>
    <tr> 
        <td colspan="4"> 
            <b>Acceptance Criteria:</b><br> 
            <span>- Escenario 1: Disparo por cruce de umbral<br> 
            <b>Dado</b> que el umbral de PM2.5 está configurado en 35 µg/m³ y la regla es “Encender purificador”,<br> 
            <b>Cuando</b> la medición de PM2.5 alcanza 45 µg/m³,<br> 
            <b>Entonces</b> el sistema enciende el purificador, envía notificación “Automático: purificador encendido por PM2.5=45” y registra el evento.</span>
            <br><br> 
            <span>- Escenario 2: Desactivar automatización<br> 
            <b>Dado</b> que la automatización de PM2.5 está habilitada,<br> 
            <b>Cuando</b> la desactivo desde “Reglas automáticas”,<br> 
            <b>Entonces</b> ante un nuevo cruce de umbral no se ejecuta acción ni se envía notificación y se registra “Regla deshabilitada”.</span>
            <br><br> 
            <span>- Escenario 3: Ajuste de umbral<br> 
            <b>Dado</b> que el umbral actual de PM2.5 es 35 µg/m³,<br> 
            <b>Cuando</b> lo actualizo a 25 µg/m³ y guardo,<br>
             <b>Entonces</b> el nuevo umbral efectivo es 25 µg/m³ y el cambio queda registrado con usuario y timestamp.</span>
             <br><br>
             <span>- Escenario 4: Falla al ejecutar acción automática<br> 
             <b>Dado</b> que la regla está activa pero el dispositivo está fuera de línea,<br> 
             <b>Cuando</b> PM2.5 supera el umbral,<br> 
             <b>Entonces</b> no se ejecuta la acción, recibo “Fallo en acción automática (dispositivo sin conexión)” y se registra el error.</span> 
        </td>
    </tr> 
</table>

 <br> 
 
 <table> 
    <thead> 
        <th><b>Title</b><br><span style="font-weight: 200">Reportes periódicos de resultados</span></th> 
        <th><b>Priority</b><br><span style="font-weight: 200">Media</span></th> <th><b>Estimate</b><br><span style="font-weight: 200">5 pts</span></th> <th><b>Story ID</b><br><span style="font-weight: 200">HU007</span></th> 
    </thead> 
    <tr> 
    <td colspan="4">
    <b>User Story:</b><br> <span>Como usuario de AirQ, quiero recibir reportes con una frecuencia (diaria/semanal/mensual) que incluyan métricas y tendencias, para tomar decisiones informadas sobre salud y confort.</span>
    </td> 
    </tr>
    <tr>
        <td colspan="4"> 
        <b>Acceptance Criteria:</b><br> 
        <span>- Escenario 1: Configurar frecuencia<br> 
        <b>Dado</b> que estoy en la sección “Reportes”,<br> 
        <b>Cuando</b> selecciono “Semanal” y guardo,<br> 
        <b>Entonces</b> la preferencia queda almacenada y se muestra la próxima fecha programada.</span>
        <br><br> 
        <span>- Escenario 2: Generación y contenido mínimo<br> 
        <b>Dado</b> que existen datos suficientes del periodo,<br> 
        <b>Cuando</b> se genera el reporte semanal,<br>
        <b>Entonces</b> incluye promedio, máximo, mínimo por contaminante, gráficos de tendencia y recomendaciones si se superaron umbrales.</span>
        <br><br> 
        <span>- Escenario 3: Distribución y descarga<br> 
        <b>Dado</b> que la frecuencia es “Semanal” y hoy es la fecha de envío,<br> 
        <b>Cuando</b> el reporte se publica,<br> 
        <b>Entonces</b> lo recibo por correo y queda disponible en la app con opción de descarga en PDF y Excel.</span>
        <br><br> 
        <span>- Escenario 4: Datos insuficientes<br> 
        <b>Dado</b> que hay menos de 10 mediciones en el periodo,<br> 
        <b>Cuando</b> se genera el reporte,<br> 
        <b>Entonces</b> se muestra “Datos insuficientes para análisis” y no se calculan métricas agregadas.</span> 
        </td> 
        </tr> 
 </table> 

 <br> 
 
 <table> 
    <thead> 
    <th><b>Title</b><br><span style="font-weight: 200">Notificaciones de calidad del aire</span></th> 
    <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th> <th><b>Estimate</b><br><span style="font-weight: 200">5 pts</span></th> <th><b>Story ID</b><br><span style="font-weight: 200">HU008</span></th> 
    </thead> 
    <tr> 
    <td colspan="4"><b>User Story:</b><br> <span>Como usuario de AirQ, quiero recibir notificaciones inmediatas cuando un contaminante cruce o regrese bajo su umbral, para actuar a tiempo y proteger mi salud.</span> </td> </tr> <tr> <td colspan="4"> <b>Acceptance Criteria:</b><br> <span>- Escenario 1: Alerta por cruce de umbral<br> <b>Dado</b> que el umbral de PM2.5 es 35 µg/m³ y tengo notificaciones activas,<br> <b>Cuando</b> la medición llega a 42 µg/m³ en dos lecturas consecutivas,<br> <b>Entonces</b> recibo una notificación con título “PM2.5 en nivel alto” y recomendación de acción, y queda registrado el evento.</span><br><br> <span>- Escenario 2: Retorno a nivel seguro<br> <b>Dado</b> que recibí una alerta por PM2.5 alto,<br> <b>Cuando</b> el valor se mantiene por debajo del umbral durante 10 minutos,<br> <b>Entonces</b> recibo la notificación “PM2.5 volvió a nivel seguro” y se registra la normalización.</span><br><br> <span>- Escenario 3: Preferencias por tipo de contaminante<br> <b>Dado</b> que desactivé notificaciones para CO,<br> <b>Cuando</b> CO supera su umbral,<br> <b>Entonces</b> no recibo notificación y el evento se marca en historial como “silenciado por preferencia”.</span><br><br> <span>- Escenario 4: Antispam (debounce)<br> <b>Dado</b> que recibí una alerta por PM2.5 en los últimos 5 minutos,<br> <b>Cuando</b> el valor vuelve a oscilar cruzando el umbral en ese periodo,<br> <b>Entonces</b> no se envía una alerta duplicada y se agrupan los eventos bajo un mismo registro con contador.</span> </td> </tr> </table> <br>


<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Edición de parámetros de respuesta</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">HU009</span></th>
  </thead>
  <tr>
    <td colspan="4"><b>User Story:</b><br>  
      <span>Como usuario quiero poder editar los parámetros de respuesta del dispositivo IoT en función a lo que detecta, para controlar a qué nivel de contaminante la aplicación realiza la acción correspondiente.</span>
    </td>
  </tr>
  <tr>
    <td colspan="4">
      <b>Acceptance Criteria:</b><br>
      <span>- Escenario 1: Acceso y edición exitosa<br>
      <b>Dado</b> que el usuario se encuentra en la vista principal de la aplicación,<br>
      <b>Cuando</b> seleccione "Ajustes" y acceda a "Editar parámetros de respuesta",<br>
      <b>Entonces</b> podrá elegir el nivel de contaminante y guardar los cambios de forma exitosa.</span><br><br>
      <span>- Escenario 2: Edición fallida<br>
      <b>Dado</b> que el usuario intenta guardar parámetros inválidos o incompletos,<br>
      <b>Cuando</b> confirme la acción,<br>
      <b>Entonces</b> el sistema muestra un mensaje de error indicando el problema y no se aplican los cambios.</span>
    </td>
  </tr>
</table>
<br>

<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Chat con soporte</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">HU010</span></th>
  </thead>
  <tr>
    <td colspan="4"><b>User Story:</b><br>  
      <span>Como usuario deseo poder acceder a una ventana de chat con personal de soporte para consultas personalizadas relacionadas con el dispositivo, para resolver dudas y solicitar apoyo en caso de averías.</span>
    </td>
  </tr>
  <tr>
    <td colspan="4">
      <b>Acceptance Criteria:</b><br>
      <span>- Escenario 1: Acceso al chat exitoso<br>
      <b>Dado</b> que el usuario se encuentra en la pantalla principal,<br>
      <b>Cuando</b> haga clic en el botón “Soporte”,<br>
      <b>Entonces</b> se abrirá la ventana de chat que le permite enviar y recibir mensajes con soporte.</span><br><br>
      <span>- Escenario 2: Acceso fallido<br>
      <b>Dado</b> que el servicio de chat no está disponible,<br>
      <b>Cuando</b> el usuario intente abrirlo,<br>
      <b>Entonces</b> el sistema mostrará un mensaje indicando “El chat no está disponible en este momento, inténtelo más tarde”.</span>
    </td>
  </tr>
</table>
<br>

<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">FAQ</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Media</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">HU011</span></th>
  </thead>
  <tr>
    <td colspan="4"><b>User Story:</b><br>  
      <span>Como usuario quiero acceder a una sección de preguntas frecuentes (FAQ), para resolver dudas comunes sin necesidad de contactar soporte.</span>
    </td>
  </tr>
  <tr>
    <td colspan="4">
      <b>Acceptance Criteria:</b><br>
      <span>- Escenario 1: Visualización de preguntas frecuentes<br>
      <b>Dado</b> que el usuario accede a la sección de FAQ desde el menú,<br>
      <b>Cuando</b> la página cargue correctamente,<br>
      <b>Entonces</b> se muestran las preguntas y respuestas disponibles.</span><br><br>
      <span>- Escenario 2: FAQ no disponible<br>
      <b>Dado</b> que el sistema tiene un problema de carga de contenido,<br>
      <b>Cuando</b> el usuario intente acceder,<br>
      <b>Entonces</b> se mostrará un mensaje de error indicando que “El contenido no está disponible temporalmente”.</span>
    </td>
  </tr>
</table>
<br>

<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Información de soporte</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Media</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">HU012</span></th>
  </thead>
  <tr>
    <td colspan="4"><b>User Story:</b><br>  
      <span>Como usuario quiero visualizar la información de contacto del soporte (teléfono, correo, horarios de atención), para comunicarme de manera directa si lo necesito.</span>
    </td>
  </tr>
  <tr>
    <td colspan="4">
      <b>Acceptance Criteria:</b><br>
      <span>- Escenario 1: Visualización correcta<br>
      <b>Dado</b> que el usuario accede a la sección de soporte,<br>
      <b>Cuando</b> se cargue la información,<br>
      <b>Entonces</b> verá los datos de contacto actualizados de soporte.</span><br><br>
      <span>- Escenario 2: Información no disponible<br>
      <b>Dado</b> que el sistema no puede recuperar los datos,<br>
      <b>Cuando</b> el usuario ingrese a soporte,<br>
      <b>Entonces</b> se mostrará un mensaje indicando “La información de soporte no está disponible en este momento”.</span>
    </td>
  </tr>
</table>
<br>

<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Pasarela de pago</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">HU013</span></th>
  </thead>
  <tr>
    <td colspan="4"><b>User Story:</b><br>
      <span>Como usuario,
Quiero realizar mis pagos a través de una pasarela segura,
Para completar mis compras o suscripciones de manera confiable.</span>
    </td>
  </tr>
  <tr>
    <td colspan="4">
      <b>Acceptance Criteria:</b><br>
      <span>- Escenario 1: Acceso a pasarela<br>
Dado que el usuario selecciona un plan o producto,<br>
Cuando elija “Pagar”,<br>
Entonces será redirigido a la pasarela de pago integrada.</span><br><br>
      <span>- Escenario 2: Confirmación de pago<br>
Dado que el usuario ingresa sus datos correctamente,<br>
Cuando confirme la transacción,<br>
Entonces recibirá un comprobante de pago válido.</span>
    </td>
  </tr>
</table>
<br>

<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Lista de suscripciones</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Media</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">HU014</span></th>
  </thead>
  <tr>
    <td colspan="4"><b>User Story:</b><br>
      <span>Como usuario,
Quiero visualizar una lista de mis suscripciones,
Para conocer el estado de cada plan o servicio adquirido.</span>
    </td>
  </tr>
  <tr>
    <td colspan="4">
      <b>Acceptance Criteria:</b><br>
      <span>- Escenario 1: Acceso a suscripciones<br>
Dado que el usuario está autenticado,<br>
Cuando acceda a “Mis suscripciones”,<br>
Entonces verá un listado con los planes contratados.</span><br><br>
      <span>- Escenario 2: Estado de suscripción<br>
Dado que la lista se muestra,<br>
Cuando el usuario consulte los detalles,<br>
Entonces podrá visualizar fechas de inicio, vencimiento y estado (activo/inactivo).</span>
    </td>
  </tr>
</table>
<br>

<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Gestión de roles</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">HU015</span></th>
  </thead>
  <tr>
    <td colspan="4"><b>User Story:</b><br>
      <span>Como administrador,
Quiero asignar y gestionar roles de usuario,
Para controlar el acceso y permisos dentro de la aplicación.</span>
    </td>
  </tr>
  <tr>
    <td colspan="4">
      <b>Acceptance Criteria:</b><br>
      <span>- Escenario 1: Asignación de roles<br>
Dado que el administrador gestiona usuarios,<br>
Cuando edite un perfil,<br>
Entonces podrá asignar un rol (ej. usuario, administrador, soporte).</span><br><br>
      <span>- Escenario 2: Restricción por rol<br>
Dado que un usuario tiene un rol específico,<br>
Cuando intente acceder a una función restringida,<br>
Entonces el sistema validará si tiene permisos suficientes.</span>
    </td>
  </tr>
</table>
<br>

<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Historial de pagos</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Media</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">HU016</span></th>
  </thead>
  <tr>
    <td colspan="4"><b>User Story:</b><br>
      <span>Como usuario,
Quiero visualizar mi historial de pagos,
Para llevar un control de mis transacciones realizadas en la plataforma.</span>
    </td>
  </tr>
  <tr>
    <td colspan="4">
      <b>Acceptance Criteria:</b><br>
      <span>- Escenario 1: Acceso a historial<br>
Dado que el usuario está autenticado,<br>
Cuando ingrese a “Historial de pagos”,<br>
Entonces verá una lista con todas sus transacciones.</span><br><br>
      <span>- Escenario 2: Detalle de transacción<br>
Dado que el usuario consulta una transacción,<br>
Cuando seleccione un registro,<br>
Entonces visualizará la fecha, monto, método de pago y estado de la operación.</span>
    </td>
  </tr>
</table>
<br>

<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Suscripciones activas</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">HU017</span></th>
  </thead>
  <tr>
    <td colspan="4"><b>User Story:</b><br>
      <span>Como usuario,
Quiero visualizar mis suscripciones activas,
Para saber qué servicios tengo actualmente en uso.</span>
    </td>
  </tr>
  <tr>
    <td colspan="4">
      <b>Acceptance Criteria:</b><br>
      <span>- Escenario 1: Acceso a suscripciones activas<br>
Dado que el usuario inició sesión,<br>
Cuando acceda a “Suscripciones activas”,<br>
Entonces verá únicamente las suscripciones vigentes.</span><br><br>
      <span>- Escenario 2: Detalle de suscripción activa<br>
Dado que el usuario consulta una suscripción activa,<br>
Cuando la seleccione,<br>
Entonces visualizará detalles como plan, fecha de inicio y fecha de vencimiento.</span>
    </td>
  </tr>
</table>
<br>

<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Información de Contacto</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Media</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">HU018</span></th>
  </thead>
  <tr>
    <td colspan="4"><b>User Story:</b><br>
      <span>Como usuario,
Quiero visualizar y actualizar mi información de contacto,
Para mantener mis datos al día y recibir notificaciones correctas.</span>
    </td>
  </tr>
  <tr>
    <td colspan="4">
      <b>Acceptance Criteria:</b><br>
      <span>- Escenario 1: Visualización de información<br>
Dado que el usuario está autenticado,<br>
Cuando acceda a “Información de contacto”,<br>
Entonces verá su correo, teléfono y dirección registrados.</span><br><br>
      <span>- Escenario 2: Edición de información<br>
Dado que el usuario quiere actualizar un dato,<br>
Cuando lo modifique y guarde,<br>
Entonces el sistema mostrará la nueva información correctamente.</span>
    </td>
  </tr>
</table>
<br>

<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Restricciones de la aplicación</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">HU019</span></th>
  </thead>
  <tr>
    <td colspan="4"><b>User Story:</b><br>
      <span>Como administrador,
Quiero configurar restricciones en la aplicación,
Para controlar el acceso y uso de ciertas funciones según políticas definidas.</span>
    </td>
  </tr>
  <tr>
    <td colspan="4">
      <b>Acceptance Criteria:</b><br>
      <span>- Escenario 1: Restricción por rol<br>
Dado que un usuario intenta acceder a una función,<br>
Cuando no tenga permisos,<br>
Entonces el sistema mostrará un mensaje de restricción.</span><br><br>
      <span>- Escenario 2: Restricción por suscripción<br>
Dado que un usuario con plan básico intenta usar una función premium,<br>
Cuando lo intente,<br>
Entonces el sistema le notificará que necesita actualizar su plan.</span>
    </td>
  </tr>
</table>
<br>

<table>
  <thead>
    <tr>
      <th> Epic / Story ID</th>
      <th> Título</th>
      <th> Descripción</th>
      <th> Criterios de Aceptación</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="4">EPIC-1: Autenticación</td>
    </tr>
    <tr>
      <td>E1-HU001</td>
      <td>Registro de usuario</td>
      <td> Como nuevo usuario, quiero registrarme con mis datos personales y correo electrónico para poder crear una cuenta y acceder a la plataforma.</td>
      <td>- Escenario 1: Registro exitoso. Dado que el usuario quiere unirse a la plataforma, Cuando complete el formulario con datos válidos, Entonces se crea su cuenta y recibe un correo de confirmación.<br><br>- Escenario 2: Registro fallido. Dado que el usuario ingresa datos inválidos, Cuando intente registrarse, Entonces el sistema muestra mensajes de error claros. </td>
    </tr>
    <tr>
      <td>E1-HU002</td>
      <td>Inicio de sesión</td>
      <td> Como usuario registrado, quiero iniciar sesión con mi correo y contraseña, para acceder a mi cuenta de forma segura.</td>
      <td>- Escenario 1: Inicio exitoso. Dado que el usuario tiene credenciales correctas, Cuando las ingrese y presione “Iniciar sesión”, Entonces accede a su perfil y dashboard.<br><br>- Escenario 2: Inicio fallido. Dado que el usuario ingresa credenciales incorrectas, Cuando intente iniciar sesión, Entonces recibe un mensaje de error que indica “usuario o contraseña inválida”. </td>
    </tr>
    <tr>
      <td colspan="4">EPIC-2: Monitoreo y Respuesta de Calidad de Aire</td>
    </tr>
    <tr>
      <td>E2-HU004</td>
      <td>Recepción de información de Sensores</td>
      <td>Como usuario, quiero que la aplicación reciba en tiempo real la información de los sensores de calidad del aire, para visualizar el estado de mi ambiente.</td>
      <td>- Escenario 1: Recepción de datos en tiempo real. Dado que el sensor está encendido y vinculado a un ambiente, Cuando el sensor envía lecturas periódicas de calidad de aire, Entonces la aplicación recibe los datos y los muestra en el dashboard sin retrasos perceptibles.<br><br>- Escenario 2: Visualización en el dashboard. Dado que existen lecturas recibidas de un sensor, Cuando el usuario accede al dashboard, Entonces visualiza los valores actualizados de calidad de aire (ej. CO₂, PM2.5, humedad, temperatura).<br><br>- Escenario 3: Manejo de pérdida de conexión. Dado que el sensor pierde conexión, Cuando el dashboard intenta actualizar la información, Entonces muestra un estado “Sin conexión” y mantiene la última lectura recibida.<br><br>- Escenario 4: Registro histórico de lecturas. Dado que el sensor envía lecturas periódicas, Cuando el usuario consulta el historial del ambiente, Entonces encuentra un registro de las mediciones con timestamp y valores reportados.</td>
    </tr>
    <tr>
      <td>E2-HU007</td>
      <td>Reportes periódicos de resultados</td>
      <td>Como usuario, quiero recibir reportes periódicos de los resultados de la calidad del aire en mis ambientes, para analizar tendencias y tomar decisiones informadas.</td>
      <td><b>Escenario 1:</b> Configurar frecuencia
    Dado que estoy en la sección “Reportes”,
    Cuando selecciono “Semanal” y guardo,
    Entonces la preferencia queda almacenada y se muestra la próxima fecha programada.
    <b>Escenario 2:</b> Generación y contenido mínimo
    Dado que existen datos suficientes del periodo,
    Cuando se genera el reporte semanal,
    Entonces incluye promedio, máximo, mínimo por contaminante, gráficos de tendencia y recomendaciones si se superaron umbrales.
    <b>Escenario 3:</b> Distribución y descarga
    Dado que la frecuencia es “Semanal” y hoy es la fecha de envío,
    Cuando el reporte se publica,
    Entonces lo recibo por correo y queda disponible en la app con opción de descarga en PDF y Excel.
    <b>Escenario 4:</b> Datos insuficientes
    Dado que hay menos de 10 mediciones en el periodo,
    Cuando se genera el reporte,
    Entonces se muestra “Datos insuficientes para análisis” y no se calculan métricas agregadas.</td>
    </tr>
    <tr>
      <td>E2-HU008</td>
      <td>Notificaciones de calidad del aire</td>
      <td>Como usuario de AirQ, quiero recibir notificaciones inmediatas cuando un contaminante cruce o regrese bajo su umbral, para actuar a tiempo y proteger mi salud.</td>
      <td><b>Escenario 1:</b> Alerta por cruce de umbral
    Dado que el umbral de PM2.5 es 35 µg/m³ y tengo notificaciones activas,
    Cuando la medición llega a 42 µg/m³ en dos lecturas consecutivas,
    Entonces recibo una notificación con título “PM2.5 en nivel alto” y recomendación de acción, y queda registrado el evento.<br><br>
    <b>Escenario 2:</b> Retorno a nivel seguro
    Dado que recibí una alerta por PM2.5 alto,
    Cuando el valor se mantiene por debajo del umbral durante 10 minutos,
    Entonces recibo la notificación “PM2.5 volvió a nivel seguro” y se registra la normalización.
    <b>Escenario 3:</b> Preferencias por tipo de contaminante
    Dado que desactivé notificaciones para CO,
    Cuando CO supera su umbral,
    Entonces no recibo notificación y el evento se marca en historial como “silenciado por preferencia”.
    <b>Escenario 4:</b> Antispam (debounce)
    Dado que recibí una alerta por PM2.5 en los últimos 5 minutos,
    Cuando el valor vuelve a oscilar cruzando el umbral en ese periodo,
    Entonces no se envía una alerta duplicada y se agrupan los eventos bajo un mismo registro con contador.</td>
    </tr>
    <tr>
      <td>E2-HU009</td>
      <td>Edición de parámetros de respuesta</td>
      <td>Como usuario quiero poder editar los parámetros de respuesta del dispositivo IoT en función a lo que detecta, para controlar a qué nivel de contaminante la aplicación realiza la acción correspondiente.</td>
      <td><b>Escenario 1:</b> Acceso y edición exitosa
    Dado que el usuario se encuentra en la vista principal de la aplicación,
    Cuando seleccione "Ajustes" y acceda a "Editar parámetros de respuesta",
    Entonces podrá elegir el nivel de contaminante y guardar los cambios de forma exitosa.
    <b>Escenario 2:</b> Edición fallida
    Dado que el usuario intenta guardar parámetros inválidos o incompletos,
    Cuando confirme la acción,
    Entonces el sistema muestra un mensaje de error indicando el problema y no se aplican los cambios.</td>
    </tr>
    <tr>
      <td colspan="4">EPIC-3: Soporte al Usuario</td>
    </tr>
    <tr>
      <td>E3-HU010</td>
      <td>Chat con soporte</td>
      <td>Como usuario deseo poder acceder a una ventana de chat con personal de soporte para consultas personalizadas relacionadas con el dispositivo, para resolver dudas y solicitar apoyo en caso de averías.</td>
      <td><b>Escenario 1:</b> Acceso al chat exitoso
Dado que el usuario se encuentra en la pantalla principal,
Cuando haga clic en el botón “Soporte”,
Entonces se abrirá la ventana de chat que le permite enviar y recibir mensajes con soporte.

<b>Escenario 2:</b> Acceso fallido
Dado que el servicio de chat no está disponible,
Cuando el usuario intente abrirlo,
Entonces el sistema mostrará un mensaje indicando “El chat no está disponible en este momento, inténtelo más tarde”.</td>
    </tr>
    <tr>
      <td>E3-HU011</td>
      <td>FAQ</td>
      <td>Como usuario quiero acceder a una sección de preguntas frecuentes (FAQ), para resolver dudas comunes sin necesidad de contactar soporte.</td>
      <td><b>Escenario 1:</b> Visualización de preguntas frecuentes
Dado que el usuario accede a la sección de FAQ desde el menú,
Cuando la página cargue correctamente,
Entonces se muestran las preguntas y respuestas disponibles.<br><br>
<b>Escenario 2:</b> FAQ no disponible
Dado que el sistema tiene un problema de carga de contenido,
Cuando el usuario intente acceder,
Entonces se mostrará un mensaje de error indicando que “El contenido no está disponible temporalmente”.</td>
    </tr>
    <tr>
      <td>E3-HU012</td>
      <td>Información de soporte	</td>
      <td>Como usuario quiero visualizar la información de contacto del soporte (teléfono, correo, horarios de atención), para comunicarme de manera directa si lo necesito.</td>
      <td><b>Escenario 1:</b> Visualización correcta
Dado que el usuario accede a la sección de soporte,
Cuando se cargue la información,
Entonces verá los datos de contacto actualizados de soporte.<br><br>
<b>Escenario 2:</b> Información no disponible
Dado que el sistema no puede recuperar los datos,
Cuando el usuario ingrese a soporte,
Entonces se mostrará un mensaje indicando “La información de soporte no está disponible en este momento”.</td>
    </tr>
    <tr>
      <td colspan="4">EPIC-4: Pagos y Suscripciones</td>
    </tr>
    <tr>
      <td>E4-HU013</td>
      <td>Pasarela de pago</td>
      <td>Como usuario, Quiero realizar mis pagos a través de una pasarela segura, Para completar mis compras o suscripciones de manera confiable.</td>
      <td><b>Escenario 1:</b> Acceso a pasarela
Dado que el usuario selecciona un plan o producto,
Cuando elija “Pagar”,
Entonces será redirigido a la pasarela de pago integrada.
<br><br>
<b>Escenario 2:</b> Confirmación de pago
Dado que el usuario ingresa sus datos correctamente,
Cuando confirme la transacción,
Entonces recibirá un comprobante de pago válido.</td>
    </tr>
    <tr>
      <td>E4-HU014</td>
      <td>Lista de suscripciones</td>
      <td>Como usuario, Quiero visualizar una lista de mis suscripciones, Para conocer el estado de cada plan o servicio adquirido.</td>
      <td><b>Escenario 1:</b> Acceso a suscripciones
Dado que el usuario está autenticado,
Cuando acceda a “Mis suscripciones”,
Entonces verá un listado con los planes contratados.
<br><br>
<b>Escenario 2:</b> Estado de suscripción
Dado que la lista se muestra,
Cuando el usuario consulte los detalles,
Entonces podrá visualizar fechas de inicio, vencimiento y estado (activo/inactivo).</td>
    </tr>
    <tr>
      <td>E4-HU016</td>
      <td>Historial de pagos</td>
      <td>Como usuario, Quiero visualizar mi historial de pagos, Para llevar un control de mis transacciones realizadas en la plataforma.</td>
      <td><b>Escenario 1:</b> Acceso a historial
Dado que el usuario está autenticado,
Cuando ingrese a “Historial de pagos”,
Entonces verá una lista con todas sus transacciones.
<br><br>
<b>Escenario 2:</b> Detalle de transacción
Dado que el usuario consulta una transacción,
Cuando seleccione un registro,
Entonces visualizará la fecha, monto, método de pago y estado de la operación.</td>
    </tr>
    <tr>
      <td>E4-HU017</td>
      <td>Suscripciones activas</td>
      <td>Como usuario, Quiero visualizar mis suscripciones activas, Para saber qué servicios tengo actualmente en uso.</td>
      <td><b>Escenario 1:</b> Acceso a suscripciones activas
Dado que el usuario inició sesión,
Cuando acceda a “Suscripciones activas”,
Entonces verá únicamente las suscripciones vigentes.
<br><br>
<b>Escenario 2:</b> Detalle de suscripción activa
Dado que el usuario consulta una suscripción activa,
Cuando la seleccione,
Entonces visualizará detalles como plan, fecha de inicio y fecha de vencimiento.</td>
    </tr>
    <tr>
      <td colspan="4">EPIC-5: Administración</td>
    </tr>
    <tr>
      <td>E5-HU003</td>
      <td>Gestión de perfil de usuario</td>
      <td>Como usuario autenticado, Quiero ver y editar mi información de perfil, Para mantener mis datos actualizados</td>
      <td><b>Escenario 1:</b> Visualización de perfil
Dado que el usuario ha iniciado sesión, 
Cuando acceda a “Mi perfil”, 
Entonces verá su información registrada.
<br><br>
<b>Escenario 2:</b>Edición de perfil
Dado que el usuario desea actualizar sus datos, 
Cuando haga clic en “Editar” y guarde cambios, 
Entonces la nueva información se muestra correctamente en el perfil.</td>
    </tr>
    <tr>
      <td>E5-HU015</td>
      <td>Gestión de roles</td>
      <td>Como administrador, Quiero asignar y gestionar roles de usuario, Para controlar el acceso y permisos dentro de la aplicación.</td>
      <td><b>Escenario 1:</b> Asignación de roles
Dado que el administrador gestiona usuarios,
Cuando edite un perfil,
Entonces podrá asignar un rol (ej. usuario, administrador, soporte).
<br><br>
<b>Escenario 2:</b> Restricción por rol
Dado que un usuario tiene un rol específico,
Cuando intente acceder a una función restringida,
Entonces el sistema validará si tiene permisos suficientes.</td>
    </tr>
    <tr>
      <td>E5-HU018</td>
      <td>Información de Contacto</td>
      <td>Como usuario, Quiero visualizar y actualizar mi información de contacto, Para mantener mis datos al día y recibir notificaciones correctas.</td>
      <td><b>Escenario 1:</b> Visualización de información
Dado que el usuario está autenticado,
Cuando acceda a “Información de contacto”,
Entonces verá su correo, teléfono y dirección registrados.
<br><br>
<b>Escenario 2:</b> Edición de información
Dado que el usuario quiere actualizar un dato,
Cuando lo modifique y guarde,
Entonces el sistema mostrará la nueva información correctamente.</td>
    </tr>
    <tr>
      <td colspan="4">EPIC-6: Respuesta y Restricciones</td>
    </tr>
    <tr>
      <td>E6-HU005</td>
      <td>Control manual de respuesta</td>
      <td>Como usuario de AirQ, quiero activar manualmente medidas de respuesta (p. ej., encender purificador o activar ventilación) desde la app/web, para reducir mi exposición a contaminantes cuando lo necesite.</td>
      <td><b>Escenario 1:</b> Visualización de acciones disponibles
Dado que estoy autenticado y hay un dispositivo asociado al ambiente,
Cuando ingreso al panel “Acciones”,
Entonces visualizo las acciones manuales disponibles según las capacidades del dispositivo.
<br><br>
<b>Escenario 2:</b> Ejecución exitosa de acción
Dado que el dispositivo está en línea y el purificador está apagado,
Cuando toco “Encender purificador”,
Entonces el estado cambia a “Encendido” y veo la confirmación “Purificador encendido”.
<b>Escenario 3:</b> Registro en historial
Dado que ejecuté una acción manual,
Cuando consulto el historial del ambiente,
Entonces encuentro un evento con acción, usuario, timestamp y resultado.
<br><br>
<b>Escenario 4:</b> Error por dispositivo no disponible
Dado que el dispositivo está fuera de línea,
Cuando intento “Activar ventilación”,
Entonces veo “No se pudo ejecutar la acción. Dispositivo sin conexión.” y no se altera el estado.</td>
    </tr>
    <tr>
      <td>E6-HU006</td>
      <td>Control automático de respuesta</td>
      <td>Como usuario de AirQ, quiero que se ejecuten acciones automáticas cuando un contaminante supere su umbral, para mitigar riesgos sin intervención constante.</td>
      <td><b>Escenario 1:</b> Disparo por cruce de umbral
Dado que el umbral de PM2.5 está configurado en 35 µg/m³ y la regla es “Encender purificador”,
Cuando la medición de PM2.5 alcanza 45 µg/m³,
Entonces el sistema enciende el purificador, envía notificación “Automático: purificador encendido por PM2.5=45” y registra el evento.
<br><br>
<b>Escenario 2:</b> Desactivar automatización
Dado que la automatización de PM2.5 está habilitada,
Cuando la desactivo desde “Reglas automáticas”,
Entonces ante un nuevo cruce de umbral no se ejecuta acción ni se envía notificación y se registra “Regla deshabilitada”.<br><br>
<b>Escenario 3:</b> Ajuste de umbral
Dado que el umbral actual de PM2.5 es 35 µg/m³,
Cuando lo actualizo a 25 µg/m³ y guardo,
Entonces el nuevo umbral efectivo es 25 µg/m³ y el cambio queda registrado con usuario y timestamp.
<br><br>
<b>Escenario 4:</b> Falla al ejecutar acción automática
Dado que la regla está activa pero el dispositivo está fuera de línea,
Cuando PM2.5 supera el umbral,
Entonces no se ejecuta la acción, recibo “Fallo en acción automática (dispositivo sin conexión)” y se registra el error.</td>
    </tr>
    <tr>
      <td>E6-HU019</td>
      <td>Restricciones de la aplicación</td>
      <td>Como administrador, Quiero configurar restricciones en la aplicación, Para controlar el acceso y uso de ciertas funciones según políticas definidas.</td>
      <td><b>Escenario 1:</b> Restricción por rol
Dado que un usuario intenta acceder a una función,
Cuando no tenga permisos,
Entonces el sistema mostrará un mensaje de restricción.
<br><br>
<b>Escenario 2:</b> Restricción por suscripción
Dado que un usuario con plan básico intenta usar una función premium,
Cuando lo intente,
Entonces el sistema le notificará que necesita actualizar su plan.</td>
    </tr>
  </tbody>
</table>


## 3.2. Impact Mapping

**Segmento 1:**

<img src= "img/Impact_map_1.png">

**Segmento 2:**

<img src= "img/Impact_map_2.png">

## 3.3. Product Backlog

| Orden | User Story / Technical Story Id | Título                               | Descripción                                                                                                                                                                                                 | Story Points |
| ----- | ------------------------------- | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| 1     | E1-HU001                        | Registro de usuario                  | Como nuevo usuario, quiero registrarme con mis datos personales y correo electrónico para poder crear una cuenta y acceder a la plataforma.                                                                 | 5            |
| 2     | E1-HU002                        | Inicio de sesión                     | Como usuario registrado, quiero iniciar sesión con mi correo y contraseña, para acceder a mi cuenta de forma segura.                                                                                        | 3            |
| 3     | E2-HU004                        | Recepción de información de Sensores | Como usuario, quiero que la aplicación reciba en tiempo real la información de los sensores de calidad del aire, para visualizar el estado de mi ambiente.                                                  | 8            |
| 4     | E2-HU008                        | Notificaciones de calidad del aire   | Como usuario de AirQ, quiero recibir notificaciones inmediatas cuando un contaminante cruce o regrese bajo su umbral, para actuar a tiempo y proteger mi salud.                                             | 5            |
| 5     | E2-HU009                        | Edición de parámetros de respuesta   | Como usuario quiero poder editar los parámetros de respuesta del dispositivo IoT en función a lo que detecta, para controlar a qué nivel de contaminante la aplicación realiza la acción correspondiente.   | 5            |
| 6     | E2-HU007                        | Reportes periódicos de resultados    | Como usuario, quiero recibir reportes periódicos de los resultados de la calidad del aire en mis ambientes, para analizar tendencias y tomar decisiones informadas.                                         | 8            |
| 7     | E6-HU005                        | Control manual de respuesta          | Como usuario de AirQ, quiero activar manualmente medidas de respuesta (p. ej., encender purificador o activar ventilación) desde la app/web, para reducir mi exposición a contaminantes cuando lo necesite. | 5            |
| 8     | E6-HU006                        | Control automático de respuesta      | Como usuario de AirQ, quiero que se ejecuten acciones automáticas cuando un contaminante supere su umbral, para mitigar riesgos sin intervención constante.                                                 | 8            |
| 9     | E4-HU013                        | Pasarela de pago                     | Como usuario, Quiero realizar mis pagos a través de una pasarela segura, Para completar mis compras o suscripciones de manera confiable.                                                                    | 5            |
| 10    | E4-HU017                        | Suscripciones activas                | Como usuario, Quiero visualizar mis suscripciones activas, Para saber qué servicios tengo actualmente en uso.                                                                                               | 3            |
| 11    | E4-HU014                        | Lista de suscripciones               | Como usuario, Quiero visualizar una lista de mis suscripciones, Para conocer el estado de cada plan o servicio adquirido.                                                                                   | 3            |
| 12    | E4-HU016                        | Historial de pagos                   | Como usuario, Quiero visualizar mi historial de pagos, Para llevar un control de mis transacciones realizadas en la plataforma.                                                                             | 5            |
| 13    | E5-HU003                        | Gestión de perfil de usuario         | Como usuario autenticado, Quiero ver y editar mi información de perfil, Para mantener mis datos actualizados.                                                                                               | 3            |
| 14    | E5-HU018                        | Información de Contacto              | Como usuario, Quiero visualizar y actualizar mi información de contacto, Para mantener mis datos al día y recibir notificaciones correctas.                                                                 | 3            |
| 15    | E5-HU015                        | Gestión de roles                     | Como administrador, Quiero asignar y gestionar roles de usuario, Para controlar el acceso y permisos dentro de la aplicación.                                                                               | 5            |
| 16    | E6-HU019                        | Restricciones de la aplicación       | Como administrador, Quiero configurar restricciones en la aplicación, Para controlar el acceso y uso de ciertas funciones según políticas definidas.                                                        | 5            |
| 17    | E3-HU010                        | Chat con soporte                     | Como usuario deseo poder acceder a una ventana de chat con personal de soporte para consultas personalizadas relacionadas con el dispositivo, para resolver dudas y solicitar apoyo en caso de averías.     | 3            |
| 18    | E3-HU011                        | FAQ                                  | Como usuario quiero acceder a una sección de preguntas frecuentes (FAQ), para resolver dudas comunes sin necesidad de contactar soporte.                                                                    | 2            |
| 19    | E3-HU012                        | Información de soporte               | Como usuario quiero visualizar la información de contacto del soporte (teléfono, correo, horarios de atención), para comunicarme de manera directa si lo necesito.                                          | 2            |



