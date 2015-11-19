Crea un recurso utilizando valores límite en sus campos.  

**Precondiciones**  

[TC Crear comunidad básica. Administrador con comunidad](TC-Crear-comunidad-básica-(con-comunidad))(nombre,zipcode)  

**Pasos**  

1. Accedemos a la consola con el usuario que crea la comunidad (precondiciones). >> Accedemos a la página de edición de la comunidad.  
2. Pulsamos en el icono de añadir recurso. >> Aparece la página de edición de recurso.   
3. Pulsamos "Hecho". >> El sistema indica que es necesario un nombre de recurso.  
4. Introducimos el nombre: 12345678901234567890123456789012. >> Comprobamos que no es posible introducir más caracteres.  
5. Introducimos descripción:  
> Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla vel cursus sem, vitae lacinia erat. Proin purus justo massa nunc.  
Comprobamos que no es posible introducir más caracteres.  
6. Suprimmos todos los días de disponibilidad.  
6. Suprimimos los valores mínimo, máx y antelación y pulsamos Hecho >> El sistema indica que esos valores no pueden ser vacíos y retorna a los valores por defecto.  
7. Introducimos aa:bb en "Disponible desde" y pulsamos guardar. >> El sistema no permite introducir letras.  
8. Introducimos aa:bb en "Disponible hasta" y pulsamos guardar. >> El sistema no permite introducir letras.  
9. Introducimos los siguientes valores: 25:90 a 52:96. >> El sistema detecta que no son valore válidos y muestra un mensaje de uso.  
9. Introducimos los siguientes valores: 21:00 a 9:00. >> El indica que la hora inicio debe ser anterior a la de fin.  
9. Introducimos los siguientes valores: 21:00 a 21:00. >> El indica que la hora inicio debe ser anterior a la de fin.  
9. Introducimos los siguientes valores: 9:00 a 21:00.  
10. Introducimos mínimo=a, máximo=b y pulsamos "Hecho">> El sistema indica que solo admite números.  
11. Introducimos mínimo=a, máximo=b y pulsamos "Hecho">> El sistema indica que solo admite números.  
12. Introducimos mínimo=999. >> Comprobamos que no es posible introducir más números.  
13. Introducimos máximo=999. >> Comprobamos que no es posible introducir más números.  
14. Introducimos mínimo=24, máximo=24 y pulsamos "Hecho">> El sistema indica que el mínimo de reserva no puede supera el día.  
14. Introducimos mínimo=23, máximo=24 y pulsamos "Hecho">> El sistema indica que el máximo debe ser múltiplo del máximo.  
15. Introducimos mínimo=999, máximo=999 y unidad=Minutos. >> Comprobamos las unidades disponibles son horas y minutos.  
16. Introducimos antelación=aaa y pulsamos "Hecho". >> El sistema indica que la antelación debe ser numérica.   
17. Introducimos antelación=999. >> Comprobamos que no es posible introducir más números.  
18. Comprobamos que las unidades disponibles son horas, minutos y días.  
19. Pulsamos Hecho. >> Volvemos a la página de edición de comunidad y aparece el nuevo recurso con una marca de recurso añadido.
20. Pulsar en guardar. >> Aparece el mensaje de comunidad actualizada y desaparece el indicador de cambios pendientes en la comunidad.  







  