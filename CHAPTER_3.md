# CAPITULO III: Requirements Specification

## 3.1. User Stories

### Lista de User Stories
<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Registro de usuario</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimacion</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">US001</span></th>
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
    <th><b>Story ID</b><br><span style="font-weight: 200">US002</span></th>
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
    <th><b>Story ID</b><br><span style="font-weight: 200">US003</span></th>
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

<!-- US009 - Edición de parámetros de respuesta -->
<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Edición de parámetros de respuesta</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">US009</span></th>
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

<!-- US010 - Chat con soporte -->
<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Chat con soporte</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Alta</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">US010</span></th>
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

<!-- US011 - FAQ -->
<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">FAQ</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Media</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">US011</span></th>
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

<!-- US012 - Información de soporte -->
<table>
  <thead>
    <th><b>Title</b><br><span style="font-weight: 200">Información de soporte</span></th>
    <th><b>Priority</b><br><span style="font-weight: 200">Media</span></th>
    <th><b>Estimate</b><br><span style="font-weight: 200">Estimación</span></th>
    <th><b>Story ID</b><br><span style="font-weight: 200">US012</span></th>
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
    <th><b>Story ID</b><br><span style="font-weight: 200">US013</span></th>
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
    <th><b>Story ID</b><br><span style="font-weight: 200">US014</span></th>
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
    <th><b>Story ID</b><br><span style="font-weight: 200">US015</span></th>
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
    <th><b>Story ID</b><br><span style="font-weight: 200">US016</span></th>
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
    <th><b>Story ID</b><br><span style="font-weight: 200">US017</span></th>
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
    <th><b>Story ID</b><br><span style="font-weight: 200">US018</span></th>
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
    <th><b>Story ID</b><br><span style="font-weight: 200">US019</span></th>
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
<colgroup>
<col style="width: 11%" />
<col style="width: 15%" />
<col style="width: 21%" />
<col style="width: 39%" />
<col style="width: 11%" />
</colgroup>
<tbody>
<tr class="odd">
<td>Epic / Story ID</td>
<td>Título</td>
<td>Descripción</td>
<td>Criterios de Aceptación</td>
<td>Relación Epic ID</td>
</tr>
<!-- Fila de la Epic ocupando las 5 columnas -->
<tr>
  <td colspan="5" style="padding: 15px; ">
    <strong>Epic 1: Autenticación y Gestión de Usuarios</strong>
  </td>
</tr>
<tr>
  <td>E1-US001</td>
  <td>Registro de usuario</td>
  <td>
    <strong>Como</strong> nuevo usuario,<br>
    <strong>Quiero</strong> registrarme con mis datos personales y correo electrónico<br>
    <strong>Para</strong> poder crear una cuenta y acceder a la plataforma
  </td>
  <td>
    <strong>Escenario 1: Registro exitoso</strong><br>
    <strong>Dado</strong> que el usuario quiere unirse a la plataforma,<br>
    <strong>Cuando</strong> complete el formulario con datos válidos,<br>
    <strong>Entonces</strong> se crea su cuenta y recibe un correo de confirmación.<br><br>
    <strong>Escenario 2: Registro fallido</strong><br>
    <strong>Dado</strong> que el usuario ingresa datos inválidos,<br>
    <strong>Cuando</strong> intente registrarse,<br>
    <strong>Entonces</strong> el sistema muestra mensajes de error claros.
  </td>
  <td>1</td>
</tr>
<tr>
  <td>E1-US002</td>
  <td>Inicio de sesión</td>
  <td>
    <strong>Como</strong> usuario registrado,<br>
    <strong>Quiero</strong> iniciar sesión con mi correo y contraseña,<br>
    <strong>Para</strong> acceder a mi cuenta de forma segura
  </td>
  <td>
    <strong>Escenario 1: Inicio exitoso</strong><br>
    <strong>Dado</strong> que el usuario tiene credenciales correctas,<br>
    <strong>Cuando</strong> las ingrese y presione “Iniciar sesión”,<br>
    <strong>Entonces</strong> accede a su perfil y dashboard.<br><br>
    <strong>Escenario 2: Inicio fallido</strong><br>
    <strong>Dado</strong> que el usuario ingresa credenciales incorrectas,<br>
    <strong>Cuando</strong> intente iniciar sesión,<br>
    <strong>Entonces</strong> recibe un mensaje de error que indica “usuario o contraseña inválida”.
  </td>
  <td>1</td>
