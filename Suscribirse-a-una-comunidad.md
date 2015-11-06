**Precondiciones**
Un usuario accede a un sitio correspondiente a una comunidad y pulsa en la opción para suscribirse.

**Flujo principal** El usuario nunca ha creado una cuenta en el sistema.
1. Introduce los siguientes datos:
+ email. Debe tener un formato [car]@[car].[car]* y ser único como administrador ya que será el identificador de usuario para hacer login. Límite: 64 caracteres alfanuméricos. Obligatorio
+ Nickname. Límite 32 caracteres alfanuméricos.
+ Descripción del usuario. Límite:256 cararacteres alfanuméricos.
+ Contraseña. Límite: 16 caracteres alfanuméricos.
+ Confirmar contraseña. Límite: 16 caracteres alfanuméricos.
+ Información de registro. Es específica de comunidad sobre la que solicita registro. Su utilidad es dar al administrador un criterio para aceptar o rechazar sus suscripción.
+ Indicar si se desea o no recibir correo con contenido publicitario. Por defecto, no.
+ Enlace a términos y condiciones (aviso legal) y confirmación de que los ha leído y acepta. Es obligatorio aceptar para continuar.
+ Captcha.

**Flujo alternativo 01** El usuario ya tiene una cuenta en el sistema bien como administrador bien como miembro de esta u otras comunidades.
Indicamos al usuario que su cuenta ha sido reconocida, que vuelva al sistema y haga login.

**Poscondiciones**
Se indica al usuario que su solicitud ha sido envidada y que se le notificará por correo sobre la resolución. También podrá comprobar su estado accediendo a la comunidad con el usuario creado. 
Si la comunidad tiene activada la suscripción inmediata (sin necesidad de que sea aprobada por un administrador), el correo de activación se generará inmediatamente.
