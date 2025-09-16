# CAPITULO III: Requirements Specification

## 3.1. User Stories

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
  <td>E1-US01</td>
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
  <td>E1-US02</td>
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
  <td>E1-US03</td>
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
</tr>
</tbody>
</table>

## 3.2. Impact Mapping
## 3.3. Product Backlog