</tr>
<tr>
  <td>E1-US003</td>
  <td>Gestión de perfil de usuario</td>
  <td>
    <strong>Como</strong> usuario autenticado,<br>
    <strong>Quiero</strong> ver y editar mi información de perfil,<br>
    <strong>Para</strong> mantener mis datos actualizados
  </td>
  <td>
    <strong>Escenario 1: Visualización de perfil</strong><br>
    <strong>Dado</strong> que el usuario ha iniciado sesión,<br>
    <strong>Cuando</strong> acceda a “Mi perfil”,<br>
    <strong>Entonces</strong> verá su información registrada.<br><br>
    <strong>Escenario 2: Edición de perfil</strong><br>
    <strong>Dado</strong> que el usuario desea actualizar sus datos,<br>
    <strong>Cuando</strong> haga clic en “Editar” y guarde cambios,<br>
    <strong>Entonces</strong> la nueva información se muestra correctamente en el perfil.
  </td>
  <td>1</td>


  <tr>
  <td colspan="5" style="padding: 15px;">
    <strong>Epic 2: Soporte y Autoayuda</strong>
  </td>
</tr>

<tr>
  <td>E2-US010</td>
  <td>Chat con soporte</td>
  <td>
    <strong>Como</strong> usuario deseo poder acceder a una ventana de chat con personal de soporte para consultas personalizadas relacionadas con el dispositivo, <strong>para</strong> resolver dudas y solicitar apoyo en caso de averías.
  </td>
  <td>
    <strong>Escenario 1: Acceso al chat exitoso</strong><br>
    <strong>Dado</strong> que el usuario se encuentra en la pantalla principal,<br>
    <strong>Cuando</strong> haga clic en el botón “Soporte”,<br>
    <strong>Entonces</strong> se abrirá la ventana de chat que le permite enviar y recibir mensajes con soporte.<br><br>
    <strong>Escenario 2: Acceso fallido</strong><br>
    <strong>Dado</strong> que el servicio de chat no está disponible,<br>
    <strong>Cuando</strong> el usuario intente abrirlo,<br>
    <strong>Entonces</strong> el sistema mostrará un mensaje indicando “El chat no está disponible en este momento, inténtelo más tarde”.
  </td>
  <td>2</td>
</tr>

<tr>
  <td>E2-US011</td>
  <td>FAQ</td>
  <td>
    <strong>Como</strong> usuario quiero acceder a una sección de preguntas frecuentes (FAQ), <strong>para</strong> resolver dudas comunes sin necesidad de contactar soporte.
  </td>
  <td>
    <strong>Escenario 1: Visualización de preguntas frecuentes</strong><br>
    <strong>Dado</strong> que el usuario accede a la sección de FAQ desde el menú,<br>
    <strong>Cuando</strong> la página cargue correctamente,<br>
    <strong>Entonces</strong> se muestran las preguntas y respuestas disponibles.<br><br>
    <strong>Escenario 2: FAQ no disponible</strong><br>
    <strong>Dado</strong> que el sistema tiene un problema de carga de contenido,<br>
    <strong>Cuando</strong> el usuario intente acceder,<br>
    <strong>Entonces</strong> se mostrará un mensaje de error indicando que “El contenido no está disponible temporalmente”.
  </td>
  <td>2</td>
</tr>

