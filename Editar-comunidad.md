**Precondiciones**

Un administrador de comunidad accede a la consola y selecciona editar una comunidad.

**Flujo principal**

El administrador podrá modificar los siguientes valores:

1. Nombre de la comunidad. Obligatorio. Límite: 32 caracteres alfanuméricos. No se considerarán blancos al principio ni al final.
2. Indicador de comunidad activa o no activa. Solo podrán suscribirse miembros y operar sobre ella (hacer reservas) cuando la comunidad esté activa.
3. Código postal. Obligatorio. 5 caracteres numéricos.
4. País. Obligatorio. El usuario seleccionará el correspondiente de una lista. Valor por defecto: según ubicación equipo desde el que se lanza el explorador.
5. Notas. Opcional. Límite: 256 caracteres alfanuméricos.
6. El sistema comprueba que la combinación nombre+código+país postal es única.
7. Actualiza la comunidad con efecto inmediato.

**Flujo alternativo 01** Comunidad ya existe

Se indicará que la comunidad ya existe dentro del código postal y país indicado, solicitando al usuario que revise dichos campos.


**Flujo alternativo 02** Código postal canario.  
No deben aceptarse códigos postales pertenecientes a Canarias:

38xxx SC Tenerife
35xxx Las Palmas


Poscondiciones

Además de modificar los campos señalados, si se hubiera creado, modificado o eliminado algún recurso, esos cambios solo tendrían efecto al pulsar el botón "guardar".
