**Precondiciones**

Un usuario ha hecho login en la consola, ha seleccionado editar una comunidad de la que es administrador y selecciona crear un nuevo recurso.

Una comunidad solo podrá tener, como máximo, 30 recursos.

**Flujo principal**

El administrador introduce los siguientes datos:

+ Nombre. Obligatorio. Límite 32 car. alfanuméricos.
+ Tipo de recurso. Obligatorio. Seleccionable.
+ Descripción. Obligatorio. Límite 128 car. alfanuméricos.
+ Hora de inicio de desponibilidad.
+ Hora de fin de disponibilidad.
+ Mínimo tiempo reservable. Este tiempo será la unidad de reserva (la reserva solicitada deberá ser múltiplo de esta cantidad). No puede ser inferior a 10 minutos.  
+ Máximo tiempo reservable.
+ Unidad de tiempo máximo y mínimo. Será un valor seleccionable: horas, minutos o días.
+ Días de la semana que está disponible: lunes, martes, ... , domingo. 

Nota: un recurso se considera no disponible si no tiene disponibilidad ningún día de la semana.

El sistema realiza las siguientes comprobaciones:

+ El nombre del recurso debe ser único en el ámbito de la comunidad.
+ La hora de inicio de disponibilidad no puede ser posterior a la de fin.
+ El tiempo máximo reservable debe ser múltiplo del tiempo mínimo.

Si supera las comprobaciones, el recurso se añade a la lista de recursos pre-modificados. Recordar que el recurso solo se crea cuando el usuario pulsa "guardar comunidad".

**Flujo alternativo:** Comprobaciones no superadas
El sistema se queda en la misma página y señala todas las comprobaciones fallidas, dando al administrador la posibilidad de corregirlas y intentarlo de nuevo.

**Poscondiciones**
El nuevo recurso queda listo para ser creado cuando el usuario pulse "guardar comunidad". Ver [Editar comunidad](Editar-comunidad). 