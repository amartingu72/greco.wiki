**Precondiciones**
Un miembro ha accedido a su web de comunidad, tiene pre-reservas en su cesta y selecciona confirmarlas.

El número de reservas activas (periodos futuros), no pueden superar las 20.

**Flujo principal**
Las reservas de la cesta pasan al estado "Reservado".

**Flujo alternativo 01** Reservas de la cesta expiradas.

1. El sistema detecta que alguna de las pre-reservas han expirado y, por tanto, sus intervalos se han puesto a disposición de otros usuarios. 
2. El sistema avisará de esta situación al usuario.
3. El sistema actualizará la cesta.
4. El usuario podrá confirmar de nuevo o actualizar su cesta sumando o eliminando pre-reservas.

**Flujo alternativo 02** Reservas de la cesta pasadas

1. El sistema detecta que alguna de las pre-reservas de la cesta corresponden a intervalos de tiempo cuya fecha de fin es posterior al momento actual.
2. El sistema avisará de esta situación al usuario.
3. El sistema actualizará la cesta.
4. El usuario podrá confirmar de nuevo o actualizar su cesta sumando o eliminando pre-reservas.

**Poscondiciones**
Las reservas quedan confirmadas y actualizará la lista de reservas activas. Ver caso de uso [Consultar reservas](Consultar-reservas). Se enviará también un correo al miembro que realizó la reserva confirmando la reserva realizada.