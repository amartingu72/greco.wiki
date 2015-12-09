**Precondiciones**
Un miembro de una comunidad accede a su web de comunidad y selecciona consultar disponibilidad.

**Flujo principal** 

El usuario introduce los siguientes valores:

+ Fecha cuya disponibilidad desea consultar.
+ Tipo de recurso. Elegirá uno de entre los configurados para la comunidad.
+ Pulsa "buscar".
+ El sistema mostrará, para todos los recursos del tipo seleccionado, todos los intervalos de tiempo reservables (ver caso de uso [Editar recurso](Editar-recurso))

Cada intervalo de tiempo tiene como amplitud la unidad mínima reservable. Empiezan en la primera hora disponible y son consecutivos hasta la hora de fin. 
En ningún caso estarán disponibles para reservas intervalos cuya hora de fin sea anterior a la hora actual aunque si el periodo en medio del cual esté la hora actual.

Cada intervalo, además, deberá señalar de alguna manera su estado, que podrá ser:

+ Reservado
+ En mi cesta.
+ Libre
+ En la cesta de otro.


**Poscondiiones**
NA