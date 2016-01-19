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
8. Introducimos:  
+ Email: 123456789012345678901234567890123456789012345678901234567@ios.es y pulsamos Seguir. >> Mismos mensajes que en paso 4 pero, en el email no indicará nada ya que se es correcto.  
8. Intentamos modificar el texto del email introduciendo más caracteres al final. Comprobamos que el no se permite.
9. Introducimos nickname: ab123456789012345678901234567890000 >> Solo nos deja introducir 16 caracteres.  
10. Pulsamos Seguir. >> Aparecen mensajes indicando que debe introducir una contraseña. Además indica que debe demostrar que no es un robot y que no ha aceptado los términos y condiciones. La página no avanza.  
11. Introducimos contraseña: 1234567890123456. >> El sistema no permite introducir más caracteres.  
12. Pulsamos Seguir. >> El sistema indica que la contraseña no coincide con la confirmación.   
13. Introducimos 123 en la confirmación y pulsamos Seguir >> El sistema indica que la contraseña no coincide con la confirmación.  
14. Introducimos contraseña: 1234567890123456 y pulsamos Seguir. >> No aparece error asociado a la confirmación de contraseña.  
15. Introducimos captcha erroneo >> No conseguimos pasar el captcha.  
16. Introducimos captcha correcto y pulsamos Seguir >> Nos aparece un error para que leamos términos y condiciones.  
17. Pulsamos en "términos y condiciones" >> No aparecen en un pestaña nueva.  
18. Marcamos que hemos leído los "términos y condiciones"  >> Aparece una pantalla solicitando el código de activación y recibimos un correo en la cuenta indicada con el código de activación.  
19. Pulsamos atrás -> Comprobamos que los valores introducidos se mantienen salvo el captcha.   
20. Introducimos una cuenta de correo de diferente y pulsamos seguir. >> Comprobamos que se ha enviado el mismo código de activación a dicha cuenta de correo.  
21. Introducimos un código de activación erróneo. >> El sistema lo detecta y solicita uno nuevo.  
21. El usuario solicita que se le envíe de nuevo el código de activación. >> El sistema envía el correo de nuevo a la última cuenta introducida.  
22. El usuario introduce correctamente le código de activación. >> Aparece el mensaje de bienvenida, proponiendo una nueva comunidad.  
19. Pulsamos en el menú >> Solo aparecen las opciones "Nueva", "Mi cuenta", "Salir".  
20. Pulsamos en "Mi cuenta">> Aparece los datos correspondientes al usuario recién creado.  

** Poscondiciones **  
El usuario está activado y no requerirá de código de activación en ninguno de sus login siguientes en la consola o en cualquier otro site de comuninidad.
