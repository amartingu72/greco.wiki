**Precondiciones**

Un usuario ha accedido a la consola, seleccionado una comunidad que administra y ha seleccionado la opción de listar suscripciones, buscando la correspondiente al miembro cuyo rol quiere cambiar. El miembro puede ser él mismo.

Los roles posibles son:
Administrador. 
Miembro


**Flujo principal:** Cambio de administrador a miembro.

1. El administrador cambia el rol del usuario.
2. El sistema comprueba que la comunidad tiene, al menos, otro administrador. En caso contrario, informará al administrador y no permitirá el cambio.
3. Al usuario modificado ya no le aparecerá la comunidad en su lista de comunidades administradas la próxima vez que acceda a la consola.


Nótese que un administrador puede cambiarse el rol a sí mismo.

**Flujo alternativo 01** Cambio de miembro a administrador.

1. El administrador cambia el rol del usuario.
2. Al usuario modificado le aparecerá la comunidad en su lista de comunidades administradas la próxima vez que acceda a la consola.


**Poscondiciones**
El sistema notificará por correo al miembro afectado del cambio de rol.