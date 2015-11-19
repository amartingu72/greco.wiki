Comprueba que la comunidad es, en efecto, única en el código postal señalado.  

**Precondiciones**

Creo dos comunidades a las que denominaremos en adelante comunidad01 y comunidad02.

[TC Crear comunidad básica. Administrador sin comunidades](TC-Crear-comunidad-básica-(sin-comunidades))(nombre, zipcode)  

**Pasos**  

1. Accedemos a la consola con el usuario que creo las comunidades ("precondiciones") y selecciono la comunidad02 >> Aparece la página de edición de la comunidad.
2. Introduzco:  

Nombre: Mismo de la comunidad01 creada en precondiciones.  
Código postal: Mismo de la comunidad01 creada en precondiciones.  

3. Pulsamos Guardar >> El sistema no permite continuar por comunidad repetida.  
4. Introducimos un blanco delante del nombre de la comunidad y pulsamos guardar>> El sistema no permite continuar por comunidad repetida.  
5. Introducimos un blanco detrás del nombre de la comunidad y pulsamos guardar >> El sistema no permite continuar por comunidad repetida.  
6. Cambiamos el código postal >> La comunidad se crea con éxito.
