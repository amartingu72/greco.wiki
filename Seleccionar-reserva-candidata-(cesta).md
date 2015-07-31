**Precondiciones**
Un miembro de una comunidad hace login en la página de comunidad y ha realizado una consulta para ver la disponibilidad de un tipo de recurso en un momento dado. Ver caso de uso [Consultar disponibilidad](Consultar-disponibilidad).

Nota: El procedimiento de reserva se estructura en dos pasos:

1. Carga un cesta con todas las reservas que desee realizar.
2. Confirma la cesta.

**Flujo principal**

1. El usuario selecciona el intervalo de tiempo que desee reservar y que esté libre.
2. El sistema actualiza el estado del intervalo a "en mi cesta".
3. El sistema incluye una nueva reserva en la "cesta" del miembro.

**Flujo alternativo 01** El usuario selecciona un intervalo que aparece como libre pero que ya está en la cesta de otro usuario.
Puede que desde que hizo la búsqueda hasta el momento en que seleccione el intervalo a reservar, otro miembro haya sido más rápido y lo haya incluido antes en su cesta. 
El sistema deberá detectar esta situación e indicar al miembro que la reserva que desea incluir en su cesta ya fue incluida en la cesta de otro y, por tanto, no está disponible.

**Poscondiciones**
La cesta incluirá una nueva pre-reserva, que se sumará a las ya realizadas con anterioridad. El sistema deberá guardar la fecha y hora en que se ha realizado la reserva que pueda eliminar aquellas que hayan expirado por exceder el tiempo en cesta. Ver caso de uso [Eliminar pre-reservas expiradas.](Eliminar-pre-reservas-expiradas.)