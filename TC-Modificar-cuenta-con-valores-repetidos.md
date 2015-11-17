**Descripción**  
Trata de modificar los valores de una cuenta con otros valores repetidos.

**Precondiciones**  

Creamos dos cuentas. En adelante cuenta1 y cuenta2:
[TC Crear cuenta básica en consola](TC-Crear-cuenta-básica-en-consola) (email, nickname, pwd, publicidad)  

**Pasos**  

1. Accedemos al login de la consola e introducimos email y contraseña de la cuenta1 (ver precondiciones) >> Accede al sistema.  
2. Seleccionamos "Mi cuenta" en el menú >> Se muestra la página de edición de cuenta con los datos de cuenta1.
3. Modificamos alias con alias de cuenta2 y pulsamos guardar. >> Aparece un error de alias duplicado.
4. Modificamos alias con alias de cuenta2 más un blanco delante y pulsamos guardar. >> Aparece un error de alias duplicado.
5. Modificamos alias con alias de cuenta2 más un blanco detrás y pulsamos guardar. >> Aparece un error de alias duplicado.
6. Modificamos email con email de cuenta2 y pulsamos guardar. >> Aparece un error de email duplicado.
7. Modificamos email con email de cuenta2 más un blanco delante y pulsamos guardar. >> Aparece un error de email duplicado.
8. Modificamos email con email de cuenta2 más un blanco detrás y pulsamos guardar. >> Aparece un error de email duplicado.