<tr>
  <td>E2-US012</td>
  <td>Información de soporte</td>
  <td>
    <strong>Como</strong> usuario quiero visualizar la información de contacto del soporte (teléfono, correo, horarios de atención), <strong>para</strong> comunicarme de manera directa si lo necesito.
  </td>
  <td>
    <strong>Escenario 1: Visualización correcta</strong><br>
    <strong>Dado</strong> que el usuario accede a la sección de soporte,<br>
    <strong>Cuando</strong> se cargue la información,<br>
    <strong>Entonces</strong> verá los datos de contacto actualizados de soporte.<br><br>
    <strong>Escenario 2: Información no disponible</strong><br>
    <strong>Dado</strong> que el sistema no puede recuperar los datos,<br>
    <strong>Cuando</strong> el usuario ingrese a soporte,<br>
    <strong>Entonces</strong> se mostrará un mensaje indicando “La información de soporte no está disponible en este momento”.
  </td>
  <td>2</td>
</tr>

<tr>
  <td colspan="5" style="padding: 15px;">
    <strong>Epic 3: Facturación y Suscripciones</strong>
  </td>
</tr>

<tr>
  <td>E3-US013</td>
  <td>Pasarela de pago</td>
  <td>
    <strong>Como</strong> usuario,<br>
    <strong>Quiero</strong> realizar mis pagos a través de una pasarela segura,<br>
    <strong>Para</strong> completar mis compras o suscripciones de manera confiable.
  </td>
  <td>
    <strong>Escenario 1: Acceso a pasarela</strong><br>
    <strong>Dado</strong> que el usuario selecciona un plan o producto,<br>
    <strong>Cuando</strong> elija “Pagar”,<br>
    <strong>Entonces</strong> será redirigido a la pasarela de pago integrada.<br><br>
    <strong>Escenario 2: Confirmación de pago</strong><br>
    <strong>Dado</strong> que el usuario ingresa sus datos correctamente,<br>
    <strong>Cuando</strong> confirme la transacción,<br>
    <strong>Entonces</strong> recibirá un comprobante de pago válido.<br><br>
  </td>
  <td>3</td>
</tr>


<tr>
  <td>E3-US014</td>
  <td>Lista de suscripciones</td>
  <td>
    <strong>Como</strong> usuario,<br>
    <strong>Quiero</strong> visualizar una lista de mis suscripciones,<br>
    <strong>Para</strong> conocer el estado de cada plan o servicio adquirido.
  </td>
  <td>
    <strong>Escenario 1: Acceso a suscripciones</strong><br>
    <strong>Dado</strong> que el usuario está autenticado,<br>
    <strong>Cuando</strong> acceda a “Mis suscripciones”,<br>
    <strong>Entonces</strong> verá un listado con los planes contratados.<br><br>
    <strong>Escenario 2: Estado de suscripción</strong><br>
    <strong>Dado</strong> que la lista se muestra,<br>
    <strong>Cuando</strong> el usuario consulte los detalles,<br>
    <strong>Entonces</strong> podrá visualizar fechas de inicio, vencimiento y estado (activo/inactivo).<br><br>
  </td>
  <td>3</td>
</tr>

<tr>
  <td>E3-US017</td>
  <td>Suscripciones activas</td>
  <td>
    <strong>Como</strong> usuario,<br>
    <strong>Quiero</strong> visualizar mis suscripciones activas,<br>
    <strong>Para</strong> saber qué servicios tengo actualmente en uso.
  </td>
  <td>
    <strong>Escenario 1: Acceso a suscripciones activas</strong><br>
    <strong>Dado</strong> que el usuario inició sesión,<br>
    <strong>Cuando</strong> acceda a “Suscripciones activas”,<br>
    <strong>Entonces</strong> verá únicamente las suscripciones vigentes.<br><br>
    <strong>Escenario 2: Detalle de suscripción activa</strong><br>
    <strong>Dado</strong> que el usuario consulta una suscripción activa,<br>
    <strong>Cuando</strong> la seleccione,<br>
    <strong>Entonces</strong> visualizará detalles como plan, fecha de inicio y fecha de vencimiento.<br><br>
  </td>
  <td>3</td>
</tr>

