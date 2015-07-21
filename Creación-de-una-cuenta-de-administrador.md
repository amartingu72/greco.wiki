**Precondiciones**
Ninguna.

**Flujo principal**

1. Accedemos a la web de administración.
2. Pulsamos "Empezamos"
3. Introducir los siguientes datos:
+ email. Debe tener un formato [car]*@[car]*.[car]* y ser único como administrador ya que será el identificador de usuario para hacer login. Límite: 64 caracteres alfanuméricos. Obligatorio
+ Nickname. Límite 32 caracteres alfanuméricos. 
+ Descripción del usuario. Límite:256 cararacteres alfanuméricos.
+ Contraseña. Límite: 16 caracteres alfanuméricos.
+ Confirmar contraseña. Límite: 16 caracteres alfanuméricos.
4. Pulsar "Seguir"
5. Se realizan las siguientes comprobaciones:
- El correo tiene que tener un valor y en el formato esperado.
- El correo debe ser único en toda la base de datos.
- El nickname debe contener, al menos, un caracter alfanumérico.
- La contraseña coincide con las confirmación de contraseña. Ambas deben contener, al menos, un carácter alfanumérico.
6. Damos de alta al  nuevo administrador.

**Flujo alternativo 01:** El email ya existe.
5. Indicar que el email ya fue registrado anterioridad y solicitar que vuelva a la página de inicio y solicite una nueva contraseña. 

**Flujo alternativo 02:** Fallo en cualquier otra comprobación de las señaladas en el flujo principal.
5. Si al pulsar "Seguir" aparece una comprobación fallida, se queda en la misma página y muestra una lista con todos los errores detectados.

**Pos condiciones**
Indicamos que se ha creado el administrador y dejamos el usuario con login hecho en la aplicación.