Crea un recursos con valores medios.  

**Parámetros**  
+ nombre: Nombre del recurso.
+ tipo: Tipo de recurso.
+ descripción: Descripción.
+ días_disponible: Días de la semana en los que estará disponible para ser reservado (LMXJVSD)
+ disp_desde: Hora desde la que está disponible (00:00).
+ disp_hasta: Hora hasta la que está disponible (23:59).
+ min: Mínimo reservable. (1H)
+ max: Máximo reservable (1H)
+ antelación: Antelación con la que se permite la reserva (24H).

**Precondiciones**  

[TC Crear comunidad básica. Administrador sin comunidades](TC-Crear-comunidad-básica-(sin-comunidades))(nombre, zipcode)  

**Pasos**  
1. Accedemos a la consola con el usuario que crea la comunidad (ver precondiciones). >> Aparece la página de edición de la comunidad.  
2. Pulsamos en el icono de añadir recurso. >> Aparece la página de nuevo recurso.  
3. Pulsamos en volver >> Regresamos a la página de comunidad.  
4. Introducimos los siguientes valores indicados en parámetros y pulsamos "hecho" >> Volvemos a la página de edición de comunidad y observamos que aparece el recurso creado con un indicador de "+" que indica que el cambio solo se producirá cuando se pulse en guardar.  
5. Pulsamos en el menú en "Mi cuenta". >> Accedemos a la edición de cuenta.  
6. Pulsamos en el menú en "Mi comunidad". >> Accedemos a la edición de comunidad y comprobamos que el cambio en los recursos aún sigue pendiente.  
7. Pulsamos en Guardar. >> Aparece un mensaje de confirmación del cambio y desaparece la marca de cambio pendiente de añadir.  

