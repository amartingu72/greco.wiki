**Precondiciones**  
Un usuario tiene una suscripción aprobada en una comunidad. Accede al site de comunidad y, dentro de la página de edición de cuenta selecciona "Darse de baja".  

**Flujo principal**  
1. El sistema pide confirmación.    
2. Si hay confirmación, el usuario es enviado a una página de despedida y se le hace logout.  

**Flujo alternativo** El miembro es el único administrador de la comunidad.  
1. No se produce la baja. El sistema indica que antes deberá ceder a un tercero los privilegios de administración ya que es necesario que toda comunidad tenga, al menos, un administrador.  

**Poscondiciones**  
El usuario no puede acceder a la comunidad y requiere nuevo registro si bien se mantienen sus datos.   