<tr>
  <td>E3-US016</td>
  <td>Historial de pagos</td>
  <td>
    <strong>Como</strong> usuario,<br>
    <strong>Quiero</strong> visualizar mi historial de pagos,<br>
    <strong>Para</strong> llevar un control de mis transacciones realizadas en la plataforma.
  </td>
  <td>
    <strong>Escenario 1: Acceso a historial</strong><br>
    <strong>Dado</strong> que el usuario está autenticado,<br>
    <strong>Cuando</strong> ingrese a “Historial de pagos”,<br>
    <strong>Entonces</strong> verá una lista con todas sus transacciones.<br><br>
    <strong>Escenario 2: Detalle de transacción</strong><br>
    <strong>Dado</strong> que el usuario consulta una transacción,,<br>
    <strong>Cuando</strong> seleccione un registro,<br>
    <strong>Entonces</strong> visualizará la fecha, monto, método de pago y estado de la operación.<br><br>
  </td>
  <td>3</td>
</tr>
<tr>
  <td colspan="5" style="padding: 15px;">
    <strong>Epic 4: Control de Parámetros y Respuesta IoT</strong>
  </td>
</tr>
<tr>
  <td>E4-US009</td>
  <td>Edición de parámetros de respuesta</td>
  <td>
    <strong>Como</strong> usuario quiero poder editar los parámetros de respuesta del dispositivo IoT en función a lo que detecta, para controlar a qué nivel de contaminante la aplicación realiza la acción correspondiente.
  </td>
  <td>
    <strong>Escenario 1: Acceso y edición exitosa</strong><br>
    <strong>Dado</strong> que el usuario se encuentra en la vista principal de la aplicación,<br>
    <strong>Cuando</strong> seleccione "Ajustes" y acceda a "Editar parámetros de respuesta",<br>
    <strong>Entonces</strong> podrá elegir el nivel de contaminante y guardar los cambios de forma exitosa.<br><br>
    <strong>Escenario 2: Edición fallida</strong><br>
    <strong>Dado</strong> que el usuario intenta guardar parámetros inválidos o incompletos,<br>
    <strong>Cuando</strong> confirme la acción,<br>
    <strong>Entonces</strong> el sistema muestra un mensaje de error indicando el problema y no se aplican los cambios.
  </td>
  <td>4</td>
</tr>

<tr>
  <td colspan="5" style="padding: 15px;">
    <strong>Epic 5: Control de Acceso y Políticas</strong>
  </td>
</tr>
<tr>
  <td>E5-US015</td>
  <td>Gestión de roles</td>
  <td>
    <strong>Como</strong> administrador, <strong>Quiero</strong> asignar y gestionar roles de usuario, <strong>Para</strong> controlar el acceso y permisos dentro de la aplicación.
  </td>
  <td>
    <strong>Escenario 1: Asignación de roles</strong><br>
    <strong>Dado</strong> que el administrador gestiona usuarios,<br>
    <strong>Cuando</strong> edite un perfil,<br>
    <strong>Entonces</strong> podrá asignar un rol (ej. usuario, administrador, soporte).<br><br>
    <strong>Escenario 2: Restricción por rol</strong><br>
    <strong>Dado</strong> que un usuario tiene un rol específico,<br>
    <strong>Cuando</strong> intente acceder a una función restringida,<br>
    <strong>Entonces</strong> el sistema validará si tiene permisos suficientes.
  </td>
  <td>5</td>
</tr>
<tr>
  <td>E5-US019</td>
  <td>Restricciones de la aplicación</td>
  <td>
    <strong>Como</strong> administrador, <strong>Quiero</strong> configurar restricciones en la aplicación, <strong>Para</strong> controlar el acceso y uso de ciertas funciones según políticas definidas.
  </td>
  <td>
    <strong>Escenario 1: Restricción por rol</strong><br>
    <strong>Dado</strong> que un usuario intenta acceder a una función,<br>
    <strong>Cuando</strong> no tenga permisos,<br>
    <strong>Entonces</strong> el sistema mostrará un mensaje de restricción.<br><br>
    <strong>Escenario 2: Restricción por suscripción</strong><br>
    <strong>Dado</strong> que un usuario con plan básico intenta usar una función premium,<br>
    <strong>Cuando</strong> lo intente,<br>
    <strong>Entonces</strong> el sistema le notificará que necesita actualizar su plan.
  </td>
  <td>5</td>
</tr>

</tbody>
</table>

## 3.2. Impact Mapping
## 3.3. Product Backlog


