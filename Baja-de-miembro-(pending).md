**Precondiciones**
Un usuario ha hecho login con éxito en una comunidad y decide darse de baja.

**Flujo principal**: Usuario no administrador de la comunidad
El sistema pide confirmación.
La baja se realiza y es expulsado a la pantalla de login.

**Flujo alternativo 01**: El usuario es administrador único de la comunidad
El sistema informa que no puede realizar la baja por ser el único administrador de la comunidad.

**Poscondiciones**
El usuario deja de ser miembro de la comunidad sin embargo, su cuenta sigue existiendo en el sistema.