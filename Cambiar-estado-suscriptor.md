**Precondiciones**
Un usuario ha accedido a la consola, seleccionado una comunidad que administra y ha seleccionado la opción de listas suscripciones, buscando la correspondiente al miembro cuyo estado quiere cambiar.

Los estados posibles son dos:

_Pendiente_. Indica que un usuario ha solicitado una suscripción que aún no ha sido aprobada por el administrador. Hasta que un administrador no la apruebe, el usuario no podrá operar (hacer reservas), en la comunidad.
_Aprobada_. Indica que ya es miembro el usuario asociado y, por tanto, puede operar.

Nota: es estado es independiente del rol del suscriptror, es decir, si un administrador pasase a tener la suscripción pendiente, podrá administrar la comunidad pero no operar con ella. Hay que señalar que, como administrador, podrá modificarse el estado a sí mismo.


**Flujo principal** Cambio de _pendiente_ a _aprobada_

El sistema envía un correo al usuario indicando que ya puede operar en la comunidad a la que solicitó inscripción.
El sistema debe permitir al usuario operar en la comunidad.

**Flujo alternativo** Cambio de _aprobada_ a _pendiente_

El sistema envía un correo al usuario indicando que su suscripción ha sido suspendida temporalmente.
El sistema no deberá permitir al usuario el acceso a la web de la comunidad.

**Poscondiciones**
NA