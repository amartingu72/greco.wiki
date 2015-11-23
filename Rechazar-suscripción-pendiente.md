**Precondiciones**  
Un usuario administrador de una comunidad accede a la consola, selecciona una comunidad y seleccione listar suscripciones.  
La comunidad en cuestión tiene activada la opción que indica que el administrador debe aprobar las suscripciones antes admitir un nuevo miembro.  
Un usuario se ha suscrito desde el site de comunidad correspondiente.

**Flujo principal**  
1. El administrador pulsa rechazar en una tarjeta.   
2. Aparece una caja de texto par introducir el motivo (opcional).  
3. Pulsamos enviar. La suscripción se descarta.  
4. El sistema envía un correo electrónico al suscriptor indicando que su suscripción ha sido rechazada. Dicho mensaje deberá incluir:  
- Motivo de rechazo, si el administrador lo indicó en el paso 2.
- Texto que introdujo el candidato el momento de suscripción, si lo hizo.
- Firma en la que se indique la URL de la comunidad por si quiere intentar una nueva suscripción.

**Poscondiciones**  

El usuario pierde sus suscripción. Si desea intentarlo de nuevo, deberá intentar hacer login (sus datos ya fueron guardados), e introducir un nuevo texto de suscripción.
