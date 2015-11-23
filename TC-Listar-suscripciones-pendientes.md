**Precondiciones**:

Creamos comunidad disponible con un recurso y suscripción con validación de administración.  
[TC Crear recurso con valores medios](TC Crear recurso con valores medios)  
Realizamos dos suscripciones a la comunidad creada  
[TC Suscripción usuario nuevo a comunidad con validación](TC Suscripción usuario nuevo a comunidad con validación)  
[TC Suscripción usuario nuevo a comunidad con validación-Valores límite](TC Suscripción usuario nuevo a comunidad con validación-Valores límite)  

**Pasos**  
1. Accedemos a la consola con un usuario administrador de la comunidad y pulsamos en miembros. >> Aparecen dos fichas de suscripción pendiente. Comprobamos que el informe tiene los siguientes valores:  
- Administradores:1  
- Suscripciones pendientes: 2  
- Suscripciones activas: 0  
- Total: 3  
2. Creamos una suscripción distinta desde otra instancia del explorador (no otra pestaña).  
3. Pulsamos actualizar en la instancia inicial. >> Aparece una nueva ficha de suscripción. Comprobamos que coincide la fecha de suscripción con la actual y el incremento en los contadores correspondientes del resumen de suscripciones.


