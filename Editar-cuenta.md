**Precondiciones**

Un usuario accede bien la consola bien a su página de comunidad y selecciona editar su cuenta.

**Flujo principal**

El usuario podrá modificar los siguientes datos:
+ email. Debe tener un formato [car]*@[car]*.[car]* y ser único como administrador ya que será el identificador de usuario para hacer login. Límite: 64 caracteres alfanuméricos. Obligatorio. Único
+ Nickname. Límite 32 caracteres alfanuméricos. Obligatorio. Único.
+ Descripción del usuario. Límite:256 cararacteres alfanuméricos.
+ Contraseña. Límite: 16 caracteres alfanuméricos.
+ Confirmar contraseña. Límite: 16 caracteres alfanuméricos. Nota: solo en caso de modificar contraseña.

Se realizan las siguientes comprobaciones:
+ El correo tiene que tener un valor y en el formato esperado.
+ El nickname debe contener, al menos, un caracter alfanumérico.
+ La contraseña coincide con las confirmación de contraseña. Ambas deben contener, al menos, un carácter alfanumérico.

Se modifican los datos de usuario.

**Flujo alternativo 01:** El email ya existe.

Indicar que el email ya fue registrado anterioridad y solicitar que vuelva a la página de inicio y solicite una nueva contraseña. 

**Flujo alternativo 02:** Fallo en cualquier otra comprobación de las señaladas en el flujo principal.

Se queda en la misma página y muestra una lista con todos los errores detectados.

**Pos condiciones**
NA