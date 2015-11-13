**Descripción**
Crea una cuenta con valores límite. Hace saltar las validaciones en cada campo.  
**Parámetros**  
No procede.

**Pasos**  
1. Acceder a la consola y pulsar Empezamos >> Aparece formulario de alta.  
2. Pulsamos el botón volver >> Salimos a página inicial.
3. Pulsar Empezamos >> Aparece formulario de alta.  
4. Pulsamos Seguir >> Aparecen mensajes indicando que debe introducir un valor en email, nickname, contraseña. Además indica que debe demostrar que no es un robot y que no ha aceptado los términos y condiciones. La página no avanza.
5. Introducimos:
+ Email: miprueba.alnura.es y pulsamos Seguir. >> Mismos mensajes que en paso 4 pero, en el email indicará que no es correcto.
6. Introducimos:
+ Email: miprueba@alnuraes y pulsamos Seguir. >> Mismos mensajes que en paso 4 pero, en el email indicará que no es correcto.
7. Introducimos:
+ Email: 1234567890123456789012345678901234567890123456789012345678@ios.es y pulsamos Seguir. >> Mismos mensajes que en paso 4 pero, en el email indicará que no es correcto.
8. Introducimos:
+ Email: 123456789012345678901234567890123456789012345678901234567@ios.es y pulsamos Seguir. >> Mismos mensajes que en paso 4 pero, en el email no indicará nada ya que se es correcto.
9. Introducimos nickname: ab123456789012345678901234567890000 >> Solo nos deja introducir 16 caracteres.
10. Pulsamos Seguir. >> Aparecen mensajes indicando que debe introducir una contraseña. Además indica que debe demostrar que no es un robot y que no ha aceptado los términos y condiciones. La página no avanza.




Comprobamos de nuevo con email único y nickname único.













+ Nickname: _nickname_
+ Descripción de usuario: Usuario de pruebas.
+ Contraseña: _pwd_
+ Confirmación de contraseña: _pwd_
+ Publicidad: si
+ Confirmar que no soy un robot.
+ Marcar que he leído los términos y condiciones.

y pulsamos Seguir. >> Aparece el mensaje de bienvenida y propone la creación de una nueva comunidad.

** Poscondiciones **
Accedemos a la consola con el usuario indicado y accedemos a los datos de la cuenta. Los valores deben coincidir con los introducidos.
