**Precondiciones**

Un usuario, miembro de una comunidad o no, usuario registrado o no, accede a la página de comunidad y selecciona contactar con el administrador.

**Flujo principal**

1. El usuario introduce una dirección de correo donde enviarle la respuesta.
2. Introduce el mensaje que desea enviar, hasta un límite de 256 caracteres.
3. El sistema comprueba que la sintaxis del correo es correo (xxxx@xxx.xx)
4. Se envía un correo con el mensaje y el email indicado a todos los administradores de la comunidad.

**Poscondiciones**
No se guarda registro del envío.