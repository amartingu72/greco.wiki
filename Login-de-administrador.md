**Precondiciones**

Un usuario accede a la URL de administración e introduce usuario (correo) y contraseña.

**Flujo principal**: Login con éxito (usuario sin comunidades administradas)

1. El usuario accede a las opciones de administración.
2. El sistema indica que aún no tiene comunidades creadas y da la opción de crear una nueva.

**Flujo alternativo 01**: Login con éxito (usuario con una comunidad administrada)

1. El sistema accede directamente la opción de edición de comunidad.

**Flujo alternativo 02**: Login con éxito (usuario con más de una comunidad administrada)

1. El sistema presenta las distintas comunidades administradas y solicita al usuario que seleccione aquella que desee administrar.
2. Aparecen las opciones de edición de la comunidad seleccionada.

**Flujo alternativo 03**: Usuario no existe o contraseña no coincide

1. Ante cualquiera de estas circunstancias se señalará el error en la misma página de login.

**Poscondiciones**

Si el login tuvo éxito, se dejará un mensaje en el log indicando que el acceso se ha realizado con éxito.

