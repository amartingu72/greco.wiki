**Precondiciones**
Ninguna.

**Flujo principal**

Accedemos a la web de administración.
Pulsamos "Empezamos"
Introducir los siguientes datos:
+ email. Debe tener un formato [car]*@[car]*.[car]* y ser único como administrador ya que será el identificador de usuario para hacer login. Límite: 64 caracteres alfanuméricos. Obligatorio. Único
+ Nickname. Límite 32 caracteres alfanuméricos. Obligatorio. Único.
+ Contraseña. Límite: 16 caracteres alfanuméricos.
+ Confirmar contraseña. Límite: 16 caracteres alfanuméricos.
+ Indicar si se desea o no recibir correo con contenido publicitario. Por defecto, no.
+ Enlace a términos y condiciones (aviso legal) y confirmación de que los ha leído y acepta.
+ Captcha.


Pulsar "Seguir"
Se realizan las siguientes comprobaciones:
+ El correo tiene que tener un valor y en el formato esperado.
+ El nickname debe contener, al menos, un caracter alfanumérico.
+ La contraseña coincide con las confirmación de contraseña. Ambas deben contener, al menos, un carácter alfanumérico.
+ El usuario debe marcar obligatoriamente una opción que indique que está de acuerdo con los términos y condiciones para poder continuar.
+ Captcha válido.

El sistema envía un correo a la cuenta indicada con el código de activación.
El sistema solicita el código de activación para poder continuar. En esta pantalla deberá permitir el reenvío del código de activación.

**Flujo alternativo 01:** El email ya existe.

Indicar que el email ya fue registrado anterioridad y solicitar que vuelva a la página de inicio y solicite una nueva contraseña. 

**Flujo alternativo 02:** Fallo en cualquier otra comprobación de las señaladas en el flujo principal.

Si al pulsar "Seguir" aparece una comprobación fallida, se queda en la misma página y muestra una lista con todos los errores detectados.

**Pos condiciones**
El sistema indicamos que se ha creado el usuario y ofrece la posibilidad de crear una comunidad.
Si el código de activación se hubiera introducido y el usuario abandona la sesión, tendrá ocasión de introducirlo en su primer intento de login.