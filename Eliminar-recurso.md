**Precondiciones**
Un usuario ha accedido a la consola, ha seleccionado una comunidad de la que es administrador y seleccionado un recurso para eliminar.

**Flujo principal** Recurso sin reservas asociadas

1. El sistema informa al administrador que la eliminación de recursos tiene efectos inmediatos.
2. El sistema comprueba que el recurso no tiene reservas asociadas y lo elimina de la base de datos.

Nota: mismo comportamiento si está o no consolidado el recurso en base de datos.

**Flujo alternativo** Recurso con reservas asociadas

1. El sistema informa al usuario de que el recurso no puede ser eliminado debido a la existencia de reservas y sugiere que inhabilite el recurso. Inhabilitar implica quitar todos los días de la semana disponibles.

**Poscondiciones**
NA