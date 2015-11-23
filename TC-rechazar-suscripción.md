**Precondiciones**  
Creamos una comunidad disponible, con un recurso disponible, al menos, un día de la semana. La comunidad está configurada con aprobación de suscripciones por un administrador.  

[TC Crear recurso con valores medios](TC Crear recurso con valores medios)  
[TC Suscripción usuario nuevo a comunidad con validación](TC Suscripción usuario nuevo a comunidad con validación)   

**Pasos**  
1. El usuario administrador de la comunidad creada accede a la consola y selecciona Miembros. >> En la página de suscripciones aparece una ficha correspondiente a la suscripción realizada.  
2. Pulsamos en Rechazar. >> Se abre una caja de texto donde poner poner el motivo.  
3. Pulsamos cancelar >> Se cierra la caja de texto. No hay cambios en el el resumen de suscripciones.  
4. Pulsamos de nuevo Rechazar y ponemos el siguiente motivo:

>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus consequat a urna vitae dictum. Donec vehicula velit eget enim malesuada, non lobortis urna aliquam. Aenean id fermentum nibh. Nunc consequat quis ante non lacinia. Nam purus mi turpis duis  
  
5. Pulsamos enviar. >> Se muestra un mensaje de suscripción descartada y se envía un correo al suscriptor descartado con el siguientes contenido:   
Motivo de rechazo.  
Texto original de suscripción.  
6. Comprobamos que se actualizan los contadores del resumen de suscripciones.
7. Accedemos a la consola con el usuario descartado y accedemos a "Mi cuenta". >> No aparece la entrada correspondientes a la comunidad de la que ha sido descartado en su lista de comunidades.
8. Accedemos con ese mismo usuario al site de comunidad y accemos login. >> Nos aparece opción para nuevo para nuevo intento de suscripción.




