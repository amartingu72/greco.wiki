**Precondiciones**

Un usuario accede a la URL de administración e introduce usuario (correo) y contraseña.

**Flujo principal**: Login con éxito (usuario sin comunidades administradas)

1. El sistema comprueba si este es el primer login realizado en el sistema.
2. En caso de serlo, solicitará que se ingrese el código de activación enviado a la cuenta de correo. (Existirá la opción de enviarlo de nuevo).  
2.1 Ingresa código y validación captcha.  
3. El usuario accede a las opciones de administración.
4. El sistema indica que aún no tiene comunidades creadas y da la opción de crear una nueva.

**Flujo alternativo 01**: Login con éxito (usuario con una comunidad administrada)

1. El sistema accede directamente la opción de edición de miembros

**Flujo alternativo 02**: Login con éxito (usuario con más de una comunidad administrada)

1. El sistema presenta las distintas comunidades administradas y solicita al usuario que seleccione aquella que desee administrar.
2. Aparecen pantalla de administración de miembros correspondientes a la comunidad seleccionada.

**Flujo alternativo 03**: Usuario no existe o contraseña no coincide.

1. Ante cualquiera de estas circunstancias se señalará el error en la misma página de login.

**Poscondiciones**

Si el login tuvo éxito, se dejará un mensaje en el log indicando que el acceso se ha realizado con éxito.
Se dejará también mensaje en el log cada vez que se produzca un error en la introducción código de activación, así como en las solicitudes de un nuevo código de activación.

