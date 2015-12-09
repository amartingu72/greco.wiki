**Precondiciones**

Un usuario ha hecho login en la consola, ha seleccionado editar una comunidad de la que es administrador y elegido un recurso que sea modificar

**Flujo principal**

El administrador podrá modificar los siguientes datos:

+ Nombre. Obligatorio. Límite 32 car. alfanuméricos.
+ Tipo de recurso. Obligatorio. Seleccionable.
+ Descripción. Obligatorio. Límite 128 car. alfanuméricos.
+ Hora de inicio de desponibilidad.
+ Hora de fin de disponibilidad.
+ Mínimo tiempo reservable. Este tiempo será la unidad de reserva (la reserva solicitada deberá ser múltiplo de esta cantidad). No puede ser inferior a 10 minutos.
+ Máximo tiempo reservable.
+ Unidad de tiempo máximo y mínimo. Será un valor seleccionable: horas o minutos.

El sistema realiza las siguientes comprobaciones:

+ El nombre del recurso debe ser único en el ámbito de la comunidad.
+ La hora de inicio de disponibilidad no puede ser posterior a la de fin.
+ El tiempo máximo reservable debe ser múltiplo del tiempo mínimo.
+ El máximo de horas reservable no puede superar las 24 horas.

Si supera las comprobaciones, el recurso se añade a la lista de recursos pre-modificados. Recordar que el recurso solo se crea cuando el usuario pulsa "guardar comunidad".

**Flujo alternativo 01:** Comprobaciones no superadas
El sistema se queda en la misma página y señala todas las comprobaciones fallidas, dando al administrador la posibilidad de corregirlas y intentarlo de nuevo.

**Flujo alternativo 01:** El recurso a modificar no estaba consolidado.
El administrador puede haber elegido un recurso cuya creación o modificación previa aún no había sido consolidada en base de datos pulsando el botón "guardar comnunidad". En este caso, se realizarán igualmente los cambios, descartándose inmediatamente aquellos no consolidados.


**Poscondiciones**
El nuevo recurso queda listo para ser modificado cuando el usuario pulse "guardar comunidad". Ver [Editar comunidad](Editar-comunidad). 