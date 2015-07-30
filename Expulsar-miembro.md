**Precondiciones**
Un usuario accede a la consola, selecciona una comunidad de la es administrador y busca un miembro al que desea expulsar.

Nota: la diferencia del cambio de estado (ver caso de uso [Cambiar rol de suscriptor](Cambiar-rol-de-suscriptor)), radica en que si el usuario quisiera utilizar los recursos de la comunidad, necesitaría realizar una nueva suscripción. En el caso del cambio de estado, esto no es necesario y será el administrador quien habilite su suscripción de nuevo cuando lo considere necesario.


**Flujo principal** 

1. El sistema solicita confirmación.
2. El usuario ya no tendrá acceso a la comunidad. 

**Poscondiciones**
Se enviará una notificación al miembro expulsado.

