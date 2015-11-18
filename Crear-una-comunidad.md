**Precondiciones**

Un usuario ha accedido a la consola de administración y ha seleccionado crear una nueva comunidad.

Nota. Para evitar abusos, un usuario solo puede ser administrador de 20 comunidades simultaneamente. Esto implica que si el usuario ya administra 20 comunidades o más, no podrá crear una nueva comunidad.

**Flujo principal**

Introduce los siguientes valores:

1. Nombre de la comunidad. Obligatorio. Límite: 32 caracteres alfanuméricos. No se considerarán blancos al principio ni al final.
2. Indicador de comunidad activa o no activa. Solo podrán suscribirse miembros y operar sobre ella (hacer reservas) cuando la comunidad esté activa.
3. Tipo de suscripción: indica si la suscripción es inmediata o requiere la aprobación de un administrador de la comunidad. Por defecto, la suscripción es inmediata.
4. Código postal. Obligatorio. 5 caracteres numéricos.
5. País. Obligatorio. El usuario seleccionará el correspondiente de una lista. Valor por defecto: según ubicación equipo desde el que se lanza el explorador.
6. Notas. Opcional. Límite: 256 caracteres alfanuméricos.
7. El sistema comprueba que la combinación nombre+código+país postal es única y crea la comunidad.

**Flujo alternativo 01** Comunidad ya existe

Se indicará que la comunidad ya existe dentro del código postal y país indicado, solicitando al usuario que revise dichos campos.

**Flujo alternativo 02** Código postal canarios
No deben aceptarse códigos postales pertenecientes a Canarias:
38xxx SC Tenerife
35xxx Las Palmas


Poscondiciones

Tras pulsar el botón "Seguir", la comunidad queda creada y lista para añadir recursos. Al acceder a "Mi cuenta", podré ver que aparece la nueva comunidad en la que aparezco como administrador.

