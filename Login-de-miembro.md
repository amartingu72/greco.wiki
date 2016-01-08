**Precondiciones**

El usuario accede a una página de comunidad e introduce email y contraseña

**Flujo principal** El usuario es miembro aceptado.

1. El sistema comprueba que coincide usuario y contraseña y que el usuario es un miembro aceptado para esa comunidad.
2. Si es la primera vez que hace login, se le solicitará el código de activación enviado a su cuenta así como una validación de captcha. 
2. El usuario accede a las opciones de la comunidad.


**Flujo alternativo** El usuario solicitó membresía pero aún no ha sido aprobada.

1. El sistema comprueba que coincide usuario y contraseña y al detectar que su solicitud de miembro no hay sido aún aceptada, muestra un mensaje indicando que lo intente más tarde.

**Flujo alternativo** El usuario existe en el sistema pero no es miembro ni solicitó con anterioridad serlo de la comunidad

1.-  El sistema comprueba que coincide usuario y contraseña y detecta que aún estando dado de alta en el sistema no es miembro de la comunidad.
2.- Muestra un saludo por su alias y le pregunta si desea que suscribirse.  
3.- Si respuesta afirmativa envía una solicitud de suscripción a los administradores de la comunidad.  
4.- Si la respuesta es negativa, devuelve al usuario a la página de inicio de comunidad.  

**Poscondiciones**  

Si el login se realiza con éxito, se deja mensaje en el log. También en el caso de envío de suscripción.  
Una vez hecho login, el usuario, ademas de las opciones podrá ver los recursos de la comunidad y sus características. No se mostrarán los recursos que no tengan, al menos, un día reservable.  