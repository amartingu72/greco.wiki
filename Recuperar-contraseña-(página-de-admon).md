**Pre condiciones**
El usuario abre la URL de la consola y selecciona recuperar contraseña. 

**Flujo principal** Usuario reconocido

1. Se solicita una dirección de correo electrónico.
3. El sistema confirma que corresponde a un usuario que existe.
2. Envía un correo con:
+ Comunidades (nombre, código postal y paíos), de la cuales es miembro o adminisrtador y cuyos accesos se verán alterados.
+ Nueva contraseña: cadena alfanumérica generada de forma aleatoria.

**Flujo alternativo 01** Formato de correo no válido

Se avisa al usuario y se solicita de nuevo.

**Flujo alternativo 02** Usuario no reconocido

Se indica que el usuario no está en el sistema y se solicita de nuevo contraseña.

**Poscondiciones**
Se solicitará al servidor de correo configurado el envío de un correo que seguirá una plantilla predeterminada en cuanto a alias de envío, asunto, cabecera y pie. 