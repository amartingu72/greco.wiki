## Actores

**Usuario**: cualquier persona que desee utilizar nuestro sistema de reservas.

**Administrador**: usuario que crea una comunidad o que ha sido promovido a administrador dentro de una comunidad. Puede crear nuevos recursos o modificar atributos de una comunidad.

**Miembro** o suscriptor: cualquier usuario suscrito a una comunidad. La suscripción tiene dos fases: solicitud por parte de un usuario y aceptación por parte de un administrador de la comunidad.

**Sistema** El propio sistema tendrá disparadores que desatarán tareas de mantenimiento. El actor sistema representa esta situación.

## Consola principal
+ [Crear una cuenta](Creación-de-una-cuenta)  
[TC Crear cuenta básica en consola](TC-Crear-cuenta-básica-en-consola) (email, nickname, pwd, publicidad)  
[TC Crear cuenta básica en consola validando campos y código de activación.](TC Crear cuenta básica en consola validando campos y código de activación.)   
[TC Crear cuenta comprobando usuario único y publicidad](TC-Crear-cuenta-comprobando-usuario-único-y-publicidad)   
+ [Login](Login-de-administrador)  
[TC Aceptación de cookies](TC Aceptación-de-cookies)  
[TC Acceso usuario sin comunidades administradas](Acceso-usuario-sin-comunidades-administradas)  
[TC Acceso usuario con una comunidad administrada](Acceso-usuario-con-una-comunidad-administrada)  
[TC Acceso usuario con 2 comunidades administradas](Acceso-usuario-con-2-comunidades-administradas)  
[TC Usuario no registrado](Usuario-no-registrado)  
[TC Usuario registrado con error de password](Usuario-registrado-con-error-de-password)  
+ [Eliminar cuenta](Eliminar-cuenta)  --NO IMPLEMENTADO--
+ [Editar cuenta](Editar-cuenta)  
[TC Modificar cuenta con valores medios](TC Modificar-cuenta-con-valores-medios)  
[TC Modificar cuenta con valores límite](TC Modificar-cuenta-con-valores-límite)  
[TC Modificar cuenta con valores repetidos](TC Modificar cuenta con valores repetidos)  
+ [Recuperar contraseña](Recuperar-contraseña-(página-de-admon))  
[TC Recuperar contraseña usuario no registrado](TC-Recuperar-contraseña-usuario-no-registrado)  
[TC Recuperar contraseña usuario registrado](TC-Recuperar-contraseña-usuario-registrado)  
+ [Crear una comunidad](Crear-una-comunidad)  
[TC Crear comunidad básica. Administrador sin comunidades](TC-Crear-comunidad-básica-(sin-comunidades))(nombre, zipcode)  
[TC Crear comunidad básica. Administrador con comunidad](TC-Crear-comunidad-básica-(con-comunidad))(nombre,zipcode)  
[TC Comprobar límite al crear comunidad](TC-Comprobar-límite-al-crear-comunidad)  
[TC Crear comunidad con valores límite](TC-Crear-comunidad-con-valores-límite)  
[TC Validar valor único al crear comunidad](TC-Validar-valor-único-al-crear-comunidad)    
+ [Editar comunidad](Editar-comunidad)  
[TC Editar comunidad con valores medios](TC Editar comunidad con valores medios)   
[TC Editar comunidad con valores límite](TC Editar comunidad con valores límite)  
[TC Validar valor único al editar comunidad](TC Validar valor único al editar comunidad)  
+ [Crear recurso](Crear-recurso)  
[TC Crear recurso con valores medios](TC Crear recurso con valores medios) (nombre, tipo, descripción, días_disponible, disp_desde, disp_hasta, min, max, antelación)  
[TC Crear recurso con valores límite](TC Crear recurso con valores límite)  
[TC Validar valor único al crear recurso](TC Validar valor único al crear recurso)  
+ [Editar recurso](Editar-recurso)  
[TC Editar recurso con valores medios](TC Editar recurso con valores medios)   
[TC Editar recurso nuevo y pre-guardado con valores medios](TC Editar recurso nuevo y pre-guardado con valores medios)   
[TC Editar recurso editado y pre-guardado con valores medios](TC Editar recurso editado y pre-guardado con valores medios)  
[TC Editar recurso con valores límite](TC Editar recurso con valores límite)  
[TC Validar valor único al editar recurso](TC Validar valor único al editar recurso)  
+ [Eliminar recurso](Eliminar-recurso)  
[TC Eliminar recurso con reservas asociadas confirmadas o no](TC Eliminar recurso con reservas asociadas confirmadas o no)  
[TC Eliminar recurso sin reservas asociadas](TC Eliminar recurso sin reservas asociadas)  
[TC Eliminar recurso pre-creado](TC Eliminar recurso pre-creado)  
+ [Deshacer cambios en la lista de recursos](Deshacer cambios en la lista de recursos)  
[TC Deshacer cambios en lista de recursos](TC Deshacer cambios en lista de recursos)  
+ [Eliminar comunidad](Eliminar-comunidad)   -- NO IMPLEMENTADO. ES MANUAL. --
+ [Listar suscripciones pendientes](Listar suscripciones pendientes)  
[TC Listar suscripciones pendientes](TC Listar suscripciones pendientes)  
+ [Rechazar suscripción pendiente](Rechazar suscripción pendiente)  
[TC rechazar suscripción](TC rechazar suscripción)  
+ [Aprobar suscripción pendiente](Aprobar suscripción pendiente)  
[TC aprobar suscripción](TC aprobar suscripción)  
+ [Listar suscripciones](Listar-suscripciones)
_Nota: se prueba con los casos de prueba de suscripción (apartado Site)_  
+ [Cambiar estado de suscriptor  (pendiente/aprobado)](Cambiar-estado-suscriptor)  
[TC Cambiar a aprobadas suscripciones pendientes desde la consulta](Cambiar a aprobadas suscripciones pendientes desde la consulta)  
[TC Cambiar a pendiente suscripciones aprobadas](Cambiar a pendiente suscripciones aprobadas)  
+ [Cambiar rol de suscriptor](Cambiar-rol-de-suscriptor)  
[TC Promocionar a administrador a un miembro de una comunidad](TC Promocionar a administrador a un miembro de una comunidad)  
[TC Quitar privilegios de administrador a un miembro de una comunidad](TC Quitar privilegios de administrador a un miembro de una comunidad)  
+ [Expulsar miembro](Expulsar-miembro)  
[TC Expulsar miembro](TC Expulsar miembro)  
[TC Expulsar miembro ya expulsado](TC Expulsar miembro ya expulsado)  
[TC Expulsar único administrador](TC Expulsar único administrador)
+ [Consultar reservas](Consultar-reservas-admin)  
+ [Cancelar reserva](Cancelar-reserva-admin)  


## Sitio de comunidad
+ [Suscribirse a una comunidad](Suscribirse-a-una-comunidad)  
[TC Suscripción usuario nuevo a comunidad con validación](TC Suscripción usuario nuevo a comunidad con validación)  
[TC Suscripción usuario nuevo a comunidad con validación-Valores límite](TC Suscripción usuario nuevo a comunidad con validación-Valores límite)  
[TC Suscripción usuario existente a comunidad con validación](TC Suscripción usuario existente a comunidad con validación)  
[TC Suscripción usuario existente a comunidad sin validación](TC Suscripción usuario existente a comunidad sin validación)  
+ [Baja](Baja-de-miembro)  
[TC Baja de miembro](TC Baja de miembro)  
[TC Baja de miembro administrador único](TC Baja de miembro administrador único)  
+ [Login](Login-de-miembro)  
[TC Login en site. Comunidad deshabilitada](TC Login en site. Comunidad deshabilitada)  
[TC Login en site. Comunidad sin recurso creados](TC Login en site. Comunidad sin recurso creados)  
[TC Login en site. Usuario con suscripción en espera](TC Login en site. Usuario con suscripción en espera)  
+ [Consultar disponibilidad](Consultar-disponibilidad)  
[TC Validar días de la semana disponible](TC Validar días de la semana disponible)  
[TC Validar inicio y fin de disponibilidad](TC Validar inicio y fin de disponibilidad)  
[TC Validas unidad de reserva](TC Validas unidad de reserva)  
[TC Validar antelación de reserva](TC Validar antelación de reserva)  
+ [Seleccionar reserva candidata (cesta)](Seleccionar-reserva-candidata-(cesta))  
[TC Seleccionar reserva candidata básico](TC Seleccionar reserva candidata básico)  
[TC Seleccionar reserva preservada por otro](TC Seleccionar reserva preservada por otro)  
[TC Seleccionar reserva reservada por otro](TC Seleccionar reserva reservada por otro)  
+ [Eliminar reserva candidata (cesta)](Eliminar-reserva-candidata)  
[TC Eliminar reserva candidata desde la cesta](TC Eliminar reserva candidata desde la cesta)  
[TC Eliminar reserva candidata desde página de reserva](TC Eliminar reserva candidata desde página de reserva)  
[TC Eliminar reserva candidata ya eliminada por un administrador](TC Eliminar reserva candidata ya eliminada por un administrador)  
+ [Consultar cesta](Consultar-cesta)
+ [Consultar reservas](Consultar-reservas)
+ [Confirmar reservas de la cesta](Confirmar-reservas-de-la-cesta)  
[TC Confirmar reservas](TC Confirmar reservas)  
[TC Confirmar reservas eliminadas por administrador](TC Confirmar reservas eliminadas por administrador)  
[TC Confirmar reservas caducadas](TC Confirmar reservas caducadas)  
+ [Cancelar reserva](Cancelar-reserva)    
[TC Cancelar reserva](TC Cancelar reserva)  
[TC Cancelar reserva eliminada por el administrador](TC Cancelar reserva eliminada por el administrador)  
+ [Histórico de mis reservas](Historico-de-mis-reservas)  
[TC Comprobar histórico de reservas. 30 últimas](TC Comprobar histórico de reservas. 30 últimas)  
[TC Comprobar histórico de reservas. Este mes](TC Comprobar histórico de reservas. Este mes)  
[TC Comprobar histórico de reservas. Mes anterior](TC Comprobar histórico de reservas. Mes anterior)  
+ [Mensaje a administradores](Mensaje-a-administradores)    
[TC Enviar mensaje a administradores](TC Enviar mensaje a administradores)  

## Requisitos no funcionales
**Gestión de zonas horarias**
Independientemente de la zona horaria del explorador o del servidor de aplicaciones, la zona horaria que se verá en el explorador será la correspondiente a la comunidad que se esté utilizando en ese momento (site), o que se esté administrando (consola). En este último caso, se tendrá que tener en cuenta que cualquier tipo de informe saldrá en hora local a la comunidad.

**Expiración de preservas**
Las pre-reservas expirarán transcurrido un periodo de 15 minutos (configurado en MySQL con un EVENT). Pasado ese tiempo se eliminará de base de datos sin tener que dar aviso alguno al miembro de la comunidad que reservó.  
[TC Reservas no confirmadas expiran a los 15 minutos](TC Reservas no confirmadas expiran a los 15 minutos)

**Aceptación de cookies**
Según la LSSI, la primera vez que se llame a la URL del sistema (site o consola), desde un explorador concreto, deberemos avisar del uso de cookies. Si es usuario acepta, no volverá a mostrarse. 

## Tareas del sistema
+ Eliminar comunidades inactivadas.
+ Eliminar pre-reservas expiradas.
+ Eliminar reservas antiguas.
+ Volcar reservas antiguas.

##  Reset de base de datos.

[Script de reset](Script de reset). Deja una base de datos creada para ejecución de pruebas en la su situación inicial